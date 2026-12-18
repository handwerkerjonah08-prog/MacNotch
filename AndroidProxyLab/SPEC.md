# AndroidProxyLab: build spec (contract for all contributors)

This file is the single source of truth. If your code disagrees with it, the spec wins. If the spec is wrong or missing something you need, note it in your final report instead of silently diverging.

## What it is

A Mac tool (Apple Silicon, macOS 26+) that runs 1-2 Android emulators (Google Play arm64 images, real Play Store) where **every byte of each phone's traffic leaves through that phone's own rotating mobile proxy**, plus a local web dashboard to start/stop phones, rotate IPs, install APKs, open the Play Store, and see and control the screen. The dashboard can be exposed to the user's iPhone through a Cloudflare quick tunnel, protected by an access key.

The user does not use the terminal. Everything is double-click `.command` files plus the browser dashboard.

## The leak-proof design (why it is built this way)

The Android emulator's `-http-proxy` flag only carries TCP. UDP (QUIC, which Instagram/YouTube/Google apps use heavily, plus DNS) would leave directly from the Mac's real IP. We fix that without rooting the phone and without a VPN app inside the phone:

1. Each emulator is launched inside a macOS Seatbelt sandbox (`/usr/bin/sandbox-exec -f app/sandbox/emulator.sb ...`) that **denies all outbound network except to localhost**. So the emulator process physically cannot reach the internet except through local services we run.
2. The emulator gets `-http-proxy http://127.0.0.1:<bridgePort>`. Our **bridge** (Node, outside the sandbox) accepts CONNECT and absolute-form HTTP, and forwards everything through the phone's upstream mobile proxy (HTTP or SOCKS5, with auth). It never connects directly. No upstream configured = request fails.
3. The emulator gets `-dns-server 127.0.0.1`. Our **DNS server** (UDP port 53) answers by doing DNS-over-HTTPS to Cloudflare (`1.1.1.1`, SNI `cloudflare-dns.com`) **tunneled through a mobile proxy**.
4. Inside the phone, Android Private DNS is set to `dns.google` (DNS-over-TLS, TCP, so it flows through the bridge too). The local DNS server mostly just bootstraps that.
5. UDP to the internet is impossible (sandbox), so apps fall back from QUIC to TCP, which goes through the proxy. WebRTC/voice calls will not work; that is expected.
6. Timezone: before launch we look up the proxy's exit IP and pass `-timezone <tz>` so the phone's clock zone matches the IP.

If the sandbox can't be used (not macOS, or `sandbox-exec` missing), launching a phone is refused unless env `APL_ALLOW_UNSANDBOXED=1` (only for tests on Linux).

## Layout and file ownership

```
AndroidProxyLab/
  SPEC.md                    (lead)
  README.md                  (mac agent)   user-facing guide, no-terminal steps
  Setup.command              (mac agent)   one-time installer, double-click
  Start.command              (mac agent)   starts dashboard, opens browser
  Stop.command               (mac agent)   stops dashboard + phones
  docs/CLOUD-PHONES.md       (research agent)
  docs/VERIFY.md             (research agent) facts checked + sources
  app/package.json           (lead)  zero runtime dependencies. Node >= 20 built-ins only.
  app/server.js              (server agent)
  app/lib/proxy-url.js       (net agent)
  app/lib/upstream.js        (net agent)
  app/lib/bridge.js          (net agent)
  app/lib/dns.js             (dns agent)
  app/lib/ipcheck.js         (net agent)
  app/lib/sdk.js             (android agent)
  app/lib/adb.js             (android agent)
  app/lib/emulator.js        (android agent)
  app/lib/screen.js          (media agent)  raw screencap -> downscaled PNG (own PNG encoder via zlib)
  app/lib/install.js         (media agent)
  app/sandbox/emulator.sb    (android agent)
  app/lib/config.js          (server agent)
  app/lib/auth.js            (server agent)
  app/lib/tunnel.js          (server agent)
  app/public/index.html, app.js, style.css   (ui agent)
  app/tests/net/...          (net agent) incl. app/tests/helpers/mock-proxies.js (mock HTTP + SOCKS5 upstreams, reusable)
  app/tests/dns/...          (dns agent)
  app/tests/media/...        (media agent)
  app/tests/android/...      (android agent) incl. app/tests/fakes/adb, app/tests/fakes/emulator
  app/tests/server/...       (server agent)
  app/tests/ui/...           (ui agent)
```

Only edit files you own. Tests run with `cd app && node --test --test-concurrency=1 tests/` (Node's built-in runner; test files end in `.test.js`). No npm dependencies in `app/` at runtime. Test-only tooling (e.g. Playwright, already installed globally: `require('playwright')` works) is fine in tests but must not be added to package.json dependencies.

All modules are CommonJS (`require`/`module.exports`). No TypeScript, no build step.

## Ports and names

| Thing | Value |
|---|---|
| Dashboard | `127.0.0.1:7070` (env `APL_PORT` overrides) |
| Bridge for phone N (N = 1, 2, ...) | `127.0.0.1:(17080 + N)` |
| DNS server | port 53 (env `APL_DNS_PORT` overrides; tests use a high port). Try bind `127.0.0.1` first; on EACCES/EADDRNOTAVAIL try `0.0.0.0` and **drop every packet whose source is not 127.0.0.1/::1**. |
| AVD name for phone N | `ProxyLab_N` |
| Emulator console port for phone N | `5560 + 2*(N-1)` (serial `emulator-5560`, `emulator-5562`) |
| Device ids in the API | local phones `p1`, `p2`...; remote ADB devices `r1`, `r2`... |

## Environment variables (all optional; used by tests and power users)

- `APL_PORT` dashboard port
- `APL_DNS_PORT` DNS port
- `APL_DATA_DIR` data dir. Default: macOS `~/Library/Application Support/AndroidProxyLab`, else `~/.androidproxylab`
- `APL_SDK_ROOT` Android SDK root. Else `ANDROID_SDK_ROOT`, `ANDROID_HOME`, `~/Library/Android/sdk`
- `APL_ADB` path to adb (else `<sdk>/platform-tools/adb`, else `adb` on PATH)
- `APL_EMULATOR` path to emulator (else `<sdk>/emulator/emulator`)
- `APL_AVD_HOME` AVD dir (else `ANDROID_AVD_HOME`, else `~/.android/avd`)
- `APL_SANDBOX_EXEC` path to sandbox-exec (default `/usr/bin/sandbox-exec`); empty string = no sandbox
- `APL_ALLOW_UNSANDBOXED=1` allow launching without sandbox (tests only)
- `APL_CLOUDFLARED` path to cloudflared
- `APL_DOH_HOST`, `APL_DOH_SERVERNAME`, `APL_DOH_PORT`, `APL_DOH_CA_FILE`: DoH target overrides (tests point these at a local mock h2 server)
- `APL_IPCHECK_URL`: override for the exit-IP check (tests)
- `APL_BOOT_TIMEOUT_MS` default 240000

## Module contracts

### `lib/proxy-url.js` (net)

```js
parseProxy(str) -> { type: 'http'|'https'|'socks5', host, port: number, username: string|null, password: string|null, raw: string }
  // accepts: scheme://user:pass@host:port, scheme://host:port, user:pass@host:port,
  // host:port:user:pass (password may contain ':'), host:port.
  // schemes: http, https, socks5, socks5h, socks (socks5h/socks -> 'socks5'). Missing scheme -> 'http'.
  // URL-encoded user/pass are decoded. Trims whitespace. Throws Error with a human message on bad input.
  // '{session}' in username or password is kept literally (see withSession).
displayProxy(p) -> 'socks5://gate.example.com:7000 (user: abc***)'   // never shows the password
withSession(p, sessionId) -> copy of p with every '{session}' in username/password replaced by sessionId
hasSessionPlaceholder(p) -> boolean
```

### `lib/upstream.js` (net)

```js
openTunnel(proxy, host, port, { timeoutMs = 15000 } = {}) -> Promise<net.Socket|tls.TLSSocket>
  // Returns a socket that is a raw byte pipe to host:port through the upstream proxy.
  // http/https upstream: CONNECT host:port with Proxy-Authorization: Basic if credentials.
  // socks5: RFC1928 + RFC1929 user/pass auth, CONNECT with ATYP=domain (send hostname, never resolve locally;
  //   use ATYP IPv4/IPv6 when host is an IP literal).
  // Any bytes received past the CONNECT/SOCKS reply are unshifted back onto the socket.
  // Rejects with Error whose message says what failed (e.g. 'proxy auth failed (407)', 'socks5: connection refused by proxy').
```

### `lib/bridge.js` (net)

```js
class Bridge extends EventEmitter {
  constructor({ id, port, host = '127.0.0.1', getUpstream })   // getUpstream(): proxy object or null; called per connection
  async start()          // listen; resolves when listening; rejects on EADDRINUSE with clear message
  async stop()           // close server and destroy all live sockets
  dropConnections()      // destroy all live client+upstream sockets (used after IP rotation)
  stats() -> { bytesUp, bytesDown, activeConnections, totalConnections, failedConnections, lastError: string|null, lastErrorAt: number|null }
  resetStats()
}
```
Behavior: HTTP server on host:port. `CONNECT host:port` -> openTunnel -> `200 Connection Established` -> pipe. Absolute-form requests (`GET http://host/path`) -> open tunnel to host:port(80) and forward the request in origin-form, stripping `Proxy-*` headers, piping bodies both ways; keep-alive from the client must work for sequential requests. Refuse (403) targets that are loopback, private (RFC1918), link-local, CGNAT 100.64/10, unique-local IPv6, or the name `localhost`. If getUpstream() returns null -> 502 with body `No proxy set for this phone`. Upstream failure -> 502. Never fall back to a direct connection. Count bytes in both directions.

### `lib/dns.js` (dns)

```js
class DnsServer extends EventEmitter {
  constructor({ port = 53, getUpstream, dohHost = '1.1.1.1', dohServername = 'cloudflare-dns.com', dohPort = 443, ca = undefined })
  async start() -> { address, port }   // bind rules from the Ports table above
  async stop()
  stats() -> { listening: bool, address, port, queries, answered, failed, lastError, lastErrorAt }
}
```
Each UDP query: if getUpstream() is null -> reply SERVFAIL. Else POST the raw query (ID set to 0) to `https://<dohServername>/dns-query` (content-type `application/dns-message`) over HTTP/2 on a TLS socket (servername = dohServername, ALPN h2) layered on `openTunnel(proxy, dohHost, dohPort)`. Reuse the h2 session; reconnect on error/close or when the upstream proxy object changes. Restore the original ID in the reply. Cache full responses for 60s keyed by question bytes. Malformed packets are ignored. Per-query timeout 8s -> SERVFAIL.

### `lib/ipcheck.js` (net)

```js
checkExit(proxy, { timeoutMs = 15000 } = {}) -> Promise<{ ip, city, region, country, org, timezone, loc }>
```
Through `openTunnel`: primary `https://ipinfo.io/json` (TLS over the tunnel), fallback `http://ip-api.com/json/?fields=status,message,query,city,regionName,country,isp,org,timezone,lat,lon`. Normalize both into the shape above. Env `APL_IPCHECK_URL` (http or https URL returning ipinfo-shaped JSON) replaces the primary for tests.

### `lib/sdk.js` (android)

```js
resolvePaths() -> { sdkRoot|null, adb|null, emulator|null, avdHome, sandboxExec|null }  // using env rules above; checks files exist
listAvds() -> [{ name, path, configPath, systemImageDir|null, systemImageFound: bool, apiLevel|null }]  // reads <avdHome>/*.ini + <name>.avd/config.ini
proxyLabAvds() -> same, filtered to /^ProxyLab_\d+$/ and sorted by N
setupStatus() -> { platform, sdkFound, adbFound, emulatorFound, sandboxAvailable, avds: [...names], systemImageFound: bool }
```

### `lib/adb.js` (android)

All functions take `serial` and return Promises; they spawn adb with argument arrays (never a shell string on the Mac side) and reject with stderr text on failure.
```js
adb(args, { timeoutMs, input, encoding: 'utf8'|'buffer' }) -> stdout
devices() -> [{ serial, state }]          // parses `adb devices`
shell(serial, cmdString, opts)            // adb -s serial shell <cmdString>
getprop(serial, name)
waitForBoot(serial, { timeoutMs })        // polls sys.boot_completed == 1
connect(address) / disconnect(address)    // adb connect host:port
tap(serial, x, y); swipe(serial, x1, y1, x2, y2, ms); key(serial, keycodeOrName); text(serial, str)
  // text: escape for the device shell; spaces -> %s; only printable ASCII supported, others rejected with a clear error
openPlayStore(serial, target)             // target: undefined | package id | play.google.com URL | market:// URL
launchApp(serial, pkg)
listPackages(serial) -> [pkg]             // third-party only
setPrivateDns(serial, hostnameOrOff)      // 'off' -> private_dns_mode off; else hostname mode + specifier
emuKill(serial)
```
Keys accepted by name: back, home, recents, power, volup, voldown, enter, delete, menu (map to KEYCODE numbers).

### `lib/screen.js` (media)

```js
capture(serial, { scale = 2 }) -> Promise<{ png: Buffer, deviceWidth, deviceHeight, width, height }>
encodePng(rgbOrRgbaBuffer, width, height, { channels = 3 }) -> Buffer   // exported for tests
```
Uses `adb exec-out screencap` (raw). Header length = total - w*h*4 (handle 12- and 16-byte headers). Box-downscale by integer `scale` (1-4), drop alpha, encode PNG with zlib (filter type 'Up' or 'Sub' per row). Fallback to `screencap -p` unchanged if the raw parse fails (then width/height read from the PNG IHDR and scale = 1).

### `lib/install.js` (media)

```js
installFile(serial, filePath, originalName) -> Promise<{ ok: true, output, packages: [names] }>
```
`.apk` -> `adb install -r -g`. `.xapk`, `.apks`, `.apkm`, `.zip` -> extract with system `unzip` into a temp dir, `adb install-multiple -r -g <all .apk files>`, push any `Android/obb/<pkg>/*` to `/sdcard/Android/obb/<pkg>/`. Clean temp dirs. Reject with a clear message otherwise.

### `lib/emulator.js` (android)

```js
class PhoneProcess extends EventEmitter {   // one per local phone
  constructor({ n, avdName, bridgePort, dnsServerIp = '127.0.0.1', consolePort })
  get serial()                              // 'emulator-<consolePort>'
  get status()                              // 'stopped'|'starting'|'booting'|'running'|'stopping'|'error'
  get error()                               // string|null
  async start({ timezone = null, showWindow = true, coldBoot = false, privateDns = 'dns.google', ramMB = null })
    // builds args, launches via sandbox-exec (unless sandbox disabled per env rules -> otherwise throws),
    // waits for adb device + boot completed, then setPrivateDns. Emits 'status' on every change.
    // Emulator stdout/stderr are appended to <dataDir>/logs/phone-N.log.
  async stop()                              // emu kill -> wait up to 20s -> SIGTERM -> 10s -> SIGKILL
  buildArgs(opts) -> { cmd, args }          // exported for tests
}
```
Emulator args (in this order): `-avd ProxyLab_N -port <consolePort> -http-proxy http://127.0.0.1:<bridgePort> -dns-server 127.0.0.1 -no-boot-anim -netfast` + `-timezone <tz>` if given + `-no-window` if !showWindow + `-no-snapshot-load` if coldBoot + `-memory <ramMB>` if given. With sandbox: cmd = sandboxExec, args = ['-f', <abs path to app/sandbox/emulator.sb>, <emulator path>, ...emulatorArgs].

### `app/sandbox/emulator.sb` (android)

```
(version 1)
(allow default)
(deny network-outbound)
(allow network-outbound (remote ip "localhost:*"))
(allow network-outbound (remote unix-socket (path-regex #"^/")))
```
(Add comments explaining each line. Seatbelt: the last matching rule wins.)

### `lib/config.js`, `lib/auth.js`, `lib/tunnel.js`, `server.js` (server)

Config file: `<dataDir>/config.json`, written atomically (write temp + rename), mode 0600.
```json
{
  "version": 1,
  "remoteKey": "<random 32 chars, generated on first run>",
  "settings": { "showWindows": true, "matchTimezone": true, "privateDns": "dns.google", "rotateSettleSeconds": 6, "ramMB": null },
  "phones": { "1": { "name": "Phone 1", "proxy": "", "rotateUrl": "", "autoRotateMinutes": 0, "lastTimezone": null } },
  "remotes": [ { "id": "r1", "address": "1.2.3.4:5555", "name": "Cloud phone" } ]
}
```
Phones shown = one per `ProxyLab_N` AVD found (if none found, still show phones 1 and 2 with status 'error', error 'Run Setup first').

`tunnel.js`: `class Tunnel extends EventEmitter { start(port), stop(), state() -> { running, url, error, startedAt } }` spawning `cloudflared tunnel --no-autoupdate --url http://127.0.0.1:<port>`, parsing the first `https://*.trycloudflare.com` URL from its output.

**Auth** (`auth.js`): a request is *local* only if ALL hold: socket remote address is loopback, `Host` header hostname is `localhost` or `127.0.0.1`, and none of these headers exist: `cf-connecting-ip`, `cf-ray`, `x-forwarded-for`, `x-forwarded-host`, `forwarded`. Local requests need no login. Everyone else needs cookie `apl_session=<token>` where token = HMAC-SHA256(remoteKey, 'session') hex; obtained via `POST /api/login {key}` (constant-time compare; 5 failures per minute per IP -> 429). Cookie: HttpOnly, SameSite=Strict, Path=/, Secure when the request is not local, Max-Age 30 days. Unauthenticated non-local requests: `GET /` and static files are served (the page shows a login box); all `/api/*` except `/api/login` and `/api/whoami` -> 401.
**CSRF**: every non-GET `/api/*` request must carry header `X-APL: 1`, else 403.

**HTTP API** (JSON unless stated; errors -> `{ "error": "message" }` with 4xx/5xx):

| Method | Path | Body | Result |
|---|---|---|---|
| GET | `/api/whoami` | | `{ local: bool, authed: bool }` |
| POST | `/api/login` | `{ key }` | `{ ok: true }` + cookie |
| POST | `/api/logout` | | `{ ok: true }` |
| GET | `/api/state` | | State object below |
| PUT | `/api/settings` | partial `settings` | `{ ok, settings }` |
| PUT | `/api/devices/:id` | `{ name?, proxy?, rotateUrl?, autoRotateMinutes? }` (local phones; remotes accept `name` only) | `{ ok, device }` (proxy validated with parseProxy; `''` clears) |
| POST | `/api/devices/:id/start` | `{ coldBoot? }` | `{ ok }` (returns immediately; progress via state) |
| POST | `/api/devices/:id/stop` | | `{ ok }` |
| POST | `/api/devices/:id/rotate` | | `{ ok, exit }` (new session id if `{session}`, GET rotateUrl if set, wait settle, drop bridge connections, re-check exit) |
| POST | `/api/devices/:id/check-ip` | | `{ ok, exit }` |
| POST | `/api/devices/:id/install` | raw file bytes; header `X-Filename` (URI-encoded) | `{ ok, output, packages }` (stream to `<dataDir>/uploads`, 2 GB cap) |
| POST | `/api/devices/:id/playstore` | `{ target? }` | `{ ok }` |
| POST | `/api/devices/:id/launch` | `{ pkg }` | `{ ok }` |
| GET | `/api/devices/:id/packages` | | `{ packages: [..] }` |
| POST | `/api/devices/:id/input` | `{ type: 'tap'|'swipe'|'text'|'key', x, y, x2, y2, ms, text, key }` (coords in device pixels) | `{ ok }` |
| GET | `/api/devices/:id/screen?scale=2` | | `image/png`; headers `X-Device-Width`, `X-Device-Height`; `Cache-Control: no-store` |
| POST | `/api/remotes` | `{ address, name? }` | `{ ok, device }` (adb connect) |
| DELETE | `/api/remotes/:id` | | `{ ok }` (adb disconnect) |
| POST | `/api/tunnel/start` | | `{ ok, tunnel }` |
| POST | `/api/tunnel/stop` | | `{ ok }` |
| GET | `/api/logs/:id` | | `text/plain`, last 200 lines of that phone's emulator log |

State object (`GET /api/state`):
```json
{
  "app": { "version": "0.1.0", "platform": "darwin" },
  "setup": { "sdkFound": true, "adbFound": true, "emulatorFound": true, "sandboxAvailable": true, "systemImageFound": true, "avds": ["ProxyLab_1","ProxyLab_2"], "cloudflaredFound": true },
  "dns": { "listening": true, "address": "127.0.0.1", "port": 53, "queries": 0, "answered": 0, "failed": 0, "lastError": null },
  "settings": { "showWindows": true, "matchTimezone": true, "privateDns": "dns.google", "rotateSettleSeconds": 6, "ramMB": null },
  "devices": [
    { "id": "p1", "kind": "local", "n": 1, "name": "Phone 1", "avd": "ProxyLab_1", "serial": "emulator-5560",
      "status": "stopped", "error": null,
      "proxy": { "set": true, "display": "socks5://gate.example.com:7000 (user: abc***)", "type": "socks5", "sessionRotation": false },
      "rotateUrlSet": true, "autoRotateMinutes": 0, "nextRotateAt": null, "lastRotateAt": null,
      "exit": { "ip": "1.2.3.4", "city": "Chicago", "region": "Illinois", "country": "US", "org": "AS21928 T-Mobile USA", "timezone": "America/Chicago", "checkedAt": 1765000000000 },
      "exitError": null,
      "traffic": { "bytesUp": 0, "bytesDown": 0, "activeConnections": 0, "failedConnections": 0, "lastError": null },
      "startedAt": null },
    { "id": "r1", "kind": "remote", "name": "Cloud phone", "address": "1.2.3.4:5555", "serial": "1.2.3.4:5555", "status": "running", "error": null }
  ],
  "tunnel": { "running": false, "url": null, "error": null, "startedAt": null, "cloudflaredFound": true },
  "remoteKey": "only present for local requests"
}
```
Start flow: refuse if no proxy set. Ensure bridge running -> `checkExit(proxy)` (fail -> status 'error' with the message; do not launch) -> timezone from exit if `matchTimezone` -> coldBoot if timezone differs from `lastTimezone` -> `PhoneProcess.start`. Auto-rotate timer per phone when `autoRotateMinutes > 0` and phone running. Rotation URL is fetched directly from the Mac (not through the proxy), GET, 20s timeout, 2xx = success. The DNS server's `getUpstream` = proxy of the most recently started running phone, else first phone with a proxy set, else null. `SIGINT`/`SIGTERM`: stop phones, tunnel, bridges, DNS, then exit. Static files from `app/public`. Bind `127.0.0.1` only.

### `app/public/*` (ui)

Single page, no framework, no CDN (works offline and through the tunnel). Polls `/api/state` every 2s. Must work on desktop Safari/Chrome and iPhone Safari (responsive). Visual quality matters: clean, modern, dark-mode friendly (prefers-color-scheme), system font stack.
Required UI: header with setup warnings (from `setup`, `dns`) and remote-access panel (start/stop tunnel, URL with copy button, the remote link `<url>/#k=<remoteKey>` with copy button, only when local); one card per device: name (editable), status pill, exit IP + location + carrier/ASN + timezone, traffic used (MB), buttons Start/Stop, Rotate IP, Check IP, Open Play Store (+ optional package/URL field), Install APK (file picker + drag-and-drop with upload progress via XHR), Live screen toggle, Logs link; proxy settings form (proxy string, rotate URL, auto-rotate minutes) with format help (`socks5://user:pass@host:port`, `host:port:user:pass`, `{session}` placeholder). Live screen: `<img>` refreshed by fetching `/api/devices/:id/screen?scale=2` as blob, next frame requested when the previous one finished (self-pacing), click/tap -> tap, drag -> swipe, buttons Back/Home/Recents/Vol+/Vol-/Power, text box -> `text`, Enter key. Coordinates mapped using `X-Device-Width/Height`. Remote devices: add form (ADB address + name), remove button, same controls minus proxy features. Login view when `/api/whoami` says `{local:false, authed:false}`; on load, if `location.hash` has `#k=...`, POST it to `/api/login`, then clear the hash. All non-GET fetches send `X-APL: 1`. Never render server strings with innerHTML (use textContent).
