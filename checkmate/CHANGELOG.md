# Changelog

## 4.4.0

- Upgrading from upstream version 4.3.0 -> 4.4.0

> Upstream v4.4.0: https://github.com/bluewave-labs/Checkmate/releases/tag/v4.4.0
>
> ## What's Changed
>
> **Monitor groups lead this release.** Monitors can be put into groups, and each monitor list shows one collapsible section per group. The first account can be protected with an optional setup token, the login and register pages no longer depend on the server answering before they render, and the app loads less code up front.
>
>   ### Features
>
>   - Monitor groups: a monitor can belong to one group, chosen on the monitor form. The Uptime, Infrastructure, PageSpeed and Docker lists show a card per group with its monitors' status counts, which opens to that group's table. Monitors with no group are listed separately
>   - Groups are managed in a new "Groups" tab in Settings, where they can be created, renamed and deleted
>   - A monitor's actions menu can add it to a group, move it to another group, or remove it from its group
>   - Monitor lists can be filtered by group
>   - Groups are available through the REST API, API keys and the MCP server
>   - Optional setup token: set `SETUP_TOKEN` on the server and the first account can only be created by someone who enters the same value on the register page. Without it, registration works as before and the server logs a warning at startup while no account exists. The install command in the README generates one
>   - The public status page's browser tab title shows the page's current health and updates as it changes (#4103)
>   - The public status page's chart mode can be set in the URL with `?view=histogram` or `?view=heatmap`, and the URL follows the toggle (#4379)
>   - Swedish translation (#4411)
>
>   ### Fixes
>
>   - A status page can only reference monitors from its own team, and a deleted monitor is removed from every status page that listed it (#4215)
>   - A monitor that was already down before a maintenance window or a pause no longer sends a second down notification when checks resume, and a monitor that recovers in the meantime sends its recovery and closes its incident (#4200)
>   - Hardware monitors keep a threshold alert open when a single check fails. It was resolved and the alert counters reset, even though the server was still over its limit (#4422)
>   - Telegram alerts whose error text contains HTML are delivered. Telegram rejected them and the alert was lost. Long messages are shortened to Telegram's limit (#4106)
>   - ntfy alerts are delivered for monitors with emoji or non-Latin characters in their name (#4420)
>   - Deleting a monitor removes it from its maintenance windows (#4428)
>   - The monitor search matches text literally. Searching for text such as `(eu` returned an error (#4424)
>   - Renaming a tag to a name that is taken returns a clear 409 instead of a server error (#4425)
>   - The geo checks map loads. The content security policy blocked its worker and map tiles (#3964)
>   - Migration 0009 resumes from its backup after an interrupted run, instead of failing on every start or leaving check history in the backup collection (#4419)
>   - Helm chart: a startup probe keeps a pod from being restarted while database migrations are still running (#4416)
>   - The login and register pages share one setup check. The login form shows without waiting for it, and the register page shows "Unable to reach server" and retries when the server does not answer, instead of the first-account form
>   - When a session expires, the app signs out and goes to the login page without a full reload. Opening the login page while signed in goes to the dashboard
>   - Two registrations arriving at the same moment on a new install can no longer both become superadmin
>   - A status page that does not exist or is unpublished shows "Status page not found" instead of a blank page
>   - A page that fails to render shows an error with a Reload button instead of a blank screen, and the app reloads once when a file from an older version can no longer be fetched after an upgrade
>
>   ### Performance
>
>   - Languages other than English are loaded only when selected, which cuts the main script from 1,329 kB to 849 kB gzipped
>   - The public status page and the login pages no longer load the signed-in app's code
>   - Response time charts render one tooltip per chart instead of one per bar, so opening a group or a long monitor list is faster
>   - The page loading spinner waits 250 ms before it appears, so fast page changes no longer flash it
>
>   ### Upgrade notes
>
>   - One new optional environment variable: `SETUP_TOKEN`. It is only read while no account exists, so existing installs do not need it. Hosting templates that want to protect first-time setup should pass it through
>   - No new migrations
>   - API change: `GET /auth/users/superadmin` returns `{ superAdminExists, setupTokenRequired }` in `data` instead of a bare boolean
>   - API change: `POST /auth/register` accepts `setupToken`. It returns 403 when the token is wrong or missing, and 409 when another registration is still running
>   - API change: monitors carry a `groupId`, and groups have their own endpoints under `/groups`
>   - API change: `PATCH /tags/:id` returns 409 when the name is taken
>   - Helm chart: new values `api.probes.startup` and `worker.probes.startup`, allowing up to 30 minutes by default
>
>   ### Maintenance
>
>   - Build, format and lint checks run only for the side of the repo a pull request changes
>   - Telegram and Matrix share one HTML escape helper
>   - The four monitor lists share one actions menu and one list controller
>   - The `version` script stages the client and server package files together
>   - NoctHost is added to the one-click deployments in the README (#4414)
>
> ## New Contributors
> * @gthotla made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4379
> * @Collert made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4106
> * @cccampb2 made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4103
> * @0xNorin made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4411
> * @dakshhhhh16 made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4416
> * @DanielChernov7 made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4414
> * @NotAFlightRisk made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4420
> * @KrishnDhola made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4422
>
> **Full Changelog**: https://github.com/bluewave-labs/Checkmate/compare/v4.3.0...v4.4.0

## 4.3.0

- Upgrading from upstream version 4.2.1 -> 4.3.0

> Upstream v4.3.0: https://github.com/bluewave-labs/Checkmate/releases/tag/v4.3.0
>
> ## What's Changed
>
> **A built-in MCP server leads this release.** AI agents such as Claude and Codex can now work with your monitors, incidents, maintenance windows, notification channels, status pages and tags, signing in with an API key. API keys gain a role, stored secrets are no longer returned by the API, and Checkmate tells you in the app when a new incident opens.
>
>   ### Features
>
>   - MCP server: Checkmate serves the Model Context Protocol at `/api/v1/mcp`, with 34 tools for monitors, checks, incidents, maintenance windows, notification channels, status pages, tags and server diagnostics. It is off by default. An admin switches it on in the "API keys" tab in Settings, with no restart
>   - An agent signs in with an API key and is offered only the tools its key allows. The page that shows a new key also shows the setup for your agent, ready to copy. A guide is in `docs/mcp.md`
>   - API keys have a role, User or Admin, chosen with the scope when the key is created. A User key sees what any team member sees. An Admin key also reaches what only admins see, and is needed to change anything. The key list shows each key's role and scope
>   - API keys reach notification channels and server diagnostics, which were closed to keys
>   - A `write` scope now includes `read` for the same area, and reading an admin-only endpoint needs an Admin key with a `read` scope instead of a `write` scope
>   - In-app incident notifications: a bell shows how many incidents opened since you last looked, with a drawer listing them. The count also shows in the browser tab title, and a toast appears when a new incident arrives
>   - HTTP monitors can send custom request headers, set on the advanced step of the monitor form
>   - Docker monitors can reach a plain `tcp://` host without TLS. A "Use TLS" switch, on by default, appears for `tcp://` hosts, with a warning when it is off
>   - Hovering a sidebar item opens a card that explains the area, with examples and a link to the docs
>
>   ### Fixes
>
>   - Stored secrets are no longer returned by the API: proxy passwords, the PageSpeed API key and email password in Settings, and a notification channel's bot token, webhook URL and ntfy topic. Forms show that a value is stored, and leaving the field blank keeps it
>   - Deleting a tag or notification channel no longer removes it from another team's monitors (#4361)
>   - A user invited with uppercase letters in their email can log in (#4360)
>   - Geo checks show a location as down when it cannot reach the target. Those results were dropped (#4337)
>   - Extending a one-time maintenance window keeps it until its new end time. It could be deleted at the old one (#4334)
>   - Editing only the start or only the end of a maintenance window through the API can no longer save a window that ends before it starts
>   - Uptime detail tables return to the first page when the date range changes, instead of showing an empty page (#4333)
>   - Editing a Docker monitor to turn TLS off, or to move it to a host that does not use TLS, removes its stored CA, certificate and key
>   - Critical advisories in maplibre-gl and cross-spawn are cleared
>
>   ### Upgrade notes
>
>   - No new environment variables
>   - Migration 0017 sets when each user last saw their notifications, so existing incidents do not show as new
>   - Migration 0018 moves a channel's webhook URL from `address` to `webhookUrl`, and PagerDuty's integration key to `accessToken`
>   - Migration 0019 marks proxies, settings and notification channels that have a stored secret
>   - Migration 0020 gives every API key a role. A key with any `write` scope becomes an Admin key and any other key a User key, so existing keys can do what they could before
>   - API change: secrets are write-only. Responses carry a flag in place of the value: `passwordSet` on proxies, `pagespeedKeySet` and `emailPasswordSet` in settings, and `accessTokenSet`, `webhookUrlSet` and `topicSet` on notification channels. On edit, an empty or omitted secret is kept, a value replaces it, and `clear<Field>: true` removes it
>   - API change: webhook, Slack, Discord, Teams, Rocket.Chat and Mattermost channels take their URL in `webhookUrl`, and PagerDuty takes its key in `accessToken`. They no longer use `address`
>   - API change: API key responses include `role`, and `POST /api-keys` accepts one
>   - An Admin key can read every monitor's secrets through the JSON export, even with a read-only scope. Give one only to a tool you would trust with those
>
>   ### Maintenance
>
>   - The OpenAPI spec says which role of API key each endpoint needs, and MCP tools are generated from the same route tables as the REST API
>   - Secret fields share one helper on the server and one form field in the client
>   - Boolean query and body values are parsed by one helper
>   - An end to end test covers hardware monitors, and the shutdown tests no longer leave a timer running
>
> ## New Contributors
> * @PavelKopecky made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4359
> * @SRohithkanna made their first contribution in https://github.com/bluewave-labs/Checkmate/pull/4347
>
> **Full Changelog**: https://github.com/bluewave-labs/Checkmate/compare/v4.2.1...v4.3.0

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
