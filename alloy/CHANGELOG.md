# Changelog

## 1.23.0

- Upgrading from upstream version 1.22.1 -> 1.23.0

> Upstream v1.23.0: https://github.com/grafana/alloy/releases/tag/v1.23.0
>
> ## [1.23.0](https://github.com/grafana/alloy/compare/v1.22.0...v1.23.0) (2026-12-14)
>
>
> ### ⚠ BREAKING CHANGES
>
> * **otelcol:** This update has the following breaking changes:
>     - HTTP server components (`otelcol.receiver.otlp`, `otelcol.receiver.zipkin`, `otelcol.receiver.jaeger`, `otelcol.receiver.splunkhec`, `otelcol.receiver.faro`, `otelcol.receiver.influxdb`, `otelcol.receiver.datadog`, and `otelcol.extension.jaeger_remote_sampling`): `keep_alives_enabled = false` is now a configuration error. The OpenTelemetry Collector no longer supports disabling HTTP server keep-alives. Remove the argument.
>     - `otelcol.receiver.fluentforward`: the new `max_connections` argument defaults to `100`. Earlier versions had no connection limit. Set `max_connections = 0` for no limit.
>     - Collector configuration conversion (`alloy convert`): the flat HTTP client keep-alive keys, such as `max_idle_conns` at the top level of an `otlphttp` exporter, are rejected. Upstream moved them into the `keepalive` section. Update the source configuration before you convert it.
>     - `prometheus.remote_write`: the `prometheus_remote_storage_metadata_bytes_total`, `prometheus_remote_storage_metadata_total`, `prometheus_remote_storage_metadata_failed_total`, and `prometheus_remote_storage_metadata_retried_total` metrics are only reported for Remote Write 1.0 queues. Remote Write 2.0 queues no longer report them. Update alerts and dashboards that use these metrics for Remote Write 2.0.
>     - Upstream default changes that Alloy inherits: the `otelcol.exporter.kafka` `max_inflight_requests_per_broker` default is `1`, and `otelcol.processor.memory_limiter` has a new `garbage_collector` section that is enabled by default.
> * **pyroscope.enrich:** Use shared matcher and target_to_profile_match argument ([#7884](https://github.com/grafana/alloy/issues/7884))
> * **clustering:** `--cluster.wait-for-size` now only applies at startup. After an instance sees the cluster reach the minimum size, it continues to process traffic in cluster-enabled components, even if the cluster shrinks below the minimum size later. Before, the instance stopped processing traffic until the cluster grew back to the minimum size or `--cluster.wait-timeout` passed. You don't need to change your configuration. ([#7690](https://github.com/grafana/alloy/issues/7690))
>
> ### Features 🌟
>
> * Add Azure Blob exporter ([#4447](https://github.com/grafana/alloy/issues/4447)) ([f5a2956](https://github.com/grafana/alloy/commit/f5a29561d0bc81b75bf7e490306d6e46ee22344d)) (@nicholasgibson2)
> * Add goroutine stack traces to support bundles ([#7629](https://github.com/grafana/alloy/issues/7629)) ([ba34f77](https://github.com/grafana/alloy/commit/ba34f77a38acf34dbc449ba7abe8feecf29e5568)) (@adityareddy-dev)
> * Attach Socket SBOM to GitHub releases ([#7743](https://github.com/grafana/alloy/issues/7743)) ([18f98f3](https://github.com/grafana/alloy/commit/18f98f3d5f4a5e2a14dc59b5568ed0e2d30cdfd5)) (@ezebunandu, @jharvey10)
> * **beyla.ebpf:** Bump Beyla to v3.43.0 ([#7738](https://github.com/grafana/alloy/issues/7738)) ([89e4b66](https://github.com/grafana/alloy/commit/89e4b66b8acbbe2ee7e5ce60508394152394aabc)) (@marctc)
> * **beyla.ebpf:** Bump Beyla to v3.44.0 ([#7819](https://github.com/grafana/alloy/issues/7819)) ([2564e4b](https://github.com/grafana/alloy/commit/2564e4bedbb945f4c5df32a5d9a3c196c0bb738e)) (@skl)
> * **beyla.ebpf:** Compress the Beyla executable ([#7802](https://github.com/grafana/alloy/issues/7802)) ([14af3c5](https://github.com/grafana/alloy/commit/14af3c55fe0a2a8f1978c8711b8f4d21fa6fbaf6)) (@ptodev)
> * **beyla:** Update beyla to 3.46.0 ([#7867](https://github.com/grafana/alloy/issues/7867)) ([360b3c2](https://github.com/grafana/alloy/commit/360b3c2f4062069481b6c6ed6e758f932713e538)) (@grcevski)
> * **ci:** Use Zig instead of Viceroy in Alloy build image ([#7900](https://github.com/grafana/alloy/issues/7900)) ([cad6d72](https://github.com/grafana/alloy/commit/cad6d7239e61eb5efb2318ef10edbe1f2b0b9e59)) (@x1unix)
> * **cli:** Add --config.base64.from-env flag to run command ([#7789](https://github.com/grafana/alloy/issues/7789)) ([2104bf2](https://github.com/grafana/alloy/commit/2104bf20def0979d66c0fbc82e0245fb60ccc2c0)) (@thampiotr)
> * **database_observability.mysql:** Log the warnings of the explain plan at debug level ([#7753](https://github.com/grafana/alloy/issues/7753)) ([094faa0](https://github.com/grafana/alloy/commit/094faa09c0514d103815576feaa44889b8125c46)) (@gaantunes)
> * **database_observability.postgres:** Apply top-level filters to embedded exporter collectors ([#7865](https://github.com/grafana/alloy/issues/7865)) ([cc9493f](https://github.com/grafana/alloy/commit/cc9493fa9c1a477b99051a908d30caa787c2ca06)) (@cristiangreco, @cursoragent)
> * **database_observability.postgres:** Enable default instance and database metrics collectors ([#7682](https://github.com/grafana/alloy/issues/7682)) ([d61cd8c](https://github.com/grafana/alloy/commit/d61cd8ccce07d1528dd5525d33dea72820bffcf2)) (@cristiangreco, @cursoragent)
> * **database_observability.postgres:** Log a verbose, unpruned plan at debug level ([#7752](https://github.com/grafana/alloy/issues/7752)) ([450872d](https://github.com/grafana/alloy/commit/450872de8c7193e8b3f39bcc01d5dc04506223b9)) (@gaantunes, @clayton-cornell)
> * **database_observability.sql_server:** Collect query metrics from the plan cache on read-only replicas ([#7843](https://github.com/grafana/alloy/issues/7843)) ([1f98754](https://github.com/grafana/alloy/commit/1f987546410ad6135d2b8c847420ec8a4070235b)) (@cristiangreco, @cursoragent)
> * **database_observability.sql_server:** Collect query metrics on Query Store-enabled secondary replicas ([#7806](https://github.com/grafana/alloy/issues/7806)) ([34196c1](https://github.com/grafana/alloy/commit/34196c190ff4dfeaa47ffd6e205a6d292fcdd7c2)) (@cristiangreco, @cursoragent)
> * **database_observability:** Add query_details collector throttling to Postgres ([#7799](https://github.com/grafana/alloy/issues/7799)) ([7cee771](https://github.com/grafana/alloy/commit/7cee771cc6fac22651e20d1936711f661481b22c)) (@fridgepoet)
> * **database_observability:** Throttle MySQL query_details collector ([#7773](https://github.com/grafana/alloy/issues/7773)) ([3095f56](https://github.com/grafana/alloy/commit/3095f56706d492400ea53593cbd9e6081958e987)) (@fridgepoet)
> * **faro.receiver:** Allow extra CORS request headers ([#7618](https://github.com/grafana/alloy/issues/7618)) ([9311646](https://github.com/grafana/alloy/commit/9311646cbc9aa417424a28894100bee37894021f)) (@adityareddy-dev)
> * **http:** Support X25519MLKEM768 in TLS curve_preferences ([#7866](https://github.com/grafana/alloy/issues/7866)) ([687aa13](https://github.com/grafana/alloy/commit/687aa13d3c15d1ae07b8e7e40384dd1ad972f72a)) (@dehaansa)
> * Implement Beyla config refresh without reload ([#7660](https://github.com/grafana/alloy/issues/7660)) ([eea86d4](https://github.com/grafana/alloy/commit/eea86d4ae695a342de33d5915ea846a1266c4c7d)) (@grcevski)
> * **loki.source.kafka:** Add rack_id to fetch from the closest replica ([#7072](https://github.com/grafana/alloy/issues/7072)) ([dbea090](https://github.com/grafana/alloy/commit/dbea090ebc37e127d63e896aee3628c022086a71)) (@nanwp)
> * **loki.write:** Add self-monitoring for log entries dropped without a counter ([#7235](https://github.com/grafana/alloy/issues/7235)) ([5415815](https://github.com/grafana/alloy/commit/54158153113c54dfd3bfda21802c00ee9404bfd8)) (@dehaansa)
> * **otelcol.receiver.awsecscontainermetrics:** Promote to public preview ([#7766](https://github.com/grafana/alloy/issues/7766)) ([3d10771](https://github.com/grafana/alloy/commit/3d10771df7aedcf1bcb6133caa26b7235e87e3b4)) (@dehaansa)
> * **otelcol.receiver.loki:** Add labels_as_resource_attributes argument ([#7685](https://github.com/grafana/alloy/issues/7685)) ([ebbd0e3](https://github.com/grafana/alloy/commit/ebbd0e3ae55764e6a2fb11ee66074690c7410bb6)) (@kgeckhart)
> * **otelcol:** Update OTel Collector to v0.166.0 ([#7791](https://github.com/grafana/alloy/issues/7791)) ([332325e](https://github.com/grafana/alloy/commit/332325e0363b808ce09337bf3f63f53ab6374eba)) (@dehaansa)
> * **prometheus.operator.probes:** Support Probe query parameters ([#7651](https://github.com/grafana/alloy/issues/7651)) ([3a253b5](https://github.com/grafana/alloy/commit/3a253b50fbbe7bd17eba1a444a499159636e3fb7)) (@mvanhorn)
> * **pyroscope.enrich:** Use shared matcher and target_to_profile_match argument ([#7884](https://github.com/grafana/alloy/issues/7884)) ([ab04796](https://github.com/grafana/alloy/commit/ab04796b172820526916b0acd72e9eccd5c6afd3)) (@dehaansa)
>
>
> ### Bug Fixes 🐛
>
> * Bump go version to v1.27.5 ([#7929](https://github.com/grafana/alloy/issues/7929)) ([6f4efb5](https://github.com/grafana/alloy/commit/6f4efb5032f33bd70a25f83d713fecf02a6dd627)) (@kalleep)
> * **ci:** Use the Docker daemon's API version in the Linux packages test ([#7937](https://github.com/grafana/alloy/issues/7937)) ([a4e4767](https://github.com/grafana/alloy/commit/a4e4767ae1c29a7efc9a98a06600b3f7053fd8a3)) (@x1unix)
> * **clustering:** Keep admitting traffic when the cluster shrinks below the minimum size ([#7690](https://github.com/grafana/alloy/issues/7690)) ([1cf3b1f](https://github.com/grafana/alloy/commit/1cf3b1f78afe1770b81c90294689c0426073707a)) (@thampiotr)
> * **clustering:** Update ckit to add cluster_name to cluster_node_info ([#7786](https://github.com/grafana/alloy/issues/7786)) ([c275c5d](https://github.com/grafana/alloy/commit/c275c5dfc8fad38f7d12ce630cb82aeba1136548)) (@thampiotr)
> * **converter:** Emit static integrations in a stable order ([#7872](https://github.com/grafana/alloy/issues/7872)) ([82eca31](https://github.com/grafana/alloy/commit/82eca315d3dc28d14759e5d6a4cb06a58f5b95ca)) (@korniltsev-grafanista)
> * **converter:** Use Promtail defaults for unset multiline, metrics and pack stage fields ([#7649](https://github.com/grafana/alloy/issues/7649)) ([ead11a5](https://github.com/grafana/alloy/commit/ead11a58526daefe89f4f6408c68561c2bcf0ccd)) (@jaeminbird)
> * **database_observability.mysql:** Always emit `query_association` regardless of table extraction ([#7763](https://github.com/grafana/alloy/issues/7763)) ([8f4b222](https://github.com/grafana/alloy/commit/8f4b222679f445ce0810e99ba6e8f19f174d1765)) (@cristiangreco, @cursoragent)
> * **database_observability.mysql:** Parse MySQL INSERT row alias upserts with updated TiDB parser ([#7829](https://github.com/grafana/alloy/issues/7829)) ([c6141ea](https://github.com/grafana/alloy/commit/c6141ea729fd661dd4153d894e10ea396eadf042)) (@cristiangreco, @cursoragent)
> * **database_observability.mysql:** Stop query_samples from missing statements around each poll ([#7751](https://github.com/grafana/alloy/issues/7751)) ([64f2c2e](https://github.com/grafana/alloy/commit/64f2c2e324cc86b485f40136cac41d4670f55c46)) (@gaantunes)
> * **database_observability.postgres:** Do not include the DSN in Postgres DSN parse errors ([#7875](https://github.com/grafana/alloy/issues/7875)) ([92bd4fb](https://github.com/grafana/alloy/commit/92bd4fbff2145035b9c7fcbf0c38e56d304b3450)) (@cristiangreco, @cursoragent)
> * **database_observability.postgres:** Redact only SQL expressions in debug plans ([#7742](https://github.com/grafana/alloy/issues/7742)) ([038d56c](https://github.com/grafana/alloy/commit/038d56c449a6ad6f06267c9e94ac5ae267cf605a)) (@rgeyer)
> * **database_observability.postgres:** Update postgres_exporter fork ([#7774](https://github.com/grafana/alloy/issues/7774)) ([1f2a41f](https://github.com/grafana/alloy/commit/1f2a41fc56429a9e65a5b051e52e0922e7520a53)) (@matthewnolf)
> * **database_observability.sql_server:** Connect cursor populate and fetch explain plans ([#7925](https://github.com/grafana/alloy/issues/7925)) ([25e0baf](https://github.com/grafana/alloy/commit/25e0baf973323ff177f6cc945904cac125e4536b)) (@cristiangreco, @cursoragent)
> * **database_observability.sql_server:** Exclude Azure SQL internal queries from query metrics ([#7823](https://github.com/grafana/alloy/issues/7823)) ([22e509d](https://github.com/grafana/alloy/commit/22e509d3b607c094c5b812a16f5e78aff1e65e14)) (@cristiangreco, @cursoragent)
> * **database_observability.sql_server:** Exclude secondary replica executions from primary query metrics ([#7797](https://github.com/grafana/alloy/issues/7797)) ([0e92359](https://github.com/grafana/alloy/commit/0e923591ee0e31e93262aa5dd6176a567c4aadcd)) (@cristiangreco, @cursoragent)
> * **database_observability.sql_server:** Identify Azure SQL Database replica roles by service tier ([#7841](https://github.com/grafana/alloy/issues/7841)) ([44edc1c](https://github.com/grafana/alloy/commit/44edc1c51718cfc44adf54b60d7655b003df5123)) (@cristiangreco, @cursoragent)
> * **database_observability.sql_server:** Increase default `query_timeout` to 30s ([#7895](https://github.com/grafana/alloy/issues/7895)) ([9c91fac](https://github.com/grafana/alloy/commit/9c91facf0123b1bf5d2fd658196dc36aedfb8707)) (@cristiangreco, @cursoragent)
> * **database_observability.sql_server:** Keep collecting schema details after a connection loss ([#7897](https://github.com/grafana/alloy/issues/7897)) ([7aa92a0](https://github.com/grafana/alloy/commit/7aa92a06a13ae63d8f54a98da301c7618902c031)) (@cristiangreco, @cursoragent)
> * **database_observability.sql_server:** Parse cursor explain plans ([#7889](https://github.com/grafana/alloy/issues/7889)) ([a037b02](https://github.com/grafana/alloy/commit/a037b02bd9f210809f089df619ebcf8f073fb8b5)) (@sansynx)
> * **database_observability.sql_server:** Stop schema collection after connection loss ([#7877](https://github.com/grafana/alloy/issues/7877)) ([33a34ff](https://github.com/grafana/alloy/commit/33a34ffba142e91c55fe24f19011e767b194a2b6)) (@loglapa)
> * **database_observability.sql_server:** Track queries that run only on a secondary replica ([#7817](https://github.com/grafana/alloy/issues/7817)) ([353289c](https://github.com/grafana/alloy/commit/353289c7e1d4b44b09a9c87887714051f8a76975)) (@cristiangreco, @cursoragent)
> * **database_observability.sql_server:** Use exact `INFORMATION_SCHEMA` casing in `schema_details` ([#7919](https://github.com/grafana/alloy/issues/7919)) ([e91809f](https://github.com/grafana/alloy/commit/e91809f9ee47f70b69e9354cdbd2074a1c060eab)) (@cristiangreco, @cursoragent)
> * **database_observability:** Avoid duplicate collection while a new cluster is forming ([#7722](https://github.com/grafana/alloy/issues/7722)) ([2ef3de2](https://github.com/grafana/alloy/commit/2ef3de2c40545763e7006d905a3b2c887b77d9e2)) (@matthewnolf)
> * **loki.process:** Move drop to syntax.Validator ([#7671](https://github.com/grafana/alloy/issues/7671)) ([b25ac96](https://github.com/grafana/alloy/commit/b25ac9688b7c3e78e0d13f6279d89f43208912ae)) (@michael-duren)
> * **loki.process:** Move structured_metadata to syntax.Validator ([#7517](https://github.com/grafana/alloy/issues/7517)) ([28530d4](https://github.com/grafana/alloy/commit/28530d4056295531fd8c3b4b98ef0a6cbd1fee38)) (@michael-duren, @kalleep)
> * **loki.process:** Mv stage.pattern to Valdiator ([#7692](https://github.com/grafana/alloy/issues/7692)) ([23f83f9](https://github.com/grafana/alloy/commit/23f83f93c0aad1cc03dfdaec02794f48c3a8a480)) (@michael-duren)
> * **loki.process:** Stage.timestamp mv to validator ([#7691](https://github.com/grafana/alloy/issues/7691)) ([67726f2](https://github.com/grafana/alloy/commit/67726f2d90b1e41e803811690a77309bf955d735)) (@michael-duren)
> * **loki.process:** Use upstream logql package for selector ([#7676](https://github.com/grafana/alloy/issues/7676)) ([dd17a5e](https://github.com/grafana/alloy/commit/dd17a5e811a6385711db9580501eacc707033adc)) (@kalleep)
> * **loki.source.docker:** Keep positions on config reload and don't block reload or shutdown ([#7796](https://github.com/grafana/alloy/issues/7796)) ([35ee3a4](https://github.com/grafana/alloy/commit/35ee3a4d6993b600b9bda844fea8fb450a423b4b)) (@kalleep)
> * **loki.source.file:** Do not lose lines when a file is temporarily unreadable during rotation ([#7902](https://github.com/grafana/alloy/issues/7902)) ([b74bab3](https://github.com/grafana/alloy/commit/b74bab3206630d90bd8f5c658764cd764b433602)) (@kalleep)
> * **loki.source.file:** Drain deleted file on removal ([#7661](https://github.com/grafana/alloy/issues/7661)) ([9595eec](https://github.com/grafana/alloy/commit/9595eec39eda9b6e0aea899a9f35dc2429f14003)) (@kalleep)
> * **loki.source.file:** Release pending buffer after long lines ([#7693](https://github.com/grafana/alloy/issues/7693)) ([c3e1ae8](https://github.com/grafana/alloy/commit/c3e1ae85298ba073c112115a692f8f458a5bcb56)) (@yinchengjian)
> * **loki.source.file:** Stop tailing files that exceed ignore_older_than ([#7721](https://github.com/grafana/alloy/issues/7721)) ([12f899e](https://github.com/grafana/alloy/commit/12f899ee4ba2075e8e5ca623611e9ab6d2bf1bc3)) (@yinchengjian)
> * **otelcol:** Prevent config reloads from hanging when they add a component downstream of an updated component ([#7787](https://github.com/grafana/alloy/issues/7787)) ([2438294](https://github.com/grafana/alloy/commit/2438294098a4d2580f9c929397b0bfa581db03a2)) (@thampiotr)
> * **prometheus.exporter.windows:** Apply the update block settings ([#7750](https://github.com/grafana/alloy/issues/7750)) ([b1c0264](https://github.com/grafana/alloy/commit/b1c0264ac16915013aa6b0f031e503d2a3333817)) (@dehaansa)
> * **prometheus.operator:** Handle tombstones in CRD delete handlers ([#7714](https://github.com/grafana/alloy/issues/7714)) ([c68ceab](https://github.com/grafana/alloy/commit/c68ceab34638e8d435475c7cee3ffc0a73b2d299)) (@vishalhabib99)
> * **pyroscope.ebpf:** Keep probes referenced while Run executes ([#7688](https://github.com/grafana/alloy/issues/7688)) ([6d7f1c5](https://github.com/grafana/alloy/commit/6d7f1c536e4abddfd9be88d202c332685bc2b2f3)) (@ethervoid)
> * **remote.vault:** Keep retrying when a token or secret can't be retrieved after its lease ends ([#7835](https://github.com/grafana/alloy/issues/7835)) ([54060a8](https://github.com/grafana/alloy/commit/54060a861cbc0169931dfcbc3dc43663fbe9efc5)) (@abhi-kapoor, @cursoragent)
> * **remotecfg:** Start from the cached configuration when the server is unreachable ([#7808](https://github.com/grafana/alloy/issues/7808)) ([4db68cc](https://github.com/grafana/alloy/commit/4db68cc4c81f4f711f00de3e8f93723494de3f0d)) (@somaz94)
> * **runtime:** Allow empty declare body ([#7830](https://github.com/grafana/alloy/issues/7830)) ([cb11476](https://github.com/grafana/alloy/commit/cb11476231be11dadb2dffe1daa12c69b3f5cc2b)) (@chaii3)
> * **security:** Update x/crypto to v0.59.0 and otel/sdk/log to v1.47.0 ([#7776](https://github.com/grafana/alloy/issues/7776)) ([94b0cb8](https://github.com/grafana/alloy/commit/94b0cb8bcc54227e7e3b66e9b73e3c70b7e5ee2f)) (@dehaansa)
> * **support bundle:** Return error on non-2xx responses when collecting endpoints ([#7758](https://github.com/grafana/alloy/issues/7758)) ([7ef2ccf](https://github.com/grafana/alloy/commit/7ef2ccf2adbf6b7f383d8c660ed313091f8b1f44)) (@Vanshul97)
>
> ## Upgrading
>
> Read the [release notes] for specific instructions on upgrading from older versions:
>
> [release notes]: https://grafana.com/docs/alloy/v1.23/release-notes/
>
> ## Installation
> …

## 1.22.1

- Upgrading from upstream version 1.22.0 -> 1.22.1

## 1.22.0

- Upgrading from upstream version 1.21.3-6 -> 1.22.0

## 1.21.3-6

- Slim image: install `unzip` only as a build dep and remove it after Alloy is
  unpacked (same layer), so it is not left in the runtime image.

## 1.21.3-5

- Skip legacy migration when `/addon_configs/<slug>` is the same inode as `/config`.

## 1.21.3-4

- Refresh idempotent legacy migration helpers (comment trim).

## 1.21.3-3

- Fix start failure when `/config` already has files: make legacy
  `addon_configs` migration idempotent (no failing copy/rm under `set -e`).

## 1.21.3-2

- One-shot migrate: copy legacy `addon_configs/…_alloy` into `/config`, then remove that host directory.

## 1.21.3-1

- Prefer Supervisor `app_config` map (replaces deprecated `addon_config`).

## 1.21.3

- Upgrading from upstream version 1.21.2 -> 1.21.3

> Upstream v1.21.3: https://github.com/grafana/alloy/releases/tag/v1.21.3
>
> ## [1.21.3](https://github.com/grafana/alloy/compare/v1.21.2...v1.21.3) (2026-10-28)
>
>
> ### Bug Fixes 🐛
>
> * **beyla.ebpf:** Update Beyla to v3.38.1 ([#7570](https://github.com/grafana/alloy/issues/7570))
> * **database_observability.postgres:** Improve table registry lifecycle and unqualified lookup ([#7551](https://github.com/grafana/alloy/issues/7551)) ([895aa64](https://github.com/grafana/alloy/commit/895aa64b7e43dc1f99ddfb9537fd61a275366ce5)) (@cristiangreco)
> * **deps:** Update github.com/andybalholm/brotli to v1.2.7 ([#7546](https://github.com/grafana/alloy/issues/7546)) ([c913882](https://github.com/grafana/alloy/commit/c913882cc7049ce4af21851f1745b4605ce07e75)) (@thampiotr)
> * Hide HTTP proxy env vars in support bundles ([#7560](https://github.com/grafana/alloy/issues/7560)) ([014cd6a](https://github.com/grafana/alloy/commit/014cd6a7f6b2f7ba3eeaf55737ff460988ccc6f0)) (@ptodev)
> * **loki.source.cloudflare:** Stop additional_fields from corrupting the extended and all field presets ([#7557](https://github.com/grafana/alloy/issues/7557)) ([3091601](https://github.com/grafana/alloy/commit/3091601f73cfe0d25d41838dd9eb3f9303a22a94)) (@vjsairam)
> * **loki.source.kubernetes,loki.source.podlogs:** Prevent re-ingesting logs on re-tails ([#7512](https://github.com/grafana/alloy/issues/7512)) ([8cda438](https://github.com/grafana/alloy/commit/8cda438c07c8af02dcd1e02577c421d807d1a724)) (@kalleep)
> * **mimir.alerts.kubernetes:** Pick up Secret changes without a restart ([#7555](https://github.com/grafana/alloy/issues/7555)) ([031f4eb](https://github.com/grafana/alloy/commit/031f4ebf45fde64af926535079eb4ee90e3cf6db)) (@Churi12)
> * **mimir.rules.kubernetes:** Fix non-recovering unhealthy state after a failed restart when Mimir is unreachable ([#7554](https://github.com/grafana/alloy/issues/7554)) ([a60d95c](https://github.com/grafana/alloy/commit/a60d95cb1a7daaad15e0f675960a58152a21c49c)) (@TheoBrigitte)
> * **otelcol.exporter.otlphttp:** Deprecate enabled in the cookies block ([#7552](https://github.com/grafana/alloy/issues/7552)) ([0e8389a](https://github.com/grafana/alloy/commit/0e8389acacb86d1507ae251445dd93535377e5cb)) (@kgeckhart)
> * **otelcol.exporter.prometheus:** Pass missing `include_scope_labels` to converter ([#7558](https://github.com/grafana/alloy/issues/7558)) ([52e7e14](https://github.com/grafana/alloy/commit/52e7e1421face3116eae642d693203d867db0bbb)) (@mizuochik)
> * **otelcol.processor.tail_sampling:** Pass invert_match through for boolean_attribute policies ([#7547](https://github.com/grafana/alloy/issues/7547)) ([5d7b5ea](https://github.com/grafana/alloy/commit/5d7b5ea3518866718876c1a425288fe066fa15a0)) (@kgeckhart)
> * **otelcol:** Report full build version including pre-release suffix in service.version ([#7548](https://github.com/grafana/alloy/issues/7548)) ([401bf58](https://github.com/grafana/alloy/commit/401bf581ff0881712c44f9d43cf3dea592e94cde)) (@thampiotr)
> * **prometheus.operator:** Initialize controller-runtime logging ([#7556](https://github.com/grafana/alloy/issues/7556)) ([ff0f144](https://github.com/grafana/alloy/commit/ff0f144a52bba829344afb5b83eddf86de0ce17b)) (@mvanhorn)
> * **remotecfg:** Restore last success metric in notModified response ([#7549](https://github.com/grafana/alloy/issues/7549)) ([df3d2fd](https://github.com/grafana/alloy/commit/df3d2fd14dc28a0ff7cd089aaa599c05dbe9a59e)) (@tpaschalis)
>
> ## Upgrading
>
> Read the [release notes] for specific instructions on upgrading from older versions:
>
> [release notes]: https://grafana.com/docs/alloy/v1.21/release-notes/
>
> ## Installation
>
> Refer to our [installation guide] for how to install Grafana Alloy.
>
> [installation guide]: https://grafana.com/docs/alloy/v1.21/get-started/install/

## 1.21.2

- Upgrading from upstream version 1.21.1 -> 1.21.2

> Upstream v1.21.2: https://github.com/grafana/alloy/releases/tag/v1.21.2
>
> ## [1.21.2](https://github.com/grafana/alloy/compare/v1.21.1...v1.21.2) (2026-10-22)
>
>
> ### Bug Fixes 🐛
>
> * Migrate config from type string to type secret [backport] ([#7499](https://github.com/grafana/alloy/issues/7499)) ([6848963](https://github.com/grafana/alloy/commit/684896311bde2d3cbcb464c8df8990cddc772f72)) (@blewis12)
>
> ## Upgrading
>
> Read the [release notes] for specific instructions on upgrading from older versions:
>
> [release notes]: https://grafana.com/docs/alloy/v1.21/release-notes/
>
> ## Installation
>
> Refer to our [installation guide] for how to install Grafana Alloy.
>
> [installation guide]: https://grafana.com/docs/alloy/v1.21/get-started/install/

## 1.21.1

- Upgrading from upstream version 1.21.0 -> 1.21.1

> Upstream v1.21.1: https://github.com/grafana/alloy/releases/tag/v1.21.1
>
> ## [1.21.1](https://github.com/grafana/alloy/compare/v1.21.0...v1.21.1) (2026-10-21)
>
>
> ### Bug Fixes 🐛
>
> * **faro.receiver:** Enforce download_from_origins on redirects and sourcemap URLs [backport] ([#7481](https://github.com/grafana/alloy/issues/7481)) ([530886e](https://github.com/grafana/alloy/commit/530886e87c22dd5bbf9783fbcc7fd4ccf1d3b824)) (@kgeckhart)
> * **prometheus.exporter.kafka:** Avoid panic on empty consumer group member assignment [backport] ([#7441](https://github.com/grafana/alloy/issues/7441)) ([9b6b80a](https://github.com/grafana/alloy/commit/9b6b80a0437a293069ce4d6a06e692c3d1fd0fba)) (@ptodev)
> * Update go version to 1.27.3 [backport] ([#7472](https://github.com/grafana/alloy/issues/7472)) ([88cfe69](https://github.com/grafana/alloy/commit/88cfe693521b490ef73ff953a907ff6b9ab50a10)) (@kalleep)
>
> ## Upgrading
>
> Read the [release notes] for specific instructions on upgrading from older versions:
>
> [release notes]: https://grafana.com/docs/alloy/v1.21/release-notes/
>
> ## Installation
>
> Refer to our [installation guide] for how to install Grafana Alloy.
>
> [installation guide]: https://grafana.com/docs/alloy/v1.21/get-started/install/

## 1.21.0

- Upgrading from upstream version 1.20.1 -> 1.21.0

> Upstream v1.21.0: https://github.com/grafana/alloy/releases/tag/v1.21.0
>
> ## [1.21.0](https://github.com/grafana/alloy/compare/v1.20.0...v1.21.0) (2026-10-16)
>
>
> ### ⚠ BREAKING CHANGES
>
> * **otelcol.receiver.kafka:** `otelcol.receiver.kafka` and `otelcol.exporter.kafka` `metadata > retry > max_retries` now defaults to `20` (was `3`) and is now actually applied. Upstream's Kafka client silently ignored it since the franz-go migration. `otelcol.exporter.kafka` now also applies `backoff`. ([#7366](https://github.com/grafana/alloy/issues/7366))
> * **otelcol.connector.signaltometrics:** `otelcol.connector.signaltometrics` `error_mode` now defaults to `ignore` (was `propagate`). A failing OTTL expression now skips the record and logs the error instead of dropping the whole payload. Set `error_mode = "propagate"` to restore the previous behavior. ([#7366](https://github.com/grafana/alloy/issues/7366))
> * **loki.write:** `loki.write` configurations that set `wal { enabled = true }` now fail to load unless Alloy runs with `--stability.level=experimental`. To keep using the WAL, add `--stability.level=experimental` to the `alloy run` command. To keep the default stability level, remove the `wal` block or set `enabled = false`. ([#7257](https://github.com/grafana/alloy/issues/7257))
> * **loki.write:** Remove tenant label from metrics ([#7232](https://github.com/grafana/alloy/issues/7232))
>
> ### Features 🌟
>
> * Add CAP_DAC_OVERRIDE in the allowed Linux capabilities list ([#7303](https://github.com/grafana/alloy/issues/7303)) ([dddc5d8](https://github.com/grafana/alloy/commit/dddc5d895ec62e7a2b24517ad2a515860e0527f6)) (@grcevski)
> * **database_observability.postgres:** Enable stat_statements by default ([#7224](https://github.com/grafana/alloy/issues/7224)) ([044d3a4](https://github.com/grafana/alloy/commit/044d3a48a50c7ec8b806f346d52169fdddd594f2)) (@matthewnolf)
> * **database_observability.sql_server:** Add `health_check` collector ([#7205](https://github.com/grafana/alloy/issues/7205)) ([c1d90e0](https://github.com/grafana/alloy/commit/c1d90e0048454580486d7f0697a54e2ce6437175)) (@rgeyer)
> * **database_observability.sql_server:** Add support for clustering mode ([#7208](https://github.com/grafana/alloy/issues/7208)) ([90100b3](https://github.com/grafana/alloy/commit/90100b3f9cbcb5f65655b94e0efa4758a02041e6)) (@matthewnolf)
> * **database_observability.sql_server:** Support monitoring multiple database blocks ([#7207](https://github.com/grafana/alloy/issues/7207)) ([bbf24e2](https://github.com/grafana/alloy/commit/bbf24e241b9534ee9b50804a5b8003cd6e033418)) (@matthewnolf)
> * **database_observability:** Add engine label for explain_plan log digests (mysql/postgres) ([#6944](https://github.com/grafana/alloy/issues/6944)) ([551c3ad](https://github.com/grafana/alloy/commit/551c3adfbe6bb3c14377e6a0087fb8704aa57a11)) (@rgeyer)
> * **database_observability:** Add relabel blocks to database_instance ([#7369](https://github.com/grafana/alloy/issues/7369)) ([320c17e](https://github.com/grafana/alloy/commit/320c17e2c17faf91bd71df10149f59d15c09f1d1)) (@matthewnolf)
> * **helm:** Add resizePolicy to alloy and config-reloader containers ([#7274](https://github.com/grafana/alloy/issues/7274)) ([9983d74](https://github.com/grafana/alloy/commit/9983d744ec1bbb6f1557662a233b4608418f9e0f)) (@younsl)
> * **loki.source.cloudflare:** Add api_url argument ([#7353](https://github.com/grafana/alloy/issues/7353)) ([befe940](https://github.com/grafana/alloy/commit/befe94025136d572a10ffa26f7114808450589c4)) (@thampiotr)
> * **otelcol.connector.signaltometrics:** `error_mode` now defaults to `ignore` (was `propagate`) ([#7366](https://github.com/grafana/alloy/issues/7366)) ([1e353a6](https://github.com/grafana/alloy/commit/1e353a6bbc44dbadb507d7c626f0d026fb93a84f)) (@ptodev)
> * **otelcol.encoding.jsonlog:** Add the `parse_ints` argument ([#7377](https://github.com/grafana/alloy/issues/7377)) ([42fe191](https://github.com/grafana/alloy/commit/42fe1910d56b9f5b1068c8df2e338128c403d4e0)) (@ptodev)
> * **otelcol.exporter.loadbalancing:** Add the `randomness` and `attributes` routing keys, and the `routing_attributes` argument ([#7377](https://github.com/grafana/alloy/issues/7377)) ([42fe191](https://github.com/grafana/alloy/commit/42fe1910d56b9f5b1068c8df2e338128c403d4e0)) (@ptodev)
> * **otelcol.receiver.kafka:** `metadata > retry > max_retries` now defaults to `20` (was `3`) ([#7366](https://github.com/grafana/alloy/issues/7366)) ([1e353a6](https://github.com/grafana/alloy/commit/1e353a6bbc44dbadb507d7c626f0d026fb93a84f)) (@ptodev)
> * **otelcol.receiver.kafka:** Deprecate `metadata > full`, which has no effect upstream. This also applies to `otelcol.exporter.kafka` ([#7366](https://github.com/grafana/alloy/issues/7366)) ([1e353a6](https://github.com/grafana/alloy/commit/1e353a6bbc44dbadb507d7c626f0d026fb93a84f)) (@ptodev)
> * **otelcol.receiver.vcenter:** Add the `proxy_url` argument ([#7377](https://github.com/grafana/alloy/issues/7377)) ([42fe191](https://github.com/grafana/alloy/commit/42fe1910d56b9f5b1068c8df2e338128c403d4e0)) (@ptodev)
> * **otelcol:** Add a `partition` block (`metadata_keys`, `cache_size`, `idle_timeout`) to the `sending_queue > batch` block of exporters ([#7377](https://github.com/grafana/alloy/issues/7377)) ([42fe191](https://github.com/grafana/alloy/commit/42fe1910d56b9f5b1068c8df2e338128c403d4e0)) (@ptodev)
> * **otelcol:** Upgrade to OTel Collector v0.162.0 ([#7366](https://github.com/grafana/alloy/issues/7366)) ([1e353a6](https://github.com/grafana/alloy/commit/1e353a6bbc44dbadb507d7c626f0d026fb93a84f)) (@ptodev)
> * Remove the experimental prometheus.exporter.catchpoint component ([#7309](https://github.com/grafana/alloy/issues/7309)) ([7b24cb1](https://github.com/grafana/alloy/commit/7b24cb15c12199f60449ea29539e1711bf4c5f2f)) (@dehaansa)
> * Update Beyla to version 3.38.0 ([#7322](https://github.com/grafana/alloy/issues/7322)) ([bd8d703](https://github.com/grafana/alloy/commit/bd8d70381d0c49b318ea759bfcbfc2f68c025de1)) (@grcevski)
>
>
> ### Bug Fixes 🐛
>
> * **database_observability.postgres:** Stop retrying explain plans with missing session settings ([#7325](https://github.com/grafana/alloy/issues/7325)) ([0bdc41d](https://github.com/grafana/alloy/commit/0bdc41d34a5fc08a4d6a2a56f148aa122e774622)) (@cristiangreco)
> * **database_observability.sql_server:** Redact native explain-plan XML ([#7230](https://github.com/grafana/alloy/issues/7230)) ([5b01d2a](https://github.com/grafana/alloy/commit/5b01d2a4639bf5efcba37f698e635fc24eff127b)) (@rgeyer, @cristiangreco)
> * **database_observability:** Correct explain plan cost semantics ([#7307](https://github.com/grafana/alloy/issues/7307)) ([2cdeba9](https://github.com/grafana/alloy/commit/2cdeba9a3cdace81abe907a5ec1af137cb577815)) (@cristiangreco, @cursoragent)
> * **database_observability:** Escape strings to avoid logfmt parsing issues ([#7302](https://github.com/grafana/alloy/issues/7302)) ([8b722eb](https://github.com/grafana/alloy/commit/8b722ebb78669f7776502474ae4383759ceb9da5)) (@fridgepoet)
> * **database_observability:** Use `strconv.Quote` on database-derived strings ([#7288](https://github.com/grafana/alloy/issues/7288)) ([7aad05f](https://github.com/grafana/alloy/commit/7aad05fa5a920657200e4cfff09fc9c549c74432)) (@cristiangreco)
> * **deps:** Update gosnowflake to v2.2.0 to fix GO-2026-6665 ([#7340](https://github.com/grafana/alloy/issues/7340)) ([4b1e336](https://github.com/grafana/alloy/commit/4b1e336f0d9f253138730b080a2ba1aaebc7924b)) (@thampiotr)
> * **local.file_match, loki.source.file:** Fix matching through Widows junctions ([#7261](https://github.com/grafana/alloy/issues/7261)) ([653850b](https://github.com/grafana/alloy/commit/653850b14ac076066fc9b460b67a14c892016b39)) (@ptodev)
> * **loki.process:** Move stage.label validation to syntax.Validator ([#7308](https://github.com/grafana/alloy/issues/7308)) ([b24cd5d](https://github.com/grafana/alloy/commit/b24cd5ded474e0558818ed78f0ea5fa3b4b54507)) (@michael-duren)
> * **loki.process:** Move stage.label_keep validation to syntax.Validator ([#7244](https://github.com/grafana/alloy/issues/7244)) ([1f29bd7](https://github.com/grafana/alloy/commit/1f29bd73ee6d38a94da7151e2e70186b96505bfd)) (@michael-duren)
> * **loki.process:** Move stage.limit validation to syntax.Validator ([#7278](https://github.com/grafana/alloy/issues/7278)) ([9423ed4](https://github.com/grafana/alloy/commit/9423ed40c2849c91dfac0a91d3b37100f0de988a)) (@michael-duren)
> * **loki.process:** Move stage.output validation to syntax.Validator ([#7243](https://github.com/grafana/alloy/issues/7243)) ([97a5026](https://github.com/grafana/alloy/commit/97a50267e44d6c2cd7a9f61793dcbb4a9cd5b776)) (@michael-duren)
> * **loki.process:** Move stage.regex to syntax.Validator ([#7342](https://github.com/grafana/alloy/issues/7342)) ([0cbb482](https://github.com/grafana/alloy/commit/0cbb4824fe190517e05b81bb8b0d770d1d522ca2)) (@michael-duren)
> * **loki.process:** Move stage.static_labels validation to syntax.Validator ([#7175](https://github.com/grafana/alloy/issues/7175)) ([2b92bfb](https://github.com/grafana/alloy/commit/2b92bfb075aeb9d0662ce4f5d130483e4ecc11f1)) (@michael-duren)
> * **loki.process:** Move stage.structured_metadata_drop validation to syntax.Validator ([#7245](https://github.com/grafana/alloy/issues/7245)) ([8b55f30](https://github.com/grafana/alloy/commit/8b55f30ebc34b6d7a283f6db2322044f351ca635)) (@michael-duren)
> * **loki.process:** Move stage.tenant validation to syntax.Validator ([#7263](https://github.com/grafana/alloy/issues/7263)) ([5f45ab2](https://github.com/grafana/alloy/commit/5f45ab2e5a0a10eea12737452dbd9cff7727c11b)) (@michael-duren)
> * **loki.source.docker:** Do not time out log streams ([#7297](https://github.com/grafana/alloy/issues/7297)) ([4b2e798](https://github.com/grafana/alloy/commit/4b2e79853f5bc9c1cbf9d474e2cbd4b57017b0ab)) (@SaiPisey2)
> * **loki.source.file:** Reduce CPU usage for long lines ([#7291](https://github.com/grafana/alloy/issues/7291)) ([f98aef2](https://github.com/grafana/alloy/commit/f98aef2c8b25188e9b9b58305e52797837f8e170)) (@kalleep)
> * **loki.source.kubernetes:** Forward log lines with out-of-order timestamps ([#7080](https://github.com/grafana/alloy/issues/7080)) ([41d9001](https://github.com/grafana/alloy/commit/41d9001c1ad36c566d4d4f9c669d91d2f23703e7)) (@johnpinto-clarity)
> * **loki.write:** Catch more runtime errors when parsing config ([#7216](https://github.com/grafana/alloy/issues/7216)) ([32c2180](https://github.com/grafana/alloy/commit/32c2180837b850181cba14b23d794652b0e8a073)) (@kalleep)
> * **loki.write:** Prevent panic on failed update ([#7128](https://github.com/grafana/alloy/issues/7128)) ([3aa1c65](https://github.com/grafana/alloy/commit/3aa1c6577ebb015e2a1124888c91db9396200394)) (@kalleep)
> * **loki.write:** Remove tenant label from metrics ([#7232](https://github.com/grafana/alloy/issues/7232)) ([ad6125b](https://github.com/grafana/alloy/commit/ad6125b4e9c9ad72592c4a83bb08bd82e700d630)) (@kalleep)
> * **loki.write:** Require experimental stability level to enable the WAL ([#7257](https://github.com/grafana/alloy/issues/7257)) ([cc12943](https://github.com/grafana/alloy/commit/cc12943dd38160c216f9861cd557d6ca7462a613)) (@dehaansa)
> * **loki.write:** Retry wal write errors ([#7316](https://github.com/grafana/alloy/issues/7316)) ([fc8eb73](https://github.com/grafana/alloy/commit/fc8eb738ccfb1b18a98d277ba920cdbad27b8935)) (@kalleep)
> * **loki.write:** Zero-initialize counters when the metrics registry is reused ([#7258](https://github.com/grafana/alloy/issues/7258)) ([04838bf](https://github.com/grafana/alloy/commit/04838bff02a3c5106a94b92c757f99104267aa43)) (@dehaansa)
> * **loki:** Add the timestamp to batch size calculation ([#7226](https://github.com/grafana/alloy/issues/7226)) ([222798c](https://github.com/grafana/alloy/commit/222798c8fb8b848a79d1f58f3176e1401ab1ba07)) (@grobinson-grafana)
> * **loki:** Include estimate for stream labels in batch size ([#7176](https://github.com/grafana/alloy/issues/7176)) ([6c131a1](https://github.com/grafana/alloy/commit/6c131a16ec808ebf858fa0f6198165b6e679c8ac)) (@grobinson-grafana)
> * **loki:** Make loki_write_sent_bytes_total and loki_write_dropped_bytes_total count uncompressed bytes ([#7228](https://github.com/grafana/alloy/issues/7228)) ([4de4474](https://github.com/grafana/alloy/commit/4de447412fd3f84687c1cf5c1b1d9b11f5cbe63b)) (@grobinson-grafana)
> * **otelcol.connector.host_info:** Mirror upstream logic and fix potential sources of over-count ([#7236](https://github.com/grafana/alloy/issues/7236)) ([4371d71](https://github.com/grafana/alloy/commit/4371d710ca120dfcdf6808e61c4f65dad682a10d)) (@jcreixell)
> * **otelcol.exporter.loki:** Release fanout lock when the context ends mid-forward ([#7259](https://github.com/grafana/alloy/issues/7259)) ([0308c4d](https://github.com/grafana/alloy/commit/0308c4d28c237320af6f7f62b0b8477bbfb191ec)) (@dehaansa)
> * **otelcol.receiver.cloudflare:** Default max_request_body_size to 20MiB ([#7194](https://github.com/grafana/alloy/issues/7194)) ([2eadc7b](https://github.com/grafana/alloy/commit/2eadc7bdcbdbf8eedd3e53bdb83d2de6b447acda)) (@sindef)
> * **otelcol.receiver.filelog:** Use alphabetical instead of lexicographic sort type ([#7212](https://github.com/grafana/alloy/issues/7212)) ([d652b74](https://github.com/grafana/alloy/commit/d652b74b9ff9589ea5f224c046b6238b99f2dc21)) (@geonusp)
> * **otelcol.receiver.vcenter:** Convert `max_query_metrics` when converting an OpenTelemetry Collector config ([#7377](https://github.com/grafana/alloy/issues/7377)) ([42fe191](https://github.com/grafana/alloy/commit/42fe1910d56b9f5b1068c8df2e338128c403d4e0)) (@ptodev)
> * **otelcol:** Convert the exporter `sending_queue > batch` block when converting an OpenTelemetry Collector config ([#7377](https://github.com/grafana/alloy/issues/7377)) ([42fe191](https://github.com/grafana/alloy/commit/42fe1910d56b9f5b1068c8df2e338128c403d4e0)) (@ptodev)
> * **otelcol:** Converters now read the upstream `keepalive` section of HTTP client and server configs ([#7366](https://github.com/grafana/alloy/issues/7366)) ([1e353a6](https://github.com/grafana/alloy/commit/1e353a6bbc44dbadb507d7c626f0d026fb93a84f)) (@ptodev)
> * **prometheus.remote_write:** Tolerate unknown WAL record types on replay ([#7189](https://github.com/grafana/alloy/issues/7189)) ([26d1a25](https://github.com/grafana/alloy/commit/26d1a2533d2c45f1e5a720aedd3ef119887e54c9)) (@kgeckhart)
>
> ## Upgrading
>
> Read the [release notes] for specific instructions on upgrading from older versions:
>
> [release notes]: https://grafana.com/docs/alloy/v1.21/release-notes/
>
> ## Installation
>
> Refer to our [installation guide] for how to install Grafana Alloy.
>
> [installation guide]: https://grafana.com/docs/alloy/v1.21/get-started/install/

## 1.20.1
- Upgrade Grafana Alloy v1.19.2 -> 1.20.1.

> Upstream v1.20.1: https://github.com/grafana/alloy/releases/tag/v1.20.1
>
> ## [1.20.1](https://github.com/grafana/alloy/compare/v1.20.0...v1.20.1) (2026-09-28)
>
>
> ### Bug Fixes 🐛
>
> * **loki:** Add the timestamp to batch size calculation [backport] ([#7248](https://github.com/grafana/alloy/issues/7248)) ([3457a1c](https://github.com/grafana/alloy/commit/3457a1ccc8da558ffbd162c040a0d8ca62a0c54f)) (@grobinson-grafana)
> * **loki:** Include estimate for stream labels in batch size [backport] ([#7247](https://github.com/grafana/alloy/issues/7247)) ([b346475](https://github.com/grafana/alloy/commit/b346475ab6242f6d9762d37e3c26bee9f65126c0)) (@grobinson-grafana)
> * **loki:** Make loki_write_sent_bytes_total and loki_write_dropped_bytes_total count uncompressed bytes [backport] ([#7249](https://github.com/grafana/alloy/issues/7249)) ([575025a](https://github.com/grafana/alloy/commit/575025a43c8b204cb2e28edd7cb3a71e56455465)) (@grobinson-grafana)
> * **otelcol.connector.host_info:** Mirror upstream logic and fix potential sources of over-count [backport] ([#7253](https://github.com/grafana/alloy/issues/7253)) ([479eb6f](https://github.com/grafana/alloy/commit/479eb6f11b2149b8326d0d229601d977e2630aaf)) (@jcreixell)
> * **otelcol.receiver.cloudflare:** Default max_request_body_size to 20MiB [backport] ([#7254](https://github.com/grafana/alloy/issues/7254)) ([237fac7](https://github.com/grafana/alloy/commit/237fac76db82fd1466f920b577e4274d77bb244d)) (@sindef)
> * **prometheus.remote_write:** Tolerate unknown WAL record types on replay [backport] ([#7237](https://github.com/grafana/alloy/issues/7237)) ([a613be5](https://github.com/grafana/alloy/commit/a613be532ebd9cfa247039c5bee9c2c2ef185625)) (@kgeckhart)
>
> ## Upgrading
>
> Read the [release notes] for specific instructions on upgrading from older versions:
>
> [release notes]: https://grafana.com/docs/alloy/v1.20/release-notes/
>
> ## Installation
>
> Refer to our [installation guide] for how to install Grafana Alloy.
>
> [installation guide]: https://grafana.com/docs/alloy/v1.20/get-started/install/

## 1.19.2

- Upgrade Grafana Alloy v1.17.1 -> v1.19.2.

## 1.17.1-1

- CI/registry: image now builds via **GitHub Actions** and publishes to
  **GHCR** (`ghcr.io/charlestephen/hassio-addons-alloy-{arch}`), replacing
  the Forgejo self-hosted runner / private registry pipeline. The image is
  now public, so no registry credentials are needed to install this app.

- Docs: renamed "add-on" → "app" throughout (branding only, no
  functional change).

## 1.17.0.a

- Upgrade base image from `ghcr.io/home-assistant/base:3.23` to `3.24` (Alpine
  3.24). Brings musl 1.2.5, OpenSSL 3.4, and the latest Python 3.12 patch. No
  change to Alloy configuration or behaviour.

## 1.17.0

- Upgrade Grafana Alloy from `v1.16.2` to `v1.17.0`. Key upstream changes:
  - `otelcol.*` components updated to OpenTelemetry Collector v0.121.
  - `prometheus.operator.*` components add support for scraping `ScrapeConfig`
    custom resources directly.
  - Improved health reporting: `loki.write` now surfaces per-stream send errors
    in the component health endpoint.
  - Minor CPU overhead reduction in `loki.process` when no stage drops a log
    line.
  See the [upstream release notes](https://github.com/grafana/alloy/releases/tag/v1.17.0) for the full list.

## 1.16.2.d

- Grant the AppArmor profile access to `/etc/s6-overlay` so `s6-rc-compile` can
  read the service database at boot (fixes the `s6-rc-compile … Permission
  denied` error under enforcement).

## 1.16.2.c

- Grant the AppArmor profile read access to `/init` and the s6/bashio scripts
  (`ix` → `rix`) so s6-overlay can start under AppArmor enforcement.

## 1.16.2.b

- Add an AppArmor profile (`apparmor.txt`) so the app runs confined under
  Home Assistant. It grants Alloy access to the host Docker socket
  (`/run/docker.sock` / `/var/run/docker.sock`), `/data`, `/config` and outbound
  networking. If you hit unexpected permission errors, set `apparmor: false` in
  the app config to fall back to the default profile.

## 1.16.2.a

- **Docker socket:** the built-in default config now points at
  `/var/run/docker.sock` instead of `/run/docker.sock`. Both refer to the same
  socket — the Supervisor bind-mounts the host Docker socket at
  `/run/docker.sock`, and `/var/run/docker.sock` is its symlink on the Alpine
  base image — so log collection is unchanged. Protection mode must still be
  disabled for the socket to be mounted (see DOCS).

## 1.16.2

- Align the app version with the bundled Grafana Alloy release (`v1.16.2`) so
  upstream auto-updates bump a version Home Assistant can see.

## 1.0.0

- Initial release.
- Grafana Alloy `v1.16.2` on the Home Assistant Alpine base image (`base:3.23`).
- Ships all host container logs to Loki by default via the Docker socket.
- Config precedence: `/config/config.alloy` file → inline `alloy_config` option →
  built-in default.
- Exposes the Alloy HTTP UI / metrics on port `12345`.
