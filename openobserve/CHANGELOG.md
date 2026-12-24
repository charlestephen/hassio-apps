# Changelog

## 1.3.0

- Upgrading from upstream version 1.2.0 -> 1.3.0

> Upstream v1.3.0: https://github.com/openobserve/openobserve/releases/tag/v1.3.0
>
> # OpenObserve v1.3.0 Release Notes
>
> **Download Binaries**: https://openobserve.ai/downloads
>
> **Release Date**: December 23, 2026
> **Previous Version**: v1.2.0
>
> ---
>
> ## Highlights
>
> OpenObserve v1.3.0 brings new data sources, faster search, richer dashboards and alerts, and simpler operations, with contributions from 43 people.
>
> - **More ways to send data** — a Datadog Agent intake plus guided setup for VMware vSphere, SNMP, gNMI and Redfish.
> - **Find anything with ⌘K** — open dashboards, alerts, streams, pipelines and more by name from anywhere.
> - **Faster, clearer search** — index-backed `LIKE` filters, wider result caching, SQL mode for spans and a visual query profile.
> - **Smarter alerts** — separate destinations for warning and critical, tag filters, and notifications that open the right page.
> - **Simpler operations** — one memory budget per node and default data retention per stream type.
>
> ---
>
> ## New Features
>
> ### Security & Access
> - **Post-quantum TLS** — TLS connections now offer hybrid post-quantum key exchange, and internal node and trace-export connections verify certificates. (#17664)
>
> ### Logs & Search
> - **IP address functions in SQL** — match CIDR ranges, group by subnet and tell IPv4, IPv6 and private addresses apart with `ip_cidr_contains`, `ip_subnet`, `is_ipv4`, `is_ipv6` and `is_private_ip`. (#16449)
> - **Visual query profile** — `EXPLAIN ANALYZE` now shows a graph of the distributed query plan with time, rows and compute share for each step and node. (#16067, #16293)
>
> ### Traces & Service Graph
> - **SQL mode, Scope and Group by for spans** — query spans with SQL, narrow them by scope and group them by any field. (#17158)
>
> ### RUM & Product Analytics
> - **Server status for failed requests** — the session player shows what the server actually returned when the browser only saw "No response". (#16358)
>
> ### Alerts & Notifications
> - **Different destinations for warning and critical** — one alert can send its warning level to one place and its critical level to another. (#17470)
> - **Temporary alerts** — create an alert that switches itself off at a set time and is deleted 7 days later unless you keep it, through the API. (#17068)
> - **Open the right page from a notification** — every notification has a button for the related data and, for alerts, one that opens the alert itself. (#16780)
> - **Filter alerts by tag** — narrow the alert list to alerts that carry all the tags you pick. (#17472)
>
> ### Synthetics & Status Pages
> - **"Not measured" runs** — checks that could not be tested are shown apart from real outages in results, alerts and status pages. (#16340)
>
> ### Dashboards
> - **Query variables from any query** — fill a variable from your own SQL or PromQL query and combine its filters with AND/OR groups. (#15355)
> - **Go from a chart point to the data** — right-click a point to view its logs without leaving the dashboard; Enterprise also offers the related traces and metrics. (#16428)
> - **Independent Y-axis for trellis panels** — let each small chart scale to its own values so quiet series are no longer flattened. (#17393)
>
> ### Ingestion & Data Sources
> - **Datadog Agent intake** — send logs, metrics and traces from a standard Datadog Agent by changing only its configuration. (#16597)
> - **SNMP, gNMI and Redfish data sources** — monitor network devices and servers with guided setup and a ready-made dashboard for each. (#17635)
> - **VMware vSphere data source** — guided setup for vCenter metrics and ESXi syslog, with a ready-made dashboard. (#17723)
>
> ### Platform
> - **Command K search** — press ⌘K or Ctrl+K to find and open dashboards, alerts, streams, functions, pipelines, synthetic checks and users by name or ID. (#16872)
> - **Partition level per stream** — choose whether a day's files merge hourly or daily for a logs, metrics or traces stream, or let OpenObserve pick by data volume. (#16396)
> - **Type a time range** — type a range into the time picker, such as a relative, calendar or absolute range, instead of clicking through the calendar. (#17036)
> - **Organization switcher favorites and recents** — star the organizations you use most, jump back to recent ones, search by name or ID and create a new one from the header. (#17105, #17272)
> - **New Home Overview** — one page shows your data streams, alerts and pipelines at a glance. (#15931)
> - **Default data retention per stream type** — `ZO_COMPACT_DATA_RETENTION_DAYS` now accepts separate values for logs, metrics, traces and profiles, such as `30,logs:21,metrics:180`. (#16490)
> - **One memory budget per node** — memory is now split from a single budget with one `ZO_MEMORY_RATIO_*` setting per cache or buffer, so their sizes can no longer add up to more than the node has. (#17201)
>
> ---
>
> ## Improvements
>
> ### Security & Access
> - Ingestion tokens are masked by default and the list shows each token's description. (#17281, #17056)
>
> ### Logs & Search
> - Logs and Traces open on the query editor by default, which suggests search functions filled in with what you typed. (#16916)
> - `LIKE '%text%'` and `ILIKE` filters on indexed fields now use the index. (#16251)
> - Faster text and regular-expression searches, including `str_match`, `re_match` and `re_matches`. (#17197, #17651, #17731)
> - Faster searches that use the index, including ones that match a large share of rows. (#17309, #17329, #17434)
> - More aggregate and histogram queries reuse cached results, including ranked and non-UTC ones. (#16894, #17436, #17550, #17581, #17609, #17605)
> - Faster top-value lookups in field drill downs. (#17738)
> - **Redesigned recent searches** — filter by page and status, star queries and see when and how often each ran. (#16439)
> - The Logs page opens on the `default` stream when nothing else is selected. (#17369)
> - Jump to any month and year in the date picker, and hover the record count to see the exact number. (#18049)
> - A warning explains when a stream's maximum query range shortens the time range you picked. (#17727)
>
> ### Metrics & PromQL
> - Prometheus remote-write requests carrying many metrics wait less on write locks under load. (#17412)
>
> ### Traces & Service Graph
> - Logs and Traces share one Drill down tab for comparing a selection against the rest. (#17547)
> - Searching for a single trace ID now finds it even outside the selected time range. (#18060)
> - The Kubernetes eBPF flows map (formerly Dependencies) can be shown full screen. (#17372, #17709)
>
> ### RUM & Product Analytics
> - Source map upload limits are higher and configurable. (#16477)
>
> ### Profiles
> - Keyboard, accessibility and phone-layout improvements on the Profiles page (beta). (#16915)
>
> …

## 1.2.0

- Upgrading from upstream version 1.1.2-2 -> 1.2.0

> Upstream v1.2.0: https://github.com/openobserve/openobserve/releases/tag/v1.2.0
>
> 📦 Download Binaries from https://openobserve.ai/downloads
>
> undefined

## 1.1.2-2

- Switched the base image from `openobserve/openobserve` (Community, AGPL)
  to OpenObserve's Enterprise Edition image `v1.1.2`, pulled from
  `public.ecr.aws/zinclabs/openobserve-enterprise` — `o2cr.ai` directly
  needs registry credentials this build doesn't have (confirmed: `podman
  pull o2cr.ai/openobserve/openobserve-enterprise:latest` returns "denied:
  Not Authorized"), while the ECR mirror is the identical image, pullable
  with no auth here or in CI.
- Drop-in replacement, confirmed live: ran both images side by side with the
  same `ZO_ROOT_USER_EMAIL`/`ZO_ROOT_USER_PASSWORD`/`ZO_TELEMETRY` env vars
  — identical startup (same SQLite local-mode init, same `/openobserve`
  binary path), identical `/healthz`, identical Basic Auth behavior against
  `/api/default/streams`. No option, entrypoint, or data-layout changes.
  Runs free with no license key; a key (set in-app under Management →
  License) only unlocks Enterprise's paid features, not required to start.
- `org.opencontainers.image.licenses` label corrected from `AGPL-3.0-only`
  (Community's license, wrong for this image) to
  `LicenseRef-OpenObserve-Enterprise` — Enterprise Edition is proprietary,
  not AGPL; see <https://openobserve.ai/legal/enterprise-license>.
- `build.yaml`'s `upstream_docker_image` is now unset rather than pointed at
  the old Docker Hub path: the version tracker's Docker Hub gate
  (`update-upstream-version.py`) only knows how to query Docker Hub, not AWS
  ECR Public, so leaving it set to the old path would make every future
  auto-update refuse to bump with a false "image not found". `upstream_repo`
  still tracks the open-source Community repo's release tags for version
  numbers — confirmed those numbers line up (Enterprise v1.1.2 reports
  itself as exactly `v1.1.2`, same as Community).

## 1.1.2-1

- First release: OpenObserve 1.1.2 with data under `/data/openobserve`.
