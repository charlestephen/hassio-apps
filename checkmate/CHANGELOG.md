# Changelog

## 4.2.1

- Upgrading from upstream version 4.2.0 -> 4.2.1

> Upstream v4.2.1: https://github.com/bluewave-labs/Checkmate/releases/tag/v4.2.1
>
> ## What's Changed
>
> **This release fixes infrastructure monitors that went down after upgrading to v4.2.0.** Upgrade to v4.2.1 and they come back up at the next check. You don't need to change any monitor or Capture settings.
>
>   ### Fixes
>
>   - Infrastructure monitors no longer show as down with status code 401. In v4.2.0, Checkmate did not send the Capture secret, so Capture refused every check (#4312)
>   - Infrastructure monitors now use the proxy set on the monitor. Before, the proxy setting had no effect on them
>
>   ### Upgrade notes
>
>   - No new environment variables and no migrations
>   - Monitors that went down on v4.2.0 recover by themselves, and their open incidents close when they do
>   - If an infrastructure monitor has a proxy set, its checks now go through that proxy. Check that the proxy can reach the Capture agent
>
>   ### Maintenance
>
>   - The README links to the Home Assistant integration
>
> **Full Changelog**: https://github.com/bluewave-labs/Checkmate/compare/v4.2.0...v4.2.1

## 4.2.0

- Upgrading from upstream version 4.1.0-1 -> 4.2.0

> Upstream v4.2.0: https://github.com/bluewave-labs/Checkmate/releases/tag/v4.2.0
>
> ## What's Changed
>
> **Long-term history and API keys lead this release.** Checkmate now keeps a daily summary of every monitor, so charts can cover a year or all time, and admins can create API keys to connect other tools such as Home Assistant. Infrastructure monitors get a new details page.
>
>   ### Features
>
>   - Long-term history: Checkmate keeps one daily summary per monitor, and the time range selector gains "Year" and "All" on the uptime, infrastructure, PageSpeed, Docker container and incidents pages, and on the location breakdown of geo checks
>   - "Long-term history" setting controls how long daily summaries are kept, 365 days by default. A notice appears when the selected range is longer than the history available
>   - API keys: admins create and delete keys in the new "API keys" tab in Settings. A key is read-only or read and write, is sent as a bearer token, and is shown once when created
>   - API keys reach monitors, checks, geo checks, incidents, maintenance windows, status pages and tags. Accounts, settings, notification channels and key management stay closed to keys. Each key is limited to 300 requests a minute
>   - `GET /monitors/team/status` returns the status, uptime and response time of every monitor in one response, for tools that poll
>   - `GET /api-keys/current` returns the server version and the key's name, team and scopes
>   - The OpenAPI spec at `/api-docs` says which endpoints accept an API key and the scope each needs. A guide is in `docs/api-keys.md`, with a Home Assistant example
>   - New infrastructure details page with Overview, Disks, Network and RAID tabs, including per-disk and per-interface views
>   - Mattermost notification channel
>   - Telegram alerts can be sent to a topic of a forum group
>
>   ### Fixes
>
>   - Check retention works on MongoDB 5.x and 6.x. Old checks are now removed by the collection's own expiry instead of by the app
>   - Geo checks follow the check retention setting. They were kept indefinitely
>   - A monitor's Capture secret is no longer returned by the API. The edit form shows that a secret is stored, and leaving the field blank keeps it
>   - Exporting and importing monitors as JSON keeps the credentials of TLS Docker hosts, so an imported monitor works
>   - A failed hardware check no longer stores zeros, which skewed averages. Values Capture does not report stay empty instead of showing as 0
>   - The diagnostics page loads without a two-second wait, and no longer fails when one MongoDB statistic cannot be read
>   - A failed Checkmate Connect cloud backup shows the reason it failed
>   - Public status pages show RAM and disk sizes in binary units (GiB, TiB)
>   - Checkmate Connect links point to checkmate.so
>
>   ### Upgrade notes
>
>   - No new environment variables
>   - Migrations 0014 and 0015 build the daily summaries from the checks you still have, on first start. History for "Year" and "All" begins at your current check retention and grows from there
>   - Migration 0016 marks monitors that have a Capture secret
>   - Geo checks older than your check retention are deleted after upgrading
>   - API change: monitor responses no longer include `secret`. They carry `secretSet` instead. The JSON export still includes the secret, and now also the Docker TLS key in the clear
>   - API change: the hardware details endpoint returns a new response shape at `/monitors/hardware/details/:monitorId`, and hardware check values can be `null`
>   - Importing a TLS Docker monitor without its key is now rejected. Export files made before this release do not contain the key
>
>   ### Maintenance
>
>   - Repositories share a MongoDB base class for id conversion, duplicate-key checks and retention
>   - Time and rate limit values are named constants
>   - Diagnostics CPU gauge labels updated to match how CPU usage is now measured
>   - Cottage, Dokploy, Railway, Zeabur, Levelrail, NodeRings, Appdonia and Weeny Cloud added to the README hosting options, and the feature requests board is linked
>
> ## New Contributors
> * @FoggyMtnDrifter made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4193
> * @ALERTua made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4238
> * @AmirHosseinKarimi made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4216
> * @dimovdaniel made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4296
> * @TheoMcCabe made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4295
>
> **Full Changelog**: https://github.com/bluewave-labs/Checkmate/compare/v4.1.0...v4.2.0

## 4.1.0-1

- Initial release.
- Checkmate `4.1.0`: thin wrapper on the official GHCR-only image
  (`node:24-slim`, non-root `node` user upstream) — adds only `jq`, starts
  as root to read Supervisor's options (same trade-off this repository's
  Pocket ID app makes), then `exec`s upstream's own entrypoint and command
  unchanged.
- Wired to this repository's new MongoDB app by default:
  `mongo_host`/`port`/`user`/`password`/`database` build a `mongodb://` URI
  (with `authSource=admin`, since the root user created by `MONGO_INITDB_*`
  lives in the `admin` database); `db_connection_string` overrides it
  entirely for a different setup. Checkmate has no embedded-database mode —
  confirmed from its own `docker/docker-compose.yaml`, an external MongoDB
  is always required.
- `client_host` required at runtime (wrapper exits with a clear error if
  empty); `jwt_secret`/`encryption_key` auto-generate and persist under
  `/data` on first start if left blank. Live-tested and caught a real
  format mismatch: `ENCRYPTION_KEY` must be 32 bytes as standard base64
  (`openssl rand -base64 32`), not hex like `JWT_SECRET` — Checkmate's own
  validator rejected a hex value with "must be 32 bytes as padded standard
  base64".
- Fixed a first-boot bug caught by repeated live testing: the wrapper's
  `log()` helper wrote to stdout, and `gen_secret()` called it right before
  printing the secret — so on first generation only, `KEY="$(gen_secret
  ...)"` captured the log line *and* the secret together, corrupting
  `ENCRYPTION_KEY`/`JWT_SECRET` and intermittently failing Checkmate's own
  env validation. Fixed by sending `log()` output to stderr, which a
  command substitution never captures. Confirmed with 5/5 clean runs
  against a fresh `/data` volume after the fix (0/5 before it).
- Ships an AppArmor profile (`apparmor.txt`).
- `icon.png`/`logo.png` use upstream's own GitHub organization avatar.
