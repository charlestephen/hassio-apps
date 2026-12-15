# Changelog

## 0.167.0

- Upgrading from upstream version 0.166.0 -> 0.167.0

> Upstream v0.167.0: https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.167.0
>
> The OpenTelemetry Collector Contrib contains everything in the [opentelemetry-collector release](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.167.0), be sure to check the release notes there as well.
>
> ## Unmaintained Components
>
> These components are marked as [Unmaintained](https://github.com/open-telemetry/opentelemetry-collector/blob/main/docs/component-stability.md#unmaintained) and will eventually be removed from our community distributions. If you depend on these components we need your help to support them.
>
> - exporter/logicmonitorexporter
> - exporter/logzio
> - extension/avro_log_encoding
> - receiver/namedpipe
> - receiver/riakreceiver
> - receiver/solace
>
> ## End User Changelog
>
> ### 🛑 Breaking changes 🛑
>
> - `connector/routing`: Remove the stable connector.routing.defaultErrorModeIgnore feature gate. (#52859)
>   The gate reached its scheduled removal version (v0.166.0). The default `error_mode` remains `ignore`;
>   referencing the gate now results in an error.
>   
> - `exporter/alertmanager`: Enable exporter-level batching by default (#53588)
> - `exporter/awskinesis`: Removing non standard field values for compression types. (#53390)
>   - "flate" is replaced by "deflate"
>   - "noop" is replaced either "", "none"
>   
> - `exporter/awskinesis`: Enable exporter-level batching by default (#53588)
> - `exporter/azure_monitor`: Enable exporter-level batching by default (#53588)
> - `exporter/clickhouse`: Enable exporter-level batching by default (#53588)
> - `exporter/clickhouse`: Upgrade trace table with better compression, text indices (#50878)
> - `exporter/datadog`: Enable exporter-level batching by default (#53588)
> - `exporter/dataset`: Enable exporter-level batching by default (#53588)
> - `exporter/doris`: Enable exporter-level batching by default (#53588)
> - `exporter/googlemanagedprometheus`: Enable exporter-level batching by default (#53588)
> - `exporter/influxdb`: Enable exporter-level batching by default (#53588)
> - `exporter/opensearch`: Enable exporter-level batching by default (#53588)
> - `exporter/prometheus`: Promote the `pkg.prometheus.KeepIdentifyingResourceAttributes` feature gate to beta. (#48890)
>   `service.name`, `service.namespace`, and `service.instance.id` are now preserved as labels on `target_info` by default in addition to `job` and `instance`.
>   To temporarily restore the legacy behavior of stripping these attributes from `target_info`, pass `--feature-gates=-pkg.prometheus.KeepIdentifyingResourceAttributes`.
>   
> - `exporter/prometheus`: Remove the deprecated `add_metric_suffixes` (`Config.AddMetricSuffixes`) configuration option and the stable `exporter.prometheusexporter.DisableAddMetricSuffixes` feature gate. (#53366)
>   Use `translation_strategy` instead of `add_metric_suffixes` (for example, `translation_strategy: UnderscoreEscapingWithoutSuffixes` replaces `add_metric_suffixes: false`), and remove `exporter.prometheusexporter.DisableAddMetricSuffixes` from `--feature-gates`.
>   
> - `exporter/prometheus_remote_write`: Promote the `pkg.prometheus.KeepIdentifyingResourceAttributes` feature gate to beta. (#48890)
>   `service.name`, `service.namespace`, and `service.instance.id` are now preserved as labels on `target_info` by default in addition to `job` and `instance` (and `target_info` is emitted even when a resource only contains identifying attributes).
>   To temporarily restore the legacy behavior of stripping these attributes from `target_info`, pass `--feature-gates=-pkg.prometheus.KeepIdentifyingResourceAttributes`.
>   
> - `exporter/sematext`: Enable exporter-level batching by default (#53588)
> - `exporter/sentry`: Enable exporter-level batching by default (#53588)
> - `exporter/signalfx`: Remove traces support after a period of deprecation (#53988)
>   Traces support is removed after a period of deprecation. Use the OTLP exporter to send traces data instead.
>   
> - `exporter/syslog`: Enable exporter-level batching by default (#53588)
> - `exporter/tinybird`: Enable exporter-level batching by default (#53588)
> - `pkg/coreinternal`: Remove the stable internal.coreinternal.goldendataset.EmitV1NetworkConventions and internal.coreinternal.goldendataset.DontEmitV0NetworkConventions feature gates. (#52581)
>   The gates reached their scheduled removal version (v0.166.0). goldendataset already generates
>   `network.local.address`, `network.peer.address`, and `server.address` unconditionally; referencing
>   either gate now results in an error.
>   
> - `processor/filter`: Remove the deprecated legacy `include`/`exclude` match configuration. Use OTTL conditions instead. (#47233)
>   Removed options are `spans`, `metrics.include`, `metrics.exclude`, `metrics.regexp`, `logs.include` and `logs.exclude`.
> - `processor/resource_detection`: `gcp` detector: report Cloud Functions 2nd gen (Cloud Run functions) as `gcp_cloud_run` instead of `gcp_cloud_functions` (#48159)
>   The upstream `go.opentelemetry.io/contrib/detectors/gcp` detector checks `K_CONFIGURATION` before
>   `FUNCTION_TARGET`, so Cloud Functions 2nd gen (Cloud Run functions) now reports
>   `cloud.platform: gcp_cloud_run` (with `cloud.resource_id` under `//run.googleapis.com/.../services/...`).
>   Cloud Functions 1st gen continues to report `cloud.platform: gcp_cloud_functions`.
>   
> - `processor/resource_detection`: `gcp` detector: report only the machine type in `host.type` on GCE instances (#50604)
>   Previously, `host.type` on GCE reported the full metadata path
>   (`projects/<project-number>/machineTypes/<machine-type>`).
>   It now reports only the machine type (for example, `e2-standard-2`), matching the host semantic conventions.
>   
> - `receiver/k8s_cluster`: Change the default metric reporting interval to 60s (#52726)
>   To change the collection interval back to the previous default, set the configuration:
>   ```
>   receivers:
>     k8s_cluster:
>       collection_interval: 10s
>   ```
>   
> - `receiver/kubelet_stats`: Promote the `receiver.kubeletstats.cpuUsageScrapeBased` feature gate to stable. (#49477)
>   CPU usage is always calculated from consecutive `*.cpu.time` samples and can no longer be read from the kubelet's `UsageNanoCores`. The gate can no longer be disabled.
> - `receiver/prometheus`: Promote `receiver.prometheus.UseTargetUrlForServerAddress` feature gate to beta. (#52565)
>   `server.address`, `server.port`, and `url.scheme` now reflect the actual host, port, and scheme of the scraped target (`__address__` and `__scheme__` after relabeling) rather than values relabeled into `instance`. If the scraped target host is `localhost`, a loopback IP (`127.0.0.1` or `::1`), or an unspecified IP (`0.0.0.0` or `::`), `server.address` is omitted even when `instance` is relabeled to a hostname.
>   To temporarily restore the previous behavior, disable the feature gate with `--feature-gates=-receiver.prometheus.UseTargetUrlForServerAddress`.
>   
> - `receiver/prometheus_remote_write`: Promote `receiver.prometheus_remote_write.disableJobSplit` feature gate to beta. (#53277)
>   The `job` label is now mapped directly to `service.name` without splitting on `/` into `service.namespace` and `service.name`.
>   To temporarily restore the previous behavior, disable the feature gate with `--feature-gates=-receiver.prometheus_remote_write.disableJobSplit`.
>   
> - `receiver/sql_server`: Emit `sqlserver.page.split.rate` on direct SQL connections. (#52425)
>   This metric is enabled by default, so direct-connection users will start receiving it.
>
> ### 🚩 Deprecations 🚩
>
> - `extension/asapclient`: Marking this extension as deprecated. (#53668)
> - `processor/isolation_forest`: Rename the 'isolationforest' processor to 'isolation_forest'. The old 'isolationforest' type remains available as a deprecated alias. (#45339)
> …

## 0.166.0

- Upgrading from upstream version 0.165.0-11 -> 0.166.0

> Upstream v0.166.0: https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.166.0
>
> The OpenTelemetry Collector Contrib contains everything in the [opentelemetry-collector release](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.166.0), be sure to check the release notes there as well.
>
> ## Unmaintained Components
>
> These components are marked as [Unmaintained](https://github.com/open-telemetry/opentelemetry-collector/blob/main/docs/component-stability.md#unmaintained) and will eventually be removed from our community distributions. If you depend on these components we need your help to support them.
>
> - exporter/logicmonitorexporter
> - exporter/logzio
> - extension/avro_log_encoding
> - receiver/namedpipe
> - receiver/riakreceiver
> - receiver/solace
>
> ## End User Changelog
>
> ### 🛑 Breaking changes 🛑
>
> - `cmd/opampsupervisor`: Remove the deprecated `reports_remote_config` capability option. (#49763)
>   Supervisor configs that still set `reports_remote_config` fail to load. Use `accepts_remote_config`, which enables both the AcceptsRemoteConfig and ReportsRemoteConfig OpAMP capabilities.
>   
> - `exporter/azure_blob`: Change the type of the `auth.client_secret` and `auth.connection_string` options to `configopaque.String` so they are redacted when the configuration is printed. (#53192)
> - `exporter/elasticsearch`: Default to at-least-once retries on transport errors, client timeouts, bulk HTTP 400, 401, 403, 404, 409, 429, 500, 502, 503, and 504, and document status 429, 500, 502, 503, and 504 (#52551)
>   HTTP client timeouts are always retried. This is not configurable and cannot be reverted.
>   `retry::retry_on_document_status` no longer follows `retry::retry_on_status`.
>   To keep the previous default codes, set `retry::retry_on_status` and `retry::retry_on_document_status` to `[429]`.
>   If you set `retry::retry_on_status` and did not set `retry::retry_on_document_status`, set `retry::retry_on_document_status` to that same list. For example, `retry_on_status: [429, 500]` also needs `retry_on_document_status: [429, 500]`.
>   
> - `exporter/prometheus`: Promote the `exporter.prometheusexporter.DisableAddMetricSuffixes` feature gate to stable. (#35459)
>   The deprecated `add_metric_suffixes` setting is now unconditionally ignored and `translation_strategy` is always used.
>   Remove `-exporter.prometheusexporter.DisableAddMetricSuffixes` from `--feature-gates`; disabling this gate now causes a startup error, and the gate will be removed in v0.167.0.
>   
> - `exporter/prometheus`: Promote the `exporter.prometheus.DisableResourceToTelemetryConversion` feature gate to beta. (#48861)
>   The deprecated `resource_to_telemetry_conversion` configuration section is now disabled by default in favor of `resource_constant_labels`.
>   To temporarily restore the legacy behavior, pass `--feature-gates=-exporter.prometheus.DisableResourceToTelemetryConversion`.
>   
> - `exporter/pulsar`: Change the type of the `auth.oauth2.private_key` option to `configopaque.String` so it is redacted when the configuration is printed. (#53260)
> - `exporter/rabbitmq`: Change the type of the `connection.auth.plain.password` option to `configopaque.String` so it is redacted when the configuration is printed. (#53258)
> - `exporter/sematext`: Change the type of the `metrics.app_token` and `logs.app_token` options to `configopaque.String` so they are redacted when the configuration is printed, and stop including them in validation errors. (#53321)
> - `exporter/signalfx`: Exclude and deprecate metrics produced by the default translation rules that are not used by Splunk Observability Cloud built-in content. (#52847)
>   The following metrics are now excluded by default: `memory.total`, `process.cpu_time_seconds`,
>   `system.disk.operations.total`, `system.network.io.total`, `system.network.packets.total`.
>   They can be re-enabled with `include_metrics`, which logs a deprecation warning naming the replacement.
>   
> - `extension/azure_auth`: Change the type of `service_principal.client_secret` to `configopaque.String` so it is redacted when the configuration is printed. (#53193)
> - `extension/azure_encoding`: Promote the extension.azureencoding.EmitV1LogConventions and extension.azureencoding.DontEmitV0LogConventions feature gates from Beta to Stable. (#52858)
>   The gates can no longer be disabled. The extension now always emits `exception.message`
>   and no longer emits the deprecated `error.message` attribute.
>   
> - `extension/cfgarden_observer`: Change the type of the `cloud_foundry.auth` `password`, `access_token`, `refresh_token` and `client_secret` options to `configopaque.String` so they are redacted when the configuration is printed. (#53197)
> - `extension/db_storage`: Change the type of the `datasource` option to `configopaque.String` so it is redacted when the configuration is printed. (#53200)
> - `extension/headers_setter`: Change the type of the header `value` option to `configopaque.String` so it is redacted when the configuration is printed. (#53263)
> - `extension/oidc`: Replace `ParseSigned` with `ParseSignedCompact` meaning JSON tokens are now rejected where they used to be accepted. (#52688)
> - `extension/solarwindsapmsettings`: Change the type of the `key` option to `configopaque.String` so it is redacted when the configuration is printed. (#53318)
> - `pkg/coreinternal`: Remove the stable internal.coreinternal.goldendataset.EmitV1RPCConventions and internal.coreinternal.goldendataset.DontEmitV0RPCConventions feature gates. (#52580)
>   The gates reached their scheduled removal version (v0.166.0). goldendataset already generates
>   `rpc.method` and `service.peer.name` unconditionally; referencing either gate now results in an error.
>   
> - `pkg/faro`: Promote pkg.translator.faro.EmitV1DeploymentEnvironmentConventions and pkg.translator.faro.DontEmitV0DeploymentEnvironmentConventions feature gates from Beta to Stable. (#52504)
>   The gates can no longer be disabled. The Faro translator now always emits `deployment.environment.name`
>   and no longer emits the deprecated `deployment.environment` attribute.
>   
> - `processor/resource_detection`: The `gcp` detector now emits `gcp.cloud_run.job.task_index` as an integer instead of a string. (#52807)
> - `processor/signing`: Change the type of the inline `private_key` and `hmac_key` options and the OpenBao `token` option to `configopaque.String` so they are redacted when the configuration is printed. (#53320)
> - `processor/verify`: Change the type of the inline `hmac_key` option to `configopaque.String` so it is redacted when the configuration is printed. (#53314)
> - `receiver/aws_s3`: Limit decompressed objects buffered by non-streaming decoders with s3downloader.max_unmarshal_size. (#53137)
>   The default limit is 256 MiB; increase s3downloader.max_unmarshal_size for larger objects. Streaming decoders are not subject to this limit.
> - `receiver/azure_blob`: Change the type of the `connection_string` and `event_hub.endpoint` options to `configopaque.String` so they are redacted when the configuration is printed. (#53196)
> - `receiver/azure_event_hub`: Change the type of the `connection` and blob checkpoint store `connection` options to `configopaque.String` so they are redacted when the configuration is printed. (#53195)
> - `receiver/azure_monitor`: Convert Azure Monitor metric units to UCUM, for example `Bytes` to `By`. (#52325)
> - `receiver/azure_monitor`: Change the type of the `client_secret` option to `configopaque.String` so it is redacted when the configuration is printed. (#53194)
> - `receiver/cloudflare`: Change the type of the `logs.secret` option to `configopaque.String` so it is redacted when the configuration is printed. (#53201)
> - `receiver/github`: Change the type of the webhook `secret` option to `configopaque.String` so it is redacted when the configuration is printed. (#53199)
> - `receiver/gitlab`: Change the type of the webhook `secret` option to `configopaque.String` so it is redacted when the configuration is printed. (#53198)
> - `receiver/huaweicloudcesreceiver`: Change the type of the `proxy_password` option to `configopaque.String` so it is redacted when the configuration is printed. (#53262)
> - `receiver/kafka`: Remove the deprecated `partition_processing.max_buffered_batches` option. (#52922)
>   Use `partition_processing.max_prefetch.batches` instead.
> - `receiver/oracledb`: Change the type of the `datasource` and `password` options to `configopaque.String` so they are redacted when the configuration is printed. (#53261)
> - `receiver/prometheus_remote_write`: Enforce PRW 2.0 HTTP POST method, `snappy` block-format `Content-Encoding` (`415` with `Accept-Encoding` on unsupported encodings, `400` on framed streams), RFC 9110 `Content-Type` parsing with `mode` validation, and RFC 7694 `Accept` headers on `415` responses. (#53273)
>   `compression_algorithms` now defaults to `["snappy"]`, and the `snappy` decoder rejects framed Snappy streams (`400 Bad Request`).
>   Configure `compression_algorithms` explicitly for non-`snappy` encodings, or enable `x-snappy-framed` for framed Snappy streams.
>   
> - `receiver/pulsar`: Change the type of the `auth.oauth2.private_key` option to `configopaque.String` so it is redacted when the configuration is printed. (#53259)
> - `receiver/redfish`: Remove the `insecure` server setting, use `tls::insecure_skip_verify` instead. (#52499)
> - `receiver/redfish`: Change the `temperature.reading` metric value type from int to double to support decimal readings. (#53087)
> - `receiver/snmp`: Change the type of the `community` option to `configopaque.String` so it is redacted when the configuration is printed. (#53319)
> - `receiver/sql_query`: Change the type of the `datasource` option to `configopaque.String` so it is redacted when the configuration is printed. (#53317)
> - `receiver/sql_query`: Update the default scraping interval to 60s (from 10s) (#53345)
>   You can set the collection interval back to 10s with:
>   ```
>   receivers:
>     sql_query:
>       collection_interval: 10s
>   ```
>   
> - `receiver/sql_server`: Change the type of the `datasource` option to `configopaque.String` so it is redacted when the configuration is printed. (#53316)
> - `receiver/ssh_check`: Change the type of the `password` option to `configopaque.String` so it is redacted when the configuration is printed. (#53315)
> - `receiver/webhook_event`: Change the type of the `required_header.value` option to `configopaque.String` so it is redacted when the configuration is printed, and compare it in constant time. (#53313)
> …

## 0.165.0-11

- No functional change. Version bump only, to force CI to rebuild and push a
  fresh image and get Supervisor hosts to re-pull it — the previous image
  wasn't downloading.

## 0.165.0-10

- Add `compression` option (default `gzip`), applied to every `otlphttp`
  exporter (traces, metrics, logs). `gzip` was already the collector's own
  default with no config needed (confirmed in the OTel Collector's own
  exporter README); this just exposes it as a real option, including
  `zstd`/`snappy`/`zlib`/`deflate`/`lz4`/`none`. Deliberately does not touch
  `prometheus_remote_write_endpoint`'s exporter, which only supports
  `snappy` — confirmed in its own README, mandated by the remote_write
  protocol itself, not user-configurable the same way.

## 0.165.0-9

- Fix: the journald receiver's `directory:` config was pinned to
  `/var/log/journal` whenever it existed. Live-tested against a real
  Supervisor host and caught a real bug: that host keeps *live* data only in
  `/run/log/journal` (runtime journal), while `/var/log/journal`
  (persistent) exists but had no recent entries -- so the receiver was
  silently reading a stale directory and exporting nothing, no error at all.
  Dropped `directory:` entirely; journalctl's own default path discovery
  merges both persistent and runtime journals when mounted at their real
  standard paths, confirmed live.

## 0.165.0-8

- Fix: journald logs (which is where this app's own `journald`-receiver code
  already looked) were never actually collected by default, because
  `config.yaml` never requested the top-level `journald: true` option --
  Supervisor only mounts `/var/log/journal`/`/run/log/journal` when an app
  asks for it. Confirmed live on a real Supervisor host that Docker's own
  default logging driver there is `journald` (`docker info
  --format '{{.LoggingDriver}}'` -> `journald`, every container included) --
  so this one option, with no other permission or Protection Mode change,
  recovers both Docker container logs and Home Assistant/Supervisor system
  logs through the existing `journald` receiver. Confirmed via upstream HA
  docs that `journald` needs no Protection Mode change and mounts read-only.

## 0.165.0-7

- Default export target is now [OpenObserve](../openobserve/): new
  `openobserve_url`/`openobserve_organization`/`openobserve_username`/
  `openobserve_password`/`openobserve_stream` options build the
  `http://<host>/api/<org>` endpoint and the `Authorization: Basic` header
  automatically (OpenObserve has no option for that header on its own side —
  confirmed against its own OTLP ingestion docs). `otlp_endpoint`/
  `otlp_*_endpoint` remain exactly as before and always win over OpenObserve
  for the signal(s) they cover, so Mimir, VictoriaMetrics, or any other
  OTLP/Prometheus backend still work unchanged (doc'd under "Other backends"
  in DOCS.md); credentials are only attached to exporters actually pointed at
  the configured OpenObserve URL. `prometheus_remote_write_endpoint` is
  unchanged.

## 0.165.0-6

- The Home Assistant Prometheus scrape now uses port `80` by default (was `8123`). The new
  **Home Assistant port** option changes it; set `8123` if Home Assistant is on its default port.

## 0.165.0-5

- Publish the collector's self-metrics on host port `8889` by default (was `8888`, shared with
  Gluetun and Tang). The container still listens on `8888`; the host port is changeable under **Network**.
- Docker stats now go through the Docker Socket Proxy app (new `docker_host` option, default
  `tcp://dd815a57-docker-socket-proxy:2375`) instead of the raw socket. The app no longer asks for
  `docker_api`, so Protection mode stays on, and it no longer exits on its first start when the socket is
  not mounted. If the proxy is not reachable the collector starts without Docker stats and logs why.

## 0.165.0-4

- Rebuild as Docker schema2 manifests (`oci-mediatypes=false`). `--provenance=false`
  alone still published OCI image manifests that GHCR returns as 404 to classic
  Docker Accept headers; Supervisor install stayed "won't download".

## 0.165.0-3

- Rebuild without Buildx provenance/SBOM attestations so GHCR tags are plain
  image manifests again. HA Supervisor could not resolve the OCI index
  (`unknown/unknown` attestation) and failed to download the add-on image.

## 0.165.0-2

- Fix generated default config for Collector Contrib `0.165.0`: replace removed
  `service.telemetry.metrics.address` with a Prometheus pull reader on `:8888`
  so the add-on starts again.
- Docs: placeholder-only OTLP endpoint examples (no private hostnames).

## 0.165.0-1

- Slim image: drop `hassio-addons/base` (s6/bashio unused) for Alpine 3.24 +
  jq + ca-certificates; still COPY the upstream contrib binary and exec it.

## 0.165.0

- Upgrading from upstream version 0.164.0 -> 0.165.0

> Upstream v0.165.0: https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.165.0
>
> The OpenTelemetry Collector Contrib contains everything in the [opentelemetry-collector release](https://github.com/open-telemetry/opentelemetry-collector/releases/tag/v0.165.0), be sure to check the release notes there as well.
>
> ## Unmaintained Components
>
> These components are marked as [Unmaintained](https://github.com/open-telemetry/opentelemetry-collector/blob/main/docs/component-stability.md#unmaintained) and will eventually be removed from our community distributions. If you depend on these components we need your help to support them.
>
> - exporter/logicmonitor
> - receiver/riak
>
> ## End User Changelog
>
> ### 🛑 Breaking changes 🛑
>
> - `all`: Remove the deprecated SignalFx receiver. Use the OTLP receiver instead. (#51934)
> - `connector/service_graph`: Remove deprecated feature gates connector.servicegraph.legacyLatencyMetricNames and connector.servicegraph.legacyLatencyUnitMs (#52246)
> - `exporter/signalfx`: Stop producing `disk_ops.total` and `disk_ops.pending` metrics with the default translation rules. (#52729)
>   Use `system.disk.operations` instead of `disk_ops.total`. It is sent by default as a cumulative counter, so the per-period
>   number of operations on a host can be charted with SignalFlow, for example:
>   ```
>   data('system.disk.operations', rollup='delta').sum(by=['host.name'])
>   ```
>   Use `system.disk.pending_operations` instead of `disk_ops.pending`. Both are excluded by default, so replace
>   `disk_ops.pending` with `system.disk.pending_operations` in `include_metrics`:
>   ```yaml
>   exporters:
>     signalfx:
>       include_metrics:
>         - metric_name: system.disk.pending_operations
>   ```
>   
> - `pkg/coreinternal`: Promote internal.coreinternal.goldendataset.EmitV1DatabaseConventions and internal.coreinternal.goldendataset.DontEmitV0DatabaseConventions feature gates from Alpha to Beta. (#52690)
>   The gates are now enabled by default, so goldendataset generates db.system.name (semconv v1.40.0)
>   instead of the deprecated db.system (semconv v1.28.0). The migration remains reversible by disabling
>   the gates.
>   
> - `pkg/coreinternal`: Promote internal.coreinternal.goldendataset.EmitV1NetworkConventions and internal.coreinternal.goldendataset.DontEmitV0NetworkConventions feature gates to Stable. (#52503)
>   The gates can no longer be disabled. goldendataset now always generates `network.local.address`,
>   `network.peer.address`, and `server.address`, and no longer generates the deprecated `net.host.ip`,
>   `net.peer.ip`, `http.host`, and `http.server_name` attributes.
>   
> - `pkg/coreinternal`: Promote internal.coreinternal.goldendataset.EmitV1RPCConventions and internal.coreinternal.goldendataset.DontEmitV0RPCConventions feature gates to Stable. (#52219)
>   The gates can no longer be disabled. goldendataset now always generates `rpc.method` and
>   `service.peer.name`, and no longer generates the deprecated `rpc.service` and `peer.service`
>   attributes.
>   
> - `pkg/jaeger`: Promote "pkg.translator.jaeger.EmitV1HttpConventions" and "pkg.translator.jaeger.DontEmitV0HttpConventions" feature gates to Beta. (#52146)
>   The Jaeger translator now emits `http.response.status_code` instead of the deprecated `http.status_code` by default.
>   
> - `pkg/zipkin`: Promote "pkg.translator.zipkin.EmitV1CloudResourceConventions" and "pkg.translator.zipkin.DontEmitV0CloudResourceConventions" feature gates to Beta. (#52148)
>   The Zipkin translator now emits `cloud.resource_id` instead of the deprecated `faas.id` by default.
>   
> - `pkg/zipkin`: Promote "pkg.translator.zipkin.EmitV1NetworkConventions" and "pkg.translator.zipkin.DontEmitV0NetworkConventions" feature gates to Stable. (#52250)
>   The gates can no longer be disabled. The Zipkin translator now always emits `network.local.address`,
>   `network.peer.address`, and `service.peer.name`, and no longer emits the deprecated `net.host.ip`,
>   `net.peer.ip`, and `peer.service` attributes.
>   
> - `processor/resource_detection`: The `system` and `docker` detectors now set `os.type` to `zos` instead of the deprecated `z_os` on z/OS. (#52804)
> - `processor/transform`: Remove the deprecated `flatten_data` config option. Use `flatten.log` instead. (#32080)
> - `receiver/file_log`: Remove stable gate filelog.protobufCheckpointEncoding (#52387)
> - `receiver/kafka_metrics`: Remove stable receiver.kafkametricsreceiver.UseFranzGo gate (#52241)
> - `receiver/prometheus`: `__scheme__` and `__metrics_path__` labels on scraped samples are no longer dropped from datapoint attributes. (#52736)
>
> ### 🚩 Deprecations 🚩
>
> - `connector/routing`: Stabilizing gate connector.routing.defaultErrorModeIgnore (#52352)
> - `processor/resource_detection`: The `system` detector adds the `os.build_id` resource attribute and deprecates `os.build.id`. (#52806)
> - `processor/resource_detection`: Deprecate the `azure.resourcegroup.name` resource attribute in favor of `azure.resource_group.name`, behind the `processor.azuredetector.RenameResourceGroupAttribute` feature gate (#49079)
>   The new `processor.azuredetector.RenameResourceGroupAttribute` feature gate is alpha
>   and disabled by default, so the azure detector continues to emit `azure.resourcegroup.name` and
>   there is no change in behavior. Enabling the gate makes the detector emit
>   `azure.resource_group.name` instead, matching the naming convention used by other semantic
>   convention attributes such as `cloud.availability_zone`. The gate is intended to be promoted to
>   beta, and enabled by default, in a future release, giving users time to migrate any
>   configuration that filters or routes on `azure.resourcegroup.name`.
>   
>
> ### 💡 Enhancements 💡
>
> - `connector/datadog`: Use `url.template` for HTTP client span resource names when it is present. (#52553)
>   From updated github.com/DataDog/datadog-agent modules: with the default resource name logic, HTTP client spans get resource names like `GET /users/{id}` from `url.template`, and otherwise just the method (DataDog/datadog-agent#54496).
>   
> - `connector/span_metrics`: Reduce consume-path allocations by reusing shared metric keys, avoiding per-event attribute map copies, and filtering resource key attributes without a full map copy. (#49860)
>   When `calls_dimensions` and `histogram.dimensions` are both empty, the duration
>   histogram reuses the calls metric key. Delta timestamp maps are allocated only
>   for delta temporality. With `events.enabled`, dimensions are resolved from span,
>   event, and resource attributes without building a merged map per event. When
>   `resource_metrics_key_attributes` is set, only the configured attributes are
>   copied into the resource key hash.
>   
> - `exporter/azuredataexplorer`: Restore the stability of the exporter from `unmaintained` to `beta` (#52282)
> - `exporter/clickhouse`: Size the ClickHouse client connection pool from `sending_queue.num_consumers` by default. (#52350)
>   The metrics exporter uses one connection per metric type per consumer.
>   `max_open_conns` and `max_idle_conns` set in `endpoint` or `connection_params` still take precedence.
>   
> - `exporter/clickhouse`: Change the default column codec in the base table schemas from `ZSTD(1)` to `ZSTD(3)`. (#52705)
>   Only applies to newly created tables, existing tables are not altered.
> - `exporter/datadog`: Use `url.template` for HTTP client span resource names when it is present. (#52553)
> …
>
> 1 older upstream releases omitted.

## 0.164.0

- Default pipeline: shared `otlp_endpoint` exports traces, metrics, and logs;
  Docker stats + Home Assistant Prometheus scrape on by default; optional
  per-signal overrides and Prometheus remote_write; `config_yaml` still
  replaces the generated config entirely.
- Best-effort `hostmetrics` / Docker `filelog` / `journald` when those host
  paths are mounted into the container.
- First Home Assistant app release wrapping OpenTelemetry Collector Contrib
  `0.164.0` (`otel/opentelemetry-collector-contrib`).
- Thin wrapper: COPY upstream binary onto HA base (official image is
  `FROM scratch`), generate config from options, `exec otelcol-contrib`.
- track-upstream via `upstream_repo` + Docker Hub image gate.

> Upstream v0.164.0: https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.164.0

