# Changelog

## 0.95.0

- Upgrading from upstream version 0.94.0 -> 0.95.0

> Upstream 0.95.0: https://github.com/activepieces/activepieces/releases/tag/0.95.0
>
> Activepieces 0.95.0 docks the AI chat beside every page. Admins get an Account settings page, several verified email domains and a SAML on/off switch. 157 pieces get clearer step settings, and Gmail, Microsoft Excel 365, Slack, Microsoft Teams and Todoist get a round of fixes.
>
> > [!IMPORTANT]
> > **Self-hosted:** read **Before you upgrade** first. Workers now run **one flow at a time** by default, and an **invalid environment variable now stops the app from starting**.
>
> ## ⚠️ Before you upgrade
>
> ### Self-hosted setup
>
> | What changed | What to do |
> | --- | --- |
> | **Workers run one flow at a time by default.** `AP_WORKER_CONCURRENCY` now defaults to `1` instead of `5`, so the same workers handle a fifth of the concurrent flows. (#17923) | If you don't set it: set `AP_WORKER_CONCURRENCY=5` on every worker to keep today's capacity, or run five times as many workers, each sized for one flow (about 0.5 vCPU and 1 GB). |
> | **Invalid environment variables stop the app and workers from starting.** Before, they were only logged as warnings. Booleans must be exactly `true` or `false`. Numbers must be whole and in range: `0`, `-1`, `10.5` and `30s` are refused. URLs, lists and enums are checked too. (#18037) | Search your current logs for `[validateEnvPropsOnStartup]`, and fix every variable listed there before you upgrade. |
> | **Prewarm is one variable.** `AP_PREWARM_CACHE_ON_STARTUP` and `AP_SKIP_PREWARM_CODES` are removed, and code steps are no longer prewarmed. (#17984) | If you set `AP_PREWARM_CACHE_ON_STARTUP=true`, set `AP_ENABLE_PREWARM_PIECES=true` on your workers instead. |
> | **`AP_CACHE_BASE_PATH` is removed.** The cache is always `/usr/src/app/cache` in the main image and `/app/cache` in the worker-only image. (#17920) | Remove the variable, and mount any cache volume at that path. |
> | **`AP_QUEUE_UI_ENABLED` is removed.** The queue UI at `/api/ui` is on whenever `AP_QUEUE_UI_USERNAME` and `AP_QUEUE_UI_PASSWORD` are both set. (#17921) | Remove the variable. To keep the UI off, unset the username and password. |
>
> ### Flows and MCP clients (all editions)
>
> | What changed | What to do |
> | --- | --- |
> | **Code steps with no imports run as ES modules, in strict mode.** They start faster, but assigning to an undeclared variable now throws `ReferenceError`. Steps that import a package or use `require` run as before. (#18171) | Declare each variable where it is first assigned (`total = 0` becomes `let total = 0`), then publish the flow again. |
> | **`ap_get_piece_props` no longer returns the project's connections** to external MCP clients. (#16984) | Call `ap_list_connections` instead. |
>
> ### Pieces
>
> 47 pieces change behavior in this release. Existing steps keep running on the piece version they were built with, so a change only applies when you upgrade a step. They are summarized under **Piece breaking changes** at the end of these notes, and each one is explained with its fix on the [Breaking Changes](https://www.activepieces.com/docs/install/reference/breaking-changes) page.
>
> ## ✨ What's new
>
> ### AI chat, beside every page (Enterprise and Cloud)
>
> - **Docked everywhere.** The chat sits beside every page, or opens full page at `/chat`, with the same conversation in both. On phones it opens as a bottom sheet, and it has keyboard shortcuts. (#17375, #17376, #17382, #17386)
> - **Knows where you are.** The chat knows the page, flow or table you have open. It opens what it edits, offers a link instead of moving you while you're busy, and marks what it changed in the builder. Open flows and tables refresh when the chat creates, deletes or turns them on. (#17387, #17511, #17385, #17512, #17510, #17519)
> - **New cards** for questions, pickers, approvals, results, artifacts and flow builds, plus a live build card while a flow is being built. (#17965, #18156, #16986)
> - **Faster flow building.** The chat builds a flow with routers in one call and batches edits. (#16985)
> - **History and models.** A history list with rename and delete, the chat title as the conversation switcher, and a model picker in the composer that shows up to 30 models per provider. (#17381, #17380, #17977, #18235)
> - **For platform admins,** the chat can read and change platform settings, and it describes each change it makes. (#17781, #18002)
> - The chat warns you when a message looks like an API key, and it builds automations, not standalone apps. (#18234, #18297)
>
> ### Account and platform admin
>
> - **Account settings** is now its own page. Users can edit their name, and Cloud users can change their own email. (#17925, #17989)
> - **Several email domains:** add, verify and remove them on the Authentication page. (#17677)
> - **SAML SSO** has an on/off switch. Existing SAML setups are migrated automatically. (#17884)
> - **Analytics:** Impact moves into platform admin as Analytics. (#17955)
> - **Large admin tables are paginated:** users, templates, secret managers, event destinations and trigger health. Users can be filtered by status, and deactivated users are hidden by default. (#17193, #17191)
> - **Admin settings** pages show loading states, report errors where they happen, and offer a retry. (#17785)
> - **`connection.failed` event** in audit logs and event destinations when a connection moves to an error state. (#18217)
> - The Turnstile captcha now protects more public authentication endpoints. (#17798)
>
> ### Builder and runs
>
> - **Outdated steps are marked** on the canvas, and you can update every step of the same piece at once. (#18013)
> - **Open a subflow's run** straight from its Call Flow step. (#18019)
>
> ### AI, agents and knowledge bases
>
> - **More embedding providers:** knowledge bases can embed through LiteLLM, OpenAI-compatible and Cloudflare AI Gateway keys, and they re-index when you change the embedding model. (#18030, #18179, #18033)
> - **Self-hosted web search:** AI web search can run on your own SearXNG. (#17986)
> - **MCP clients can list and run your saved agents.** (#18243)
> - AI capabilities check the service key when you save it. (#18015)
> - The settings now say clearly that choosing an AI tier swaps the model everywhere. (#18127)
>
> ### Self-hosting and operations
>
> - **Prometheus metrics:** `GET /v1/worker-machines/sandbox-metrics/prometheus` reports sandbox memory, V8 heap and per-piece memory for every worker. Self-hosted only. (#17811, #17809)
> - **`AP_RECYCLE_SANDBOX_AT`:** recycle a reused sandbox once its memory reaches a percentage of `AP_SANDBOX_MEMORY_LIMIT`. (#17813)
> - **S3 without keys:** leave `AP_S3_ACCESS_KEY_ID` and `AP_S3_SECRET_ACCESS_KEY` unset to use the AWS default credentials (IAM role, IRSA or instance profile). `AP_S3_USE_IRSA` is deprecated. (#17918)
> - **`AP_USE_CDN_FOR_BUNDLES`** (off by default): download official piece bundles from the Activepieces CDN, with npm as the fallback. (#17918)
> - The `latest` Docker image tag now follows the newest self-hosted release. (#17981)
>
> ### Translations
>
> - Connection fields, repeatable rows, hint text and output labels can now be translated. (#18245)
> - The chat greeting, chat errors and not-found pages now appear in your language. (#18042, #18045, #18099)
>
> ## 🐞 Fixes
>
> - API Redis connections no longer drop every 30 seconds. (#18300)
> - A failed publish keeps the previous flow version live. (#18212)
> - A Slack retry of the same event no longer runs the flow twice. (#18125)
> - Webhooks from QuickBooks and other CloudEvents senders now start flow runs. (#17665)
> - OAuth2 connections finish when the provider's COOP header drops `window.opener`. (#17978)
> - Large uploads go straight to S3 instead of through the proxy. (#17641)
> - Values picked in the data selector reach custom properties and are never stale. (#18178)
>
> <details>
> <summary><b>All other fixes</b></summary>
>
> **Agents and AI**
> - A flow stops when its agent step runs too long. (#18307)
> - Flow agents no longer finish with empty output fields. (#18304)
> - Agents on Claude Sonnet 5.5 and Opus 5.5 no longer fail on their last step. (#18302)
> - A chat turn no longer fails after loading a skill on Claude 5 models. (#18194)
> - Agents whose MCP tool uses a token, API key or headers save again after a reload. (#18221)
> - Agent tools keep working when a piece release renames a field, and they pick a real option in dropdowns whose values are objects. (#18100, #18101)
> …
>
> 1 older upstream releases omitted.

## 0.94.0

- Upgrading from upstream version 0.93.0-2 -> 0.94.0

> Upstream 0.94.0: https://github.com/activepieces/activepieces/releases/tag/0.94.0
>
> ## Highlights
>
> * **Process in Batches** – a new step that splits a long list into batches, runs each batch as its own run in parallel, and continues when every batch has finished. [Docs](https://www.activepieces.com/docs/flows/process-in-batches)
> * **Faster code steps** – Deno code steps are much quicker. In our test, a loop of 300 small code steps went from about 118 ms to about 50 ms per step.
> * **Workers stop gracefully** – when a worker stops for a deploy or a scale-in, it now finishes the flows it is running instead of cutting them off and restarting them from step 1.
> * **LiteLLM as an AI provider** – connect your LiteLLM proxy, and its models are discovered and their spend tracked. The AI provider dialog is redesigned.
> * **Live tables** – an open table updates as soon as someone else, a flow or the AI changes it.
> * **Next run on the toggle** – a flow tells you when it runs next, right next to its on/off toggle.
> * **Chat memory import** – new chat users can bring their memory from ChatGPT or Claude.
> * **Pieces** – new pieces for Sage Intacct, Datalab, Jira Service Management and Salla; a New Button Click trigger for Slack; AI agent actions for ActiveCampaign, beehiiv, Buffer, Fireflies, Microsoft Dynamics CRM, Spotify, Stability AI, YouTrack and more; and triggers that no longer miss or repeat events in Google Sheets, Google Calendar, Google Drive, HubSpot, Postgres, RSS, Airtable and others.
>
> ## Upgrade notes
>
> * **Pieces** – several pieces change their behaviour or output in this release (Google Sheets, Gmail, HubSpot, Postgres, RSS and others). Read the [Breaking Changes](https://www.activepieces.com/docs/install/reference/breaking-changes) page before you upgrade.
> * **Stopping workers** – a stopping worker now waits for its running flows, up to `AP_FLOW_TIMEOUT_SECONDS` + 105 seconds. The bundled `docker-compose.yml` sets `stop_grace_period: 705s` and the Helm chart sets `terminationGracePeriodSeconds`. If you run workers another way, give them the same grace period (for `docker run`, `--stop-timeout 705`), or runs are still cut off when a worker stops (#17579).
> * **Code steps** – new and edited code steps always run on Deno. A code step that was moved back to the legacy runtime keeps it until someone edits the step; the edit moves it to Deno (#17686).
>
> ## All changes
>
> ### 🔌 Pieces
>
> * fix(pieces): Google Gemini model list now shows Gemini 3 and newer text models (#17774) @majewskibartosz
> * feat(slack): New Button Click trigger (#17780) @OdaiAhmed99, @AdamSelene, @claude
> * feat(sage-intacct): new piece: contacts, customers, vendors, invoices, bills, payments, lookups (#17770) @OdaiAhmed99
> * fix(okta): new event removes its Okta event hook when the flow is turned off (#17737) @sanket-a11y, @claude
> * fix(wrike): new task, folder and subtask triggers fire once per matching event (#17732) @sanket-a11y, @claude
> * fix(google-sheets): row triggers stop sending duplicate, blank and lost rows; header-row fixes (#17454) @OdaiAhmed99
> * fix(schedule): show real GMT offsets in the timezone dropdown (#17729) @sanket-a11y, @claude
> * fix(salesforce): New Case in Queue runs once when a Case re-enters the queue between checks (#17725) @sanket-a11y, @claude
> * feat(http-oauth2): make Scopes optional on the HTTP (OAuth2) connection (#17626) @OdaiAhmed99
> * fix(slack): hide the self-hosted setup notes on Cloud (#17694) @othmanemad, @claude
> * fix(microsoft-excel-365): new row in table uses column names, append rows to a table loads values (#17657) @kishanprmr
> * fix(microsoft-excel-365): worksheets with # in the name work in every step (#17656) @kishanprmr
> * fix(imap): new email polls by arrival time, downloads only new emails, keeps emails on attachment failure (#17654) @kishanprmr
> * fix(discord): new member on big servers, message-only channel dropdown, all servers listed (#17651) @kishanprmr
> * fix(microsoft-todo): new list trigger fires whatever order graph returns lists in (#17633) @kishanprmr
> * fix(microsoft-outlook): one oversized attachment no longer fails New Attachment (#17631) @kishanprmr
> * fix(apify): stop actor log streaming from crashing the engine (#17540) [@box-activepieces[bot]](https://github.com/apps/box-activepieces), @claude, @kishanprmr
> * feat(google-cloud-storage): add Workload Identity Federation (OIDC) auth (#16592) @fabio-kozlowski, @claude, @kishanprmr
> * feat(ai): litellm provider with model discovery, spend tracking and image glue (#17558) @Louai-Zokerburg
> * fix(slack): drop requests older than five minutes on arrival (#17529) @lina-alomari
> * feat(fireflies-ai): let AI agents search, read and manage Fireflies meetings (#17322) @OdaiAhmed99
> * fix(todoist): send UTC windows and give Task Completed a real sample (#17394) @OdaiAhmed99
> * fix(google-sheets): keep row snapshots when a live flow is republished (#17404) @Louai-Zokerburg
> * feat(fireberry): add AI agent actions and output schemas, fix writes and trigger (#17122) @OdaiAhmed99
> * feat(jira-data-center): clearer step forms, a Transition Issue action and triggers that no longer skip issues (#17488) @ibrahim-abuznaid, @claude
> * fix(salla): accept mapped numeric ids and stop silent drops (#17484) @ibrahim-abuznaid, @claude
> * feat(microsoft-dynamics-crm): manage contacts, accounts, leads and opportunities with new triggers and AI tools (#17485) @OdaiAhmed99
> * feat(datalab): convert, extract, split and fill documents with Datalab from flows and AI agents (#17486) @ibrahim-abuznaid, @claude
> * feat(jira-service-management): manage service desk requests on Jira Cloud and Data Center (#17483) @ibrahim-abuznaid, @claude
> * fix(salla): update orders, add customers and hide products without changing the wrong records (#17460) @ibrahim-abuznaid, @claude
> * feat(salla): run Salla store orders, products, customers and coupons from flows and AI agents, with real-time store triggers (#17440) @ibrahim-abuznaid, @claude
> * feat(manychat): add AI actions, output schemas and fix Send Content auth (#17418) @OdaiAhmed99
> * fix(airtable): fire view entrants, survive Trigger Field renames, load samples from quiet tables (#17397) @OdaiAhmed99
> * fix(postgres): run New Row once per row, keep tied rows, compare timestamps in the database (#17355) @OdaiAhmed99
> * fix(rss): RSS triggers fire each new item once per feed, even when feeds are slow, failing, huge or oldest-first (#17313) @OdaiAhmed99
> * fix(hubspot): poll CRM search oldest first and stop missing changes, stage entries, list joins (#17391) @OdaiAhmed99
> * fix(google-calendar): Google Calendar triggers fire once per event, catch up after late checks and no longer stall or miss events (#17315) @OdaiAhmed99
> * fix(wordpress): new post fires once on any site timezone, for backdated posts and bursts (#17392) @OdaiAhmed99
> * fix(youtube): New Video stops re-firing old videos and follows channel changes (#17393) @OdaiAhmed99
> * fix(apitable): load the newest records as New Record sample data, not only the last 24 hours (#17395) @OdaiAhmed99
> * fix(google-drive): wait between download retries and let Test page past an empty first page (#17450) @OdaiAhmed99
> * fix(gmail): stop leaking proxy credentials in New Email and Send Email output (#17452) @OdaiAhmed99
> * fix(google-docs): let New Document Test page past an empty first page (#17451) @OdaiAhmed99
> * fix(google-drive): file triggers no longer drop, stall or repeat on failed downloads, partial searches or large backlogs (#17314) @OdaiAhmed99
> * fix(google-sheets): row triggers match rows by content, quote tab names, fix Get Next Rows (#17356) @OdaiAhmed99
> * fix(google-tasks): let new task ignore edits with run on (#17330) @OdaiAhmed99
> * feat(google-docs): fill a copy of a template and see which placeholders were filled (#17410) @ibrahim-abuznaid, @claude
> * fix(github): stop Update Issue (Agent) clearing labels and assignees (#17409) @ibrahim-abuznaid, @claude
> * feat(beehiiv): manage subscribers, tags, segments and posts from agents (#17368) @OdaiAhmed99
> * fix(google-forms): let New Response ignore edited responses (Run on) (#17329) @OdaiAhmed99
> * feat(buffer): create, edit and schedule posts across channels from agents (#17369) @OdaiAhmed99
> * feat(stability-ai): generate, edit, upscale and restyle images with Stable Image and SD 3.5 (#17302) @OdaiAhmed99
> * feat(youtrack): manage projects, sprints, work items and articles from agents (#17234) @OdaiAhmed99
> * fix(http): let the request timeout cover connecting and keep the fetch error cause (#17320) @Louai-Zokerburg
> * fix(flows): list polling trigger test samples newest first, in the order the trigger returned them (#17321) @Louai-Zokerburg
> * feat(spotify): control playback, browse the catalog and manage playlists from agents (#17235) @OdaiAhmed99
> * feat(activecampaign): manage contacts, deals, tasks and automations from AI agents and flows (#17303) @OdaiAhmed99
> * fix(slack): handle a failed forward of an approval button click (#17262) @kishanprmr, @claude
>
> ### ⛓️‍💥 Breaking Changes
>
> * fix(google-sheets): row triggers stop sending duplicate, blank and lost rows; header-row fixes (#17454) @OdaiAhmed99
> * feat(fireflies-ai): let AI agents search, read and manage Fireflies meetings (#17322) @OdaiAhmed99
> * feat(fireberry): add AI agent actions and output schemas, fix writes and trigger (#17122) @OdaiAhmed99
> * feat(microsoft-dynamics-crm): manage contacts, accounts, leads and opportunities with new triggers and AI tools (#17485) @OdaiAhmed99
> * feat(manychat): add AI actions, output schemas and fix Send Content auth (#17418) @OdaiAhmed99
> * fix(postgres): run New Row once per row, keep tied rows, compare timestamps in the database (#17355) @OdaiAhmed99
> * fix(rss): RSS triggers fire each new item once per feed, even when feeds are slow, failing, huge or oldest-first (#17313) @OdaiAhmed99
> * fix(hubspot): poll CRM search oldest first and stop missing changes, stage entries, list joins (#17391) @OdaiAhmed99
> * fix(google-calendar): Google Calendar triggers fire once per event, catch up after late checks and no longer stall or miss events (#17315) @OdaiAhmed99
> * fix(gmail): stop leaking proxy credentials in New Email and Send Email output (#17452) @OdaiAhmed99
> * fix(google-drive): file triggers no longer drop, stall or repeat on failed downloads, partial searches or large backlogs (#17314) @OdaiAhmed99
> * fix(google-sheets): row triggers match rows by content, quote tab names, fix Get Next Rows (#17356) @OdaiAhmed99
> * fix(google-tasks): let new task ignore edits with run on (#17330) @OdaiAhmed99
> * fix(github): stop Update Issue (Agent) clearing labels and assignees (#17409) @ibrahim-abuznaid, @claude
> * feat(beehiiv): manage subscribers, tags, segments and posts from agents (#17368) @OdaiAhmed99
> …

## 0.93.0-1

- Initial release.
- Activepieces `0.93.0`: thin wrapper on the official Debian-based image,
  `exec`s upstream's own entrypoint (`tini -- docker-entrypoint.sh`)
  unchanged, which picks `WORKER_AND_APP` mode by default (server + worker
  in one process, confirmed from reading that entrypoint script directly).
- Runs fully standalone by default: `db_type: pglite` (embedded database)
  and `redis_type: memory` (embedded queue), matching upstream's own
  standalone configuration path — no external dependencies required.
  Setting `db_type: postgres`/`redis_type: standalone` plus the matching
  host/port options wires this repository's own PostgreSQL/Valkey apps in
  instead.
- `frontend_url` required at runtime (wrapper exits with a clear error if
  empty); `encryption_key`/`jwt_secret` auto-generate and persist under
  `/data` on first start if left blank, matching the Authentik/Pocket ID
  apps' own pattern for secrets.
- `execution_mode` exposes only the two Activepieces sandbox modes that need
  no special container privileges (`UNSANDBOXED`, `SANDBOX_CODE_ONLY`); the
  two that need `CAP_SYS_ADMIN`/privileged mode are left to `env_vars`.
- Ships an AppArmor profile (`apparmor.txt`).
- `icon.png`/`logo.png` use upstream's own GitHub organization avatar.

## 0.93.0-2

- Fixed a first-boot bug caught by testing on a real Supervisor: the
  wrapper's `log()` helper wrote to stdout, and `gen_secret()` called it
  right before printing the secret — so on first generation only,
  `KEY="$(gen_secret ...)"` captured the log line *and* the secret
  together, corrupting `AP_ENCRYPTION_KEY`/`AP_JWT_SECRET` and failing
  Activepieces' own startup validation (`AP_ENCRYPTION_KEY is missing or
  invalid`). The same bug as Checkmate's — both wrappers used the same
  `gen_secret()` pattern. Fixed by sending `log()` output to stderr.
