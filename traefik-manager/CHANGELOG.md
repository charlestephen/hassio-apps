# Changelog

## 1.16.3

- Upgrading from upstream version 1.15.9 -> 1.16.3

> Upstream v1.16.3: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.16.3
>
> ## v1.16.3
>
> **Enhancements:**
> - **[routes]** A route that uses a Docker or other provider service now shows the address Traefik sends traffic to, with a **Use another port** button that switches it to its own backend with the IP filled in, for containers where Traefik picks the wrong port (HTTP, TCP and UDP, on the host and on agents) ([#326](https://github.com/chr0nzz/traefik-manager/pull/326))
> - **[routes, static config]** Backend TLS settings for servers transports: TLS versions, cipher suites and curve preferences (including post-quantum ones) on a route's transport, and on the default HTTP and TCP servers transports in the static config, plus the strict HTTP servers transport option (Traefik 3.7.22+ or 3.8.2+) ([#327](https://github.com/chr0nzz/traefik-manager/pull/327))
> - **[routes, agents]** Outbound requests now identify themselves: `traefik-manager/<version>`, route checks add `(health check)` so they can be filtered out of access logs, and agents send `traefik-manager-agent/<version>` ([#328](https://github.com/chr0nzz/traefik-manager/pull/328))
> - **[routes]** The HTTP route form groups the options after Pass Host Header into Backend TLS, Timeouts, Headers and Certificate tabs, with a dot on tabs that have values; editing a route opens the first one ([#329](https://github.com/chr0nzz/traefik-manager/pull/329))
>
> **Bug fixes:**
> - **[routes]** Renaming a route to, or creating a route with, a name another route of the same protocol already uses is now refused with an error instead of silently replacing that route (HTTP, TCP and UDP, on the host and on agents) ([#330](https://github.com/chr0nzz/traefik-manager/pull/330))
> - **[notifications, crowdsec, oidc, git backup, agents]** Outbound requests that send credentials no longer follow redirects, and the OIDC provider URL must match the issuer in its discovery document (Microsoft Entra domain tenants keep working) ([#331](https://github.com/chr0nzz/traefik-manager/pull/331))
> - **[traefik]** Traefik API requests from the host no longer follow redirects, matching the agent; a redirect is logged with a hint to use the final URL ([#332](https://github.com/chr0nzz/traefik-manager/pull/332))
>
> Upstream v1.16.2: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.16.2
>
> ## v1.16.2
>
> **Bug fixes:**
> - **[crowdsec]** CrowdSec decision cache no longer grows past the live decisions: it fully resyncs hourly and drops expired decisions, on the host and on agents ([#324](https://github.com/chr0nzz/traefik-manager/pull/324))
>
> Upstream v1.16.1: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.16.1
>
> ## v1.16.1
>
> **Enhancements:**
> - **[auth]** Sensitive account and sign-in changes ask for the current password ([#313](https://github.com/chr0nzz/traefik-manager/pull/313))
> - **[agents]** Agent compose wizard can mount `acme.json` read-write so certificates can be removed through an agent ([#310](https://github.com/chr0nzz/traefik-manager/pull/310))
> - **[static]** Traefik restarts are rate limited, on the host and on agents ([#312](https://github.com/chr0nzz/traefik-manager/pull/312))
> - **[agents]** Agent limits request size and only writes `.yml` or `.yaml` config files ([#305](https://github.com/chr0nzz/traefik-manager/pull/305))
> - **[routes]** Routes load faster on the host and on agents: each config file is read once and Traefik and agent lookups run in parallel ([#319](https://github.com/chr0nzz/traefik-manager/pull/319))
> - **[logs]** Logs tab line count buttons are set in Settings - System Monitoring - Logs or `LOG_LINE_STEPS`, up to 50,000 lines on the host and on agents, and large logs load much faster ([#321](https://github.com/chr0nzz/traefik-manager/pull/321))
>
> **Bug fixes:**
> - **[agents]** Agent reads `RESTART_METHOD` in any case ([#302](https://github.com/chr0nzz/traefik-manager/pull/302))
> - **[agents]** Agent supports a `unix://` `DOCKER_HOST` ([#303](https://github.com/chr0nzz/traefik-manager/pull/303))
> - **[agents]** Agent restart reports Docker API errors before restarting ([#304](https://github.com/chr0nzz/traefik-manager/pull/304))
> - **[auth]** Startup log now shows the OIDC provider URL instead of an empty value ([#306](https://github.com/chr0nzz/traefik-manager/pull/306))
> - **[static]** Agent checks YAML and plugins in use before saving the static config ([#307](https://github.com/chr0nzz/traefik-manager/pull/307))
> - **[static]** Static status answers with the same fields on host and agent ([#308](https://github.com/chr0nzz/traefik-manager/pull/308))
> - **[certs]** Certificate management explains agent errors ([#309](https://github.com/chr0nzz/traefik-manager/pull/309))
> - **[api]** API keys are revoked by id ([#311](https://github.com/chr0nzz/traefik-manager/pull/311))
> - **[static]** Restart limits count every restart an agent reports and never give back more than was taken ([#316](https://github.com/chr0nzz/traefik-manager/pull/316))
> - **[routes]** A config file that fails to parse or has a malformed section no longer breaks the Routes tab: other files still show and the bad file is listed in the config error banner, on the host and on agents ([#320](https://github.com/chr0nzz/traefik-manager/pull/320))
> - **[logs]** Agent Logs tab no longer drops the oldest line when the log is shorter than the selected line count ([#321](https://github.com/chr0nzz/traefik-manager/pull/321))
> - **[ci]** Base branch check on pull requests runs again ([#300](https://github.com/chr0nzz/traefik-manager/pull/300))
>
> **Documentation:**
> - **[tm cli]** tm-docker next to a Linux service Traefik ([#301](https://github.com/chr0nzz/traefik-manager/pull/301))
> - **[tm cli]** `tm forget` and choosing an install when several are known ([#314](https://github.com/chr0nzz/traefik-manager/pull/314))
>
> Upstream v1.16.0: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.16.0
>
> ## v1.16.0
>
> **Enhancements:**
> - **[static]** The entry point form refuses HTTP/3 and a `/udp` entry point on the same port, which stops Traefik from starting, and the raw editor warns about it ([#273](https://github.com/chr0nzz/traefik-manager/pull/273), thanks @stopspazzing)
> - **[middlewares]** The Gatekeeper wizard uses `?rule=` instead of `?policy=`, which needs Gatekeeper v1.0.2 or newer ([#281](https://github.com/chr0nzz/traefik-manager/pull/281))
> - **[routes]** Traefik 3.8: router timeouts, backend read and write timeouts, and backend certificate names ([#286](https://github.com/chr0nzz/traefik-manager/pull/286))
> - **[middlewares]** Traefik 3.8: Tap wizard, and streaming without buffering in the Buffering wizard ([#286](https://github.com/chr0nzz/traefik-manager/pull/286))
> - **[services]** Traefik 3.8: stream the request body to the mirrors of a mirroring service ([#286](https://github.com/chr0nzz/traefik-manager/pull/286))
> - **[static]** Traefik 3.8: reuse the private key on renewal, and the Yaegi v2 plugin engine ([#286](https://github.com/chr0nzz/traefik-manager/pull/286))
> - **[static]** Traefik restarts through a socket proxy with `ALLOW_RESTARTS=1`, `POST=1`, `CONTAINERS=0` and `EVENTS=0`, on the host and on agents. Set `STATIC_CONFIG_PATH`, `TRAEFIK_CONTAINER` and `RESTART_METHOD` explicitly with these settings ([#291](https://github.com/chr0nzz/traefik-manager/pull/291))
> - **[static]** TM and agents show a notice when the socket proxy also lists containers ([#291](https://github.com/chr0nzz/traefik-manager/pull/291))
> - **[static]** A failed Traefik restart shows why, on the host and on agents ([#291](https://github.com/chr0nzz/traefik-manager/pull/291))
> - **[agents]** Changing an agent URL needs the agent's current API key, and an agent URL that answers with a redirect is not followed: set the final URL ([#293](https://github.com/chr0nzz/traefik-manager/pull/293))
> - **[auth]** Turning sign-in on or off, the external auth acknowledgement, saving OIDC, a forced password change and managing an agent's own API keys need a browser session: API keys get `403` ([#292](https://github.com/chr0nzz/traefik-manager/pull/292))
> - **[api]** The settings API returns only the settings it needs ([#294](https://github.com/chr0nzz/traefik-manager/pull/294))
>
> **Bug fixes:**
> - **[routes]** Disabled routes keep showing their certificate resolver, TLS and other settings on web and mobile, and editing one no longer drops settings from its saved configuration ([#274](https://github.com/chr0nzz/traefik-manager/pull/274))
> - **[routes]** Editing a TCP route keeps its `tls.domains` and `tls.options` ([#275](https://github.com/chr0nzz/traefik-manager/pull/275))
> - **[routes]** Fixed TCP routes being saved with `certResolver: __disabled__` when TLS was on and the resolver was set to No TLS ([#278](https://github.com/chr0nzz/traefik-manager/pull/278))
> - **[routes]** Fixed editing or cloning a route dropping TLS domains: every `tls.domains` entry is kept, and TCP clones keep their TLS options ([#279](https://github.com/chr0nzz/traefik-manager/pull/279))
> - **[services]** Deleting or disabling a route no longer removes a service that an `errors` or `tap` middleware uses, deleting such a service is refused, and renaming it updates the middleware ([#282](https://github.com/chr0nzz/traefik-manager/pull/282))
> - **[logs]** Access log lines with quotes in the user agent or referer keep their router, service and duration ([#283](https://github.com/chr0nzz/traefik-manager/pull/283))
> - **[routes]** Saving a route keeps custom `forwardingTimeouts`, and streaming only shows on when its three timeouts match the preset ([#284](https://github.com/chr0nzz/traefik-manager/pull/284))
> - **[plugins]** Editing or updating a plugin keeps its `settings` ([#285](https://github.com/chr0nzz/traefik-manager/pull/285))
> - **[i18n]** Two texts showed in English in several languages ([#288](https://github.com/chr0nzz/traefik-manager/pull/288))
> - **[agents]** An agent update with a body that is not a JSON object is refused with `400` ([#293](https://github.com/chr0nzz/traefik-manager/pull/293))
> - **[build]** `scripts/setup-assets.sh` unpacks vendor assets in its own temporary folder ([#295](https://github.com/chr0nzz/traefik-manager/pull/295))
> - **[routes]** The route detail panel shows Traefik 3.8 router timeouts ([#297](https://github.com/chr0nzz/traefik-manager/pull/297))
> - **[auth]** The login page uses the theme chosen in the browser before the server default ([#296](https://github.com/chr0nzz/traefik-manager/pull/296))
>
> **Documentation:**
> - **[tm cli]** Update Traefik and CrowdSec with `tm update`, or one of them with `tm update traefik` or `tm update crowdsec`, plus `--check`, `--pin`, `--major`, `--hub` and `--adopt` ([#270](https://github.com/chr0nzz/traefik-manager/pull/270))
> - **[readme]** New star history chart ([#272](https://github.com/chr0nzz/traefik-manager/pull/272))
> - **[readme]** New dark and light hero images, and a link to the screenshots ([#289](https://github.com/chr0nzz/traefik-manager/pull/289))
> - **[docker]** Socket proxy examples use `tecnativa/docker-socket-proxy:3.4` pinned by digest with the new settings ([#291](https://github.com/chr0nzz/traefik-manager/pull/291))
> - **[security]** Lists what API keys can do with agents and what needs a browser session ([#292](https://github.com/chr0nzz/traefik-manager/pull/292))
> - **[docs]** Screenshots retaken on Traefik 3.8.0 ([#299](https://github.com/chr0nzz/traefik-manager/pull/299))
> - **[tm cli]** tm 1.16.1: how installs are found, `--dir` with `sudo tm`, service user changes, `tm update` exit code and the release channel ([#298](https://github.com/chr0nzz/traefik-manager/pull/298))

## 1.15.9

- Upgrading from upstream version 1.15.6 -> 1.15.9

> Upstream v1.15.9: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.9
>
> ## v1.15.9
>
> **Enhancements:**
> - **[i18n]** Add Persian ([#260](https://github.com/chr0nzz/traefik-manager/pull/260), [#265](https://github.com/chr0nzz/traefik-manager/pull/265))
> - **[i18n]** Translate the strings added since the last pass in every shipped language, so each one is complete again ([#263](https://github.com/chr0nzz/traefik-manager/pull/263))
> - **[security]** Warn about the Traefik 3.7.20 and 3.8.0 advisories: Brotli memory exhaustion in the Compress middleware, trailing-dot hosts bypassing TLS option conflict detection, and provider credentials left in debug logs ([#261](https://github.com/chr0nzz/traefik-manager/pull/261))
> - **[static]** Set the HTTP/3 advertised port from the entry point form, for when clients reach Traefik on a different port than it listens on ([#253](https://github.com/chr0nzz/traefik-manager/pull/253), thanks @stopspazzing)
>
> **Bug fixes:**
> - **[ui]** Show the icon with its full gradient, so the outer dots fade to purple, in the browser tab, app icon, header and docs ([#269](https://github.com/chr0nzz/traefik-manager/pull/269))
> - **[routes]** A route whose backend drops or rejects `HEAD` requests is no longer reported as down with a 502. The reachability check now retries once with `GET` and uses that answer ([#250](https://github.com/chr0nzz/traefik-manager/pull/250))
> - **[static]** A refused save keeps the form open with what you typed, and keeps the Save button on single-section saves ([#254](https://github.com/chr0nzz/traefik-manager/pull/254))
> - **[static]** An entry point address typed as a bare port (`8080`) is saved as `:8080`, and an invalid address is refused instead of stopping Traefik from starting ([#267](https://github.com/chr0nzz/traefik-manager/pull/267))
>
> **Documentation:**
> - **[static, tm cli]** The HTTP/3 section notes that the tm CLI installer publishes `443:443/udp` when you enable HTTP/3 ([#252](https://github.com/chr0nzz/traefik-manager/pull/252), thanks @stopspazzing)
> - **[mobile]** Google Play, App Store and Obtainium badges on the docs home page, the mobile page and the README, with a one-tap Obtainium install link for the Android app ([#255](https://github.com/chr0nzz/traefik-manager/pull/255), [#256](https://github.com/chr0nzz/traefik-manager/pull/256), [#257](https://github.com/chr0nzz/traefik-manager/pull/257))
> - **[mobile]** Join the iOS beta on TestFlight from the README or the beta docs ([#258](https://github.com/chr0nzz/traefik-manager/pull/258))
>
> Upstream v1.15.8: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.8
>
> ## v1.15.8
>
> **Bug fixes:**
> - **[routes]** Deleting, disabling or switching the service of a route no longer removes a service that a route in another config file still uses ([#246](https://github.com/chr0nzz/traefik-manager/pull/246), thanks @jayhemnani9910)
> - **[routes]** Re-enabling a route keeps edits made to its shared service while the route was disabled
>
> Upstream v1.15.7: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.7
>
> ## v1.15.7
>
> **Enhancements:**
> - **[static]** Explain under Enable HTTP/3 that it also needs the UDP port published and only works on TLS routers ([#233](https://github.com/chr0nzz/traefik-manager/pull/233), thanks @stopspazzing)
>
> **Bug fixes:**
> - **[services]** Editing a weighted, mirroring or failover service no longer replaces every backend with `[object` ([#243](https://github.com/chr0nzz/traefik-manager/issues/243))
> - **[routes]** Show the backend server name and Skip TLS Verification in the route details ([#230](https://github.com/chr0nzz/traefik-manager/discussions/230))
> - **[logs]** Health checks on `/api/health` no longer add an INFO log line per check
> - **[security]** Warn about Traefik advisories GHSA-xv5x-242w-7hf7 (fixed in 3.7.17 and 2.11.61) and GHSA-fh26-gfpp-7xxx (fixed in 3.7.14 and 2.11.58)
> - **[i18n]** Add Korean to the language picker (thanks @WhiPaper)
> - **[webui]** The server switcher list now scrolls when there are many agents ([#232](https://github.com/chr0nzz/traefik-manager/issues/232))
> - **[static]** Title the entrypoint, resolver and plugin forms Edit when editing an existing item ([#235](https://github.com/chr0nzz/traefik-manager/pull/235), thanks @stopspazzing)
> - **[webui]** Hide the no-authentication banner while a raw YAML or diff popout is open, so it no longer covers Save and Close ([#235](https://github.com/chr0nzz/traefik-manager/pull/235), thanks @stopspazzing)
> - **[agent]** Build with Go 1.26.11 for the net/http advisory GO-2026-6859
>
> **Documentation:**
> - **[static]** Add an HTTP/3 section covering UDP, TLS, `advertisedPort` and how to check it ([#234](https://github.com/chr0nzz/traefik-manager/pull/234), thanks @stopspazzing)
> - **[tm-cli]** Document the HTTP/3 install option and the `python3-venv` requirement for the Linux service modes

## 1.15.6

- Upgrading from upstream version 1.15.5 -> 1.15.6

> Upstream v1.15.6: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.6
>
> ## v1.15.6
>
> **Enhancements:**
> - **[i18n]** Add Korean (thanks @WhiPaper)
> - **[static]** Add a global Alias Headers field to System for Traefik 3.7.17 and newer, which sets `global.aliasHeadersStrategy` for every entry point
> - **[routes]** Add a Backend server name (SNI) field to HTTP routes, which sets `serverName` on the route's serversTransport ([#230](https://github.com/chr0nzz/traefik-manager/discussions/230), thanks @sbakker1970)
>
> **Bug fixes:**
> - **[static]** Keep `http3.advertisedPort` when saving an entry point ([#225](https://github.com/chr0nzz/traefik-manager/issues/225), thanks @stopspazzing)
> - **[routes, dashboard]** Name the cause when a route check cannot connect (connection refused, DNS name does not resolve, TLS handshake failed, timed out) instead of a cut-off "Max retries exceeded" message
> - **[agent]** Name the cause when the agent health check fails (DNS name does not resolve, timed out, no route to host, TLS handshake failed) instead of always saying "Connection refused", and show the verification reason for an untrusted agent certificate
> - **[agent, settings]** Name the cause when an agent's routes or proxied calls cannot reach it, and when the Traefik API connection test fails, instead of a generic "Cannot reach agent" or a cut-off "Max retries exceeded" message
> - **[middlewares]** Count Docker label and other provider routers that use a file middleware (`name@file`), instead of showing it as unused, and refuse to delete it while they still do

## 1.15.5

- Upgrading from upstream version 1.15.4-1 -> 1.15.5

> Upstream v1.15.5: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.5
>
> ## v1.15.5
>
> **Enhancements:**
> - **[settings]** Add a Save button with an unsaved changes cue to Settings, Connection
> - **[routes]** Remove domain chips from the route form with a small x
> - **[routes]** Switch domains with one click, Ctrl or Shift click to pick several
> - **[settings]** Accept commas, spaces or new lines between domains, also in `DOMAINS`
> - **[server]** Add the Traefik 3.7.15, 3.7.16 and 2.11.60 advisories to the version check
> - **[static]** Show when `global.aliasHeadersStrategy` (Traefik 3.7.17) applies to an entry point, and offer Keep to opt one out
>
> **Bug fixes:**
> - **[auth]** Generate one first-start password when both workers boot together, instead of logging two where only one works ([#222](https://github.com/chr0nzz/traefik-manager/discussions/222))
> - **[routes, certs]** Refill the wildcard certificate fields when the selected domain changes
> - **[routes]** Make bulk Enable and Disable act on the selected routes again
> - **[plugins]** Show the Restart now banner after editing or removing a plugin, not only after adding one
> - **[static]** Read the header strategy option from the server being edited, and leave it as it is in the file when the Traefik version cannot be read, instead of risking an option that stops Traefik starting
> - **[static]** Label the header strategy on the entry point row with the key that is in the file
> - **[static]** Stop older mobile apps removing `aliasHeadersStrategy` when they save an entry point
> - **[static]** Clear the header strategy when adding an entry point after editing another one

## 1.15.4-1

- Hand off to upstream `/app/scripts/docker-entrypoint.sh` and
  `/app/gunicorn.conf.py` instead of a bare gunicorn invocation (gthread
  workers, timeouts, PUID/PGID).
- Default **Certificate resolver** to `cloudflare` so the UI matches the
  upstream image ENV default.
- Map Home Assistant `/ssl` read-only for `acme.json` under `/ssl/...`.
- Align docs/comments with upstream defaults (`COOKIE_SECURE` is false).
- Recommend setting **Admin password** in options (avoids first-boot
  auto-password ambiguity that existed on older upstream builds).

## 1.15.4

- Upgrading from upstream version 1.15.3 -> 1.15.4

> Upstream v1.15.4: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.4
>
> ## v1.15.4
>
> **Improvements:**
> - **[dashboard]** The card pencil is now labelled Card settings, and Card settings has an Edit route button that opens the route editor ([#219](https://github.com/chr0nzz/traefik-manager/discussions/219))
>
> **Bug fixes:**
> - **[routes, tls]** Show TLS and the default TLS options for routes that get TLS from their entry point, instead of No TLS and an unused profile ([#218](https://github.com/chr0nzz/traefik-manager/issues/218))
> - **[logs]** Show the log date in local time with its time zone, and keep the logged value ([#220](https://github.com/chr0nzz/traefik-manager/issues/220))
> - **[agent, security]** Build the agent with Go 1.26.10 for a crypto/x509 standard library advisory ([GO-2026-6809](https://pkg.go.dev/vuln/GO-2026-6809))
> - **[docs, security]** Update vite to 6.4.5 in the docs toolchain ([GHSA-r825-w8mm-5pxw](https://github.com/advisories/GHSA-r825-w8mm-5pxw), [GHSA-698v-4r3x-3vcv](https://github.com/advisories/GHSA-698v-4r3x-3vcv), [GHSA-587h-7wmj-h5pm](https://github.com/advisories/GHSA-587h-7wmj-h5pm))

## 1.15.3

- Upgrading from upstream version 1.15.2 -> 1.15.3

> Upstream v1.15.3: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.3
>
> ## v1.15.3
>
> **Improvements:**
> - **[settings, security]** Warn about the Traefik 3.7.14 / 2.11.58 advisories ([GHSA-qm9f-w54v-q2qh](https://github.com/traefik/traefik/security/advisories/GHSA-qm9f-w54v-q2qh), [GHSA-cw35-4q88-3rmp](https://github.com/traefik/traefik/security/advisories/GHSA-cw35-4q88-3rmp), [GHSA-53qr-784g-cj35](https://github.com/traefik/traefik/security/advisories/GHSA-53qr-784g-cj35), [GHSA-mhjw-hmjv-p99x](https://github.com/traefik/traefik/security/advisories/GHSA-mhjw-hmjv-p99x), [GHSA-2272-4vv8-65ww](https://github.com/traefik/traefik/security/advisories/GHSA-2272-4vv8-65ww))
> - **[docs]** List the new advisories on the Traefik Hardening page
>
> **Bug fixes:**
> - **[dashboard]** Show the status of routers Traefik splits per entry point, instead of leaving them grey ([#214](https://github.com/chr0nzz/traefik-manager/issues/214), thanks @nofuturekid)
> - **[docker]** Serve the QR code, dagre and Monaco theme files when PUID/PGID is set, instead of failing with a permission error ([#216](https://github.com/chr0nzz/traefik-manager/issues/216))


## 1.15.2

- Upgrading from upstream version 1.15.1 -> 1.15.2

> Upstream v1.15.2: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.2
>
> ## v1.15.2
>
> **Bug fixes:**
> - **[agent, security]** Build the agent with Go 1.26.9 for nine standard library CVEs
> - **[docs, security]** Update source-map-js to 1.2.2 in the docs toolchain ([CVE-2026-93749](https://github.com/advisories/GHSA-68fv-2mgg-jv7q))

## 1.15.1

- Upgrading from upstream version 1.15.0 -> 1.15.1

All notable changes to the Traefik Manager app are documented here.
The version tracks the upstream Traefik Manager release it is built from.

> Upstream v1.15.1: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.1
>
> ## v1.15.1
>
> **Improvements:**
> - **[routes]** The route form warns when TLS is on and a plain http entry point such as `web` is selected, since that route returns 404 on http
> - **[docs]** FAQ entry for `404 page not found`, a LAN only / CGNAT setup for umbrelOS, and the front proxy route for an Umbrel behind another reverse proxy
>
> **Bug fixes:**
> - **[oidc, security]** Update PyJWT to 2.15.0 ([CVE-2026-101918](https://github.com/advisories/GHSA-42vr-xj54-vc7v))
> - **[routes]** Editing or cloning a route without TLS no longer adds `tls: {}` back on save
> - **[config]** A dynamic config with an empty `http:`, `tcp:`, `udp:` or `tls:` key no longer breaks setup and the routes page ([#209](https://github.com/chr0nzz/traefik-manager/discussions/209))

## 1.15.0

- Upgrading from upstream version 1.14.0 -> 1.15.0

> Upstream v1.15.0: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.15.0
>
> ## v1.15.0
>
> **Enhancements:**
> - **[i18n]** Translate the web interface through Weblate
> - **[i18n]** Add French
> - **[i18n]** Add French (Canada)
> - **[i18n]** Add German
> - **[i18n]** Add Spanish
> - **[i18n]** Add Portuguese (Portugal)
> - **[i18n]** Add Portuguese (Brazil)
> - **[i18n]** Add Dutch
> - **[i18n]** Add Chinese (Simplified)
> - **[i18n]** Add Russian
> - **[i18n]** Add Czech
> - **[i18n]** Add Danish
> - **[i18n]** Add English (United States) and English (United Kingdom)
> - **[i18n, settings]** Pick the language from the navigation bar or Settings, Interface, General
> - **[i18n, setup]** Pick the language in the setup wizard and on the sign-in page
> - **[i18n, settings]** Hide the language button in Settings, Interface, Navbar
> - **[i18n]** Open any page in a language with a /fr/ path or a lang query parameter
> - **[i18n]** Show numbers, dates and times in the chosen language
> - **[i18n, agent]** Show agent errors in the chosen language
> - **[i18n, api]** Return API error messages in the chosen language
> - **[api]** Add POST /api/settings/language
> - **[agent, api]** Add error codes to agent error responses
> - **[settings]** Split Settings, Interface into General, Dashboard, Navbar and Tabs
> - **[webui]** Confirm a delete by typing the name of what is being deleted
> - **[routes]** Show and edit middlewares, services and TLS options from other files in the route Raw YAML ([#185](https://github.com/chr0nzz/traefik-manager/issues/185))
> - **[routes]** Autocomplete names and add snippets in the route Raw YAML ([#185](https://github.com/chr0nzz/traefik-manager/issues/185))
> - **[routes]** Block a Raw YAML save that points at something that does not exist ([#185](https://github.com/chr0nzz/traefik-manager/issues/185))
> - **[webui]** Add a Discord link to Settings, About
> - **[webui]** Remove the help translate popup
> - **[docker, agent]** Run as a non-root user with `PUID` and `PGID` (thanks @boazgarty)
>
> **Bug fixes:**
> - **[auth, security]** Block password-only sign-in when the two-factor secret cannot be read
> - **[auth, oidc]** Add `OIDC_REDIRECT_URI` to pin the OIDC callback URL
> - **[auth, security]** Limit wrong two-factor codes on the password reset page
> - **[security]** Stop the Traefik and CrowdSec connection tests from following redirects
> - **[config, security]** Stop `manager.yml` from being treated as a Traefik config
> - **[geoip, security]** Cap the size of the GeoIP download
> - **[auth]** Keep the base path and language after sign-in
> - **[install]** Compile translations on native installs and updates
> - **[webui]** Use the singular for counts of one
> - **[i18n]** Translate dashboard, logs, CrowdSec and server messages as whole sentences
> - **[i18n]** Keep delete and remove buttons red in every language
> - **[i18n, notifications]** Show notifications in each viewer's language and send webhooks in the default language
> - **[i18n]** Translate route health, certificate, CrowdSec, git backup and update messages
> - **[static]** Fix the Logging section summary
> - **[dashboard]** Fix grouping of Files & Data routes in other languages
> - **[dashboard]** Check Traefik's internal routers that have a link, instead of leaving them grey ([#202](https://github.com/chr0nzz/traefik-manager/issues/202), thanks @nofuturekid)
> - **[backups, security]** Harden git backup remote calls (thanks @boazgarty)
> - **[ci, security]** Limit workflow permissions and pin actions (thanks @boazgarty)
>
> **Documentation:**
> - **[i18n]** Add a Languages page
> - **[i18n]** Add a translation guide for developers
> - **[config]** Document default_language and showLangPicker
> - **[agent]** Document agent error codes
> - **[security]** Document `OIDC_REDIRECT_URI` and `TRUSTED_PROXIES`
> - **[routes]** Document the Raw YAML editor
> - **[umbrelos]** Add umbrelOS as an install method ([#190](https://github.com/chr0nzz/traefik-manager/discussions/190))
>
> Upstream v1.14.2: https://github.com/chr0nzz/traefik-manager/releases/tag/v1.14.2
>
> ## v1.14.2
>
> **Enhancements:**
> - **[webui, i18n]** Invite you once to help translate the interface, in a popup that names your browser's language, links Weblate and the translator docs, and can be put off for two weeks or turned off for good ([#184](https://github.com/chr0nzz/traefik-manager/discussions/184))
> - **[docs]** Add a Translations section to the README with the live per-language progress and where to help ([#184](https://github.com/chr0nzz/traefik-manager/discussions/184))
>
> **Bug fixes:**
> - **[webui, routes]** Keep the route Raw YAML editor on the theme the rest of the page uses, instead of staying dark after a switch to light ([#185](https://github.com/chr0nzz/traefik-manager/issues/185))
> - **[routes]** Show the `serversTransports`, middlewares and TLS options a route references in its Raw YAML, and write them back when you save, instead of leaving them out and silently discarding any you added ([#185](https://github.com/chr0nzz/traefik-manager/issues/185))
> - **[routes, webui]** Show the host Traefik resolved on the Routes tab, the route map, the domain filter and certificate matching, so a rule that builds its host with a Go template reads and links like any other route ([#181](https://github.com/chr0nzz/traefik-manager/discussions/181))
> - **[auth, oidc, security]** Verify the provider's id_token before trusting it: check the signature against the provider's JWKS, the issuer, the audience against the client ID, and the expiry, instead of decoding the payload and reading the email and group claims that decide access ([GHSA-4gj3-wgxw-79jj](https://github.com/chr0nzz/traefik-manager/security/advisories/GHSA-4gj3-wgxw-79jj))
> - **[auth, oidc, security]** Refuse an OIDC sign-in where the provider returned no id_token at all, instead of skipping every check above and continuing on the unsigned userinfo response ([GHSA-4gj3-wgxw-79jj](https://github.com/chr0nzz/traefik-manager/security/advisories/GHSA-4gj3-wgxw-79jj))
> - **[auth, oidc, security]** Use an OIDC callback once, by taking the state out of the session when it is checked, and refuse a sign-in whose nonce is missing rather than skipping the comparison, so a callback cannot be replayed
> - **[auth, oidc, security]** Ignore a userinfo response whose sub names a different account than the verified id_token, instead of letting it overwrite the verified claims that decide access
> - **[auth, oidc, security]** Require the provider to say `email_verified` is true before an allowlisted email is accepted. An absent claim, a null, a 0 or an empty string used to pass as verified. If your provider does not send the claim, map it, or allow the account by group instead - the log names the missing claim
> - **[setup, auth, security]** Stop treating a `manager.yml` that cannot be read or parsed as a brand new install. A YAML error, a file that parses to a list or a bare scalar, or any read failure reopened the first-run setup wizard to an unauthenticated visitor, who could set the admin password and get a signed-in session. Setup now refuses to run until the file is fixed or restored
> - **[auth, security]** Write `manager.yml`, `agents.yml` and the secret encryption key so only the account running Traefik Manager can read them, keep a stricter mode you set yourself, and narrow an existing file once at startup. They were created world-readable, and every save undid a manual `chmod`
> - **[notifications, security]** Keep a notification channel's own bot token and webhook URL out of the delivery log. A provider's error usually quotes the request it could not make, so the credential was written to the log on every failed delivery
> - **[auth, security]** Remove control characters from the `next` parameter before checking it, so `next=/<tab>/example.com` can no longer redirect off the site
> - **[auth, security]** Check that an `X-Api-Key` header holds a real key before letting it skip the forced password change. Any value at all used to be enough
> - **[auth]** Say when two-factor is switched on but its secret cannot be decrypted, in Settings and in `GET /api/auth/otp/status`, instead of reporting a second factor that is never asked for. This happens when the encryption key is lost or replaced, which is now also written to the log
> - **[build, security]** Verify every third-party asset the build downloads against a recorded SHA-256, and fail on an HTTP error instead of saving the error page as the asset. The tailwindcss binary the build runs was fetched the same unchecked way
> - **[build, security]** Commit the docs lockfile and stop `npm install` from running dependency lifecycle scripts, closing the path a malicious `postinstall` used in May 2026
> - **[ci, security]** Pin every GitHub Action to a commit rather than a movable tag in the jobs that publish images and sign attestations, and stop leaving the workflow token in `.git/config` for later steps to read
> - **[agent, release, security]** Sign the agent binaries during the release, so `gh attestation verify` can tell a released binary from one added to the release afterwards
> - **[webui, providers]** Show a provider tab's route count as soon as the dashboard loads, for every provider, instead of leaving Internal, Consul, Nomad and the rest blank until the tab is opened
> - **[agent, routes]** Read an agent's router list without treating its completeness flags as routers, which broke the agent routes API and left agent routes unable to load ([#181](https://github.com/chr0nzz/traefik-manager/discussions/181))
> - **[routes, dashboard]** Launch and check a route whose rule builds its host with a Go template, such as ``Host(`plex.{{ env `DOMAINNAME0` }}`)``, by taking the host Traefik resolved from its API instead of the raw template, so the route gets a link, a status dot and a search match like any other, while the config file keeps the template ([#181](https://github.com/chr0nzz/traefik-manager/discussions/181))
> - **[dashboard]** Say a route's host comes from a template Traefik has not resolved, instead of "the rule has no host", when Traefik reports no router for it ([#181](https://github.com/chr0nzz/traefik-manager/discussions/181))
>
> **Documentation:**
> - **[dashboard]** Describe how a route with a templated host rule is launched and checked ([#181](https://github.com/chr0nzz/traefik-manager/discussions/181))
> - **[agent]** Check the checksum, and the new build attestation, when installing an agent binary by hand
>
> 1 older upstream releases omitted.

## 1.14.0

- Update to Traefik Manager 1.14.0 from upstream.

## 1.13.5

Initial release.

- Thin Home Assistant wrapper around the official
  `ghcr.io/chr0nzz/traefik-manager:1.13.5` image (multi-arch: `aarch64`,
  `amd64`).
- Upstream's own gunicorn process is preserved; the app only injects
  configuration as environment variables before exec'ing it.
- `manager.yml`, the dynamic config, and backups are persisted under this
  app's `/data` volume by default, so they survive updates and reinstalls.
- Full environment-variable surface exposed as app options, including:
  - Connection to the Traefik API (URL, basic auth, TLS verification).
  - Config file paths (dynamic config, static config, ACME JSON, access log,
    plugins directory).
  - Authentication (admin password, session/cookie settings, proxy hop
    trust).
  - Automatic Traefik restart after a static-config change (`proxy`,
    `poison-pill`, or `socket` method).
  - **OIDC/SSO** login with email/group allow-lists.
  - **CrowdSec** integration (LAPI URL, bouncer key, machine credentials,
    mTLS).
  - GeoIP database path, agent API rate limit, sub-path serving, log level.
