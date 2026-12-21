# Changelog

## 3.8.3

- Upgrading from upstream version 3.8.0 -> 3.8.3

> Upstream v3.8.3: https://github.com/traefik/traefik/releases/tag/v3.8.3
>
> **Important:** Please read the [migration guide](https://doc.traefik.io/traefik/v3.8/migrate/v3/#v383).
>
> **CVE fixed:**
> - Advisory [GHSA-7vpc-68c2-vjw4](https://github.com/traefik/traefik/security/advisories/GHSA-7vpc-68c2-vjw4)
> - Advisory [GHSA-h7j7-gm2j-mq6j](https://github.com/traefik/traefik/security/advisories/GHSA-h7j7-gm2j-mq6j)
> - Advisory [GHSA-jh7r-pf92-7jp8](https://github.com/traefik/traefik/security/advisories/GHSA-jh7r-pf92-7jp8)
>
> **Bug fixes:**
> - **[accesslogs]** Add TLSCurve access log field ([#12714](https://github.com/traefik/traefik/pull/12714) @jacobsee)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.10.0 ([#14510](https://github.com/traefik/traefik/pull/14510) @ldez)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.10.1 ([#14519](https://github.com/traefik/traefik/pull/14519) @ldez)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.10.3 ([#14537](https://github.com/traefik/traefik/pull/14537) @ldez)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.10.3 ([#14549](https://github.com/traefik/traefik/pull/14549) @rtribotte)
> - **[docker]** Bump github.com/docker/cli to v29.10.2 ([#14514](https://github.com/traefik/traefik/pull/14514) @jnoordsij)
> - **[k8s/gatewayapi]** Support TLS options on Gateway listeners ([#14539](https://github.com/traefik/traefik/pull/14539) @rtribotte)
> - **[logs, middleware, tcp]** Change log level from ERROR to DEBUG for rejected IPs in TCP IPAllowList ([#13586](https://github.com/traefik/traefik/pull/13586) @craftydomops)
> - **[metrics, otel]** Use s unit for the OpenTelemetry last config reload success gauge ([#14545](https://github.com/traefik/traefik/pull/14545) @kpdagrt22)
> - **[middleware]** Avoid per-token allocations when parsing Accept-Encoding ([#14414](https://github.com/traefik/traefik/pull/14414) @youkoulayley)
> - **[middleware, k8s/ingress-nginx]** Derive the ingress-nginx auth identity headers from the request ([#14367](https://github.com/traefik/traefik/pull/14367) @youkoulayley)
> - **[tls, k8s/gatewayapi]** Support TLS options on BackendTLSPolicy ([#14532](https://github.com/traefik/traefik/pull/14532) @rtribotte)
> - **[tls, server, tcp]** Apply the entryPoint readTimeout to the TLS handshake of TCP routers ([#14431](https://github.com/traefik/traefik/pull/14431) @rtribotte)
> - **[webui]** Bump webui dependencies ([#14518](https://github.com/traefik/traefik/pull/14518) @gndz07)
>
> **Documentation:**
> - **[tls]** Test and document ML-DSA certificates with mutual TLS ([#14102](https://github.com/traefik/traefik/pull/14102) @Enucatl)
>
> Upstream v3.8.2: https://github.com/traefik/traefik/releases/tag/v3.8.2
>
> **Important:** Please read the [migration guide](https://doc.traefik.io/traefik/v3.8/migrate/v3/#v382).
>
> **Bug fixes:**
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.9.0 ([#14467](https://github.com/traefik/traefik/pull/14467) @ldez)
> - **[otel]** Use By unit for OpenTelemetry bytes metrics ([#14464](https://github.com/traefik/traefik/pull/14464) @rtribotte)
> - **[plugins]** Bump Go toolchain to go1.27.5 and yaegi/v2 to v2.0.2 ([#14496](https://github.com/traefik/traefik/pull/14496) @kevinpollet)
> - **[plugins]** Bump github.com/tetratelabs/wazero to v1.12.0 ([#14502](https://github.com/traefik/traefik/pull/14502) @ump45nose)
> - **[tls, service]** Add TLS options to servers transport ([#14468](https://github.com/traefik/traefik/pull/14468) @rtribotte)
> - **[tls, service]** Add TLS options to TCP servers transport ([#14504](https://github.com/traefik/traefik/pull/14504) @rtribotte)
>
> **Documentation:**
> - **[tls]** Document servers transport options affecting post-quantum key exchange ([#14462](https://github.com/traefik/traefik/pull/14462) @rtribotte)
> - Link the official Docker image in README ([#14480](https://github.com/traefik/traefik/pull/14480) @amazon7737)
>
> Upstream v3.8.1: https://github.com/traefik/traefik/releases/tag/v3.8.1
>
> **Important:** Please read the [migration guide](https://doc.traefik.io/traefik/v3.8/migrate/v3/#v381).
>
> **CVE fixed:**
> - Advisory [GHSA-h422-c34x-hh7w](https://github.com/traefik/traefik/security/advisories/GHSA-h422-c34x-hh7w)
> - Advisory [GHSA-m3gr-xf9r-m4pm](https://github.com/traefik/traefik/security/advisories/GHSA-m3gr-xf9r-m4pm)
> - Advisory [GHSA-mr26-95m4-7g93](https://github.com/traefik/traefik/security/advisories/GHSA-mr26-95m4-7g93)
> - Advisory [GHSA-wggr-xpvg-397w](https://github.com/traefik/traefik/security/advisories/GHSA-wggr-xpvg-397w)
>
> **Bug fixes:**
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.8.2 ([#14413](https://github.com/traefik/traefik/pull/14413) @ldez)
> - **[fastproxy]** Do not block FastProxy requests waiting for the response headers ([#14308](https://github.com/traefik/traefik/pull/14308) @kevinpollet)
> - **[http3]** Bump github.com/quic-go/quic-go to v0.66.0 ([#14373](https://github.com/traefik/traefik/pull/14373) @jnoordsij)
> - **[k8s/crd, k8s/gatewayapi]** Consider endpoints with a nil ready condition as ready ([#14223](https://github.com/traefik/traefik/pull/14223) @zl86790)
> - **[k8s/ingress]** Fallback to ClusterIP when published service has no ExternalIPs ([#13357](https://github.com/traefik/traefik/pull/13357) @goingforstudying-ctrl)
> - **[k8s/ingress, k8s/crd, k8s/gatewayapi]** Reject cross-provider references when crossProviderNamespaces is empty ([#14384](https://github.com/traefik/traefik/pull/14384) @youkoulayley)
> - **[kv]** Bump go.etcd.io/etcd modules to v3.7.4 ([#14429](https://github.com/traefik/traefik/pull/14429) @amazon7737)
> - **[metrics]** Fix open connections gauge with StatsD and InfluxDB2 ([#14374](https://github.com/traefik/traefik/pull/14374) @rtribotte)
> - **[plugins]** Resolve WASM plugin mounts with os.Root ([#14435](https://github.com/traefik/traefik/pull/14435) @juliens)
> - **[server]** Fix TLS options shared across routers on the same entry point ([#14421](https://github.com/traefik/traefik/pull/14421) @kevinpollet)
> - **[service]** Warn when a mirroring service has no maxBodySize limit ([#14416](https://github.com/traefik/traefik/pull/14416) @kunalvirwal)
> - **[tls]** Support post-quantum curve preferences and warn when none is set ([#14453](https://github.com/traefik/traefik/pull/14453) @rtribotte)
> - **[tls]** Fix panic when serving a nil default TLS certificate ([#14407](https://github.com/traefik/traefik/pull/14407) @lingyicute)
> - **[tls, file]** Do not ignore unreadable CA files ([#14430](https://github.com/traefik/traefik/pull/14430) @youkoulayley)
>
> **Documentation:**
> - **[k8s]** Fix crossProviderNamespaces default in documentation ([#14399](https://github.com/traefik/traefik/pull/14399) @kevinpollet)
> - **[middleware, service]** Warn on unlimited body buffering in mirroring, failover and forwardAuth ([#14415](https://github.com/traefik/traefik/pull/14415) @kunalvirwal)
> - **[plugins]** Document Yaegi v2 opt-in on the Extend Traefik page ([#14368](https://github.com/traefik/traefik/pull/14368) @nmengin)
> - Add v3.8 to supported version docs ([#14369](https://github.com/traefik/traefik/pull/14369) @jnoordsij)
> - Document that the Forwarded header is passed through unchanged ([#14385](https://github.com/traefik/traefik/pull/14385) @emilevauge)
> - Update active support end date for v3.7 ([#14370](https://github.com/traefik/traefik/pull/14370) @kevinpollet)

## 3.8.0

- Upgrading from upstream version 3.7.18-2 -> 3.8.0

> Upstream v3.8.0: https://github.com/traefik/traefik/releases/tag/v3.8.0
>
> **Important:** Please read the [migration guide](https://doc.traefik.io/traefik/v3.8/migrate/v3/#v380).
>
> **CVE fixed:**
> - Advisory [GHSA-3rh5-223h-cpwr](https://github.com/traefik/traefik/security/advisories/GHSA-3rh5-223h-cpwr)
> - Advisory [GHSA-42x2-976f-ph52](https://github.com/traefik/traefik/security/advisories/GHSA-42x2-976f-ph52)
> - Advisory [GHSA-9657-c2gv-wjpj](https://github.com/traefik/traefik/security/advisories/GHSA-9657-c2gv-wjpj)
>
> **Enhancement:**
> - **[acme]** Add reusePrivateKey option ([#13004](https://github.com/traefik/traefik/pull/13004) @ldez)
> - **[docker, k8s/ingress, middleware, k8s/crd, k8s/gatewayapi]** Add per router responding timeouts ([#13537](https://github.com/traefik/traefik/pull/13537) @sdelicata)
> - **[k8s]** Strip managedFields in informers ([#13396](https://github.com/traefik/traefik/pull/13396) @kevinpollet)
> - **[k8s, k8s/gatewayapi]** Support BackendTLSPolicy for TLSRoute ([#13332](https://github.com/traefik/traefik/pull/13332) @kevinpollet)
> - **[k8s, nomad]** Remove redundant provider config hashing ([#13446](https://github.com/traefik/traefik/pull/13446) @kevinpollet)
> - **[k8s/crd]** Add new forwarding timeouts in ServersTransport ([#12716](https://github.com/traefik/traefik/pull/12716) @LBF38)
> - **[k8s/crd]** Resolve urn:k8s:configmap: in a plugin configuration ([#14118](https://github.com/traefik/traefik/pull/14118) @emilevauge)
> - **[k8s/gatewayapi]** Support Backend TLS policy for gRPC backends ([#13265](https://github.com/traefik/traefik/pull/13265) @KirylJazzSax)
> - **[k8s/gatewayapi]** Update Gateway API statuses once routing config is built ([#13327](https://github.com/traefik/traefik/pull/13327) @AnatoleLucet)
> - **[k8s/gatewayapi]** Consume TCPRoute through its v1 version and drop Gateway API v1.5.x support ([#13626](https://github.com/traefik/traefik/pull/13626) @rtribotte)
> - **[k8s/gatewayapi]** Isolate the Kubernetes Gateway API listeners ([#13738](https://github.com/traefik/traefik/pull/13738) @rtribotte)
> - **[k8s/gatewayapi]** Add Gateway API ListenerSet (GEP-1713) support ([#12909](https://github.com/traefik/traefik/pull/12909) @mydoomfr)
> - **[k8s/gatewayapi]** Add GatewayClass option ([#14029](https://github.com/traefik/traefik/pull/14029) @kevinpollet)
> - **[k8s/gatewayapi]** Support Gateway client certificate validation ([#14129](https://github.com/traefik/traefik/pull/14129) @gndz07)
> - **[k8s/gatewayapi]** Support HTTPRoute backendRequest timeout ([#14130](https://github.com/traefik/traefik/pull/14130) @rtribotte)
> - **[k8s/gatewayapi]** Support Gateway backend client certificate ([#14119](https://github.com/traefik/traefik/pull/14119) @nmengin)
> - **[k8s/gatewayapi]** Support HTTPRoute retry ([#14127](https://github.com/traefik/traefik/pull/14127) @Neffi42)
> - **[k8s/gatewayapi]** Support HTTPRoute RequestMirror filter ([#14123](https://github.com/traefik/traefik/pull/14123) @juliens)
> - **[k8s/gatewayapi]** Support ClusterTrustBundle CA certificate references ([#13410](https://github.com/traefik/traefik/pull/13410) @aliamerj)
> - **[k8s/gatewayapi]** Support Gateway API listener filters ([#14320](https://github.com/traefik/traefik/pull/14320) @rtribotte)
> - **[k8s/ingress]** Add reportNodeInternalIPs option to report node internal IPs in Ingress status ([#12920](https://github.com/traefik/traefik/pull/12920) @qwerty8811)
> - **[k8s/ingress]** Optimize loadService calls for multiple paths sharing the same service host:port ([#13407](https://github.com/traefik/traefik/pull/13407) @nandorKollar)
> - **[k8s/ingress-nginx]** Add disableHTTPEntryPoint option ([#13354](https://github.com/traefik/traefik/pull/13354) @sinashahoveisi)
> - **[metrics]** Add QUERY to the recognized HTTP methods for metrics labeling ([#13667](https://github.com/traefik/traefik/pull/13667) @Nelwhix)
> - **[middleware]** Supports configuring a minimum number of requests for circuit breaker ([#13459](https://github.com/traefik/traefik/pull/13459) @hanxiantao)
> - **[middleware]** Add a tap middleware ([#13962](https://github.com/traefik/traefik/pull/13962) @emilevauge)
> - **[middleware]** Expose disableRequestBuffer and disableResponseBuffer for buffering middleware ([#13029](https://github.com/traefik/traefik/pull/13029) @zalbiraw)
> - **[middleware, k8s/gatewayapi]** Add Gateway API HTTPRoute CORS filter ([#13437](https://github.com/traefik/traefik/pull/13437) @AnatoleLucet)
> - **[middleware, k8s/ingress-nginx]** Support nginx.ingress.kubernetes.io/limit-allowlist annotation ([#12918](https://github.com/traefik/traefik/pull/12918) @foxcool)
> - **[middleware, service, k8s/ingress-nginx]** Add optional X-Forwarded-Scheme and X-Scheme headers in forwarded headers middleware ([#12914](https://github.com/traefik/traefik/pull/12914) @qwerty8811)
> - **[otel]** Build OTel resource once ([#13923](https://github.com/traefik/traefik/pull/13923) @kasader)
> - **[plugins]** Add Yaegi v2 as an experimental runtime for plugins ([#14276](https://github.com/traefik/traefik/pull/14276) @juliens)
> - **[plugins]** Update Yaegi v2 and add fileMapping and mounts settings ([#14303](https://github.com/traefik/traefik/pull/14303) @juliens)
> - **[rules]** Support double wildcard in Host and HostSNI matchers ([#13882](https://github.com/traefik/traefik/pull/13882) @rtribotte)
> - **[tls, service, k8s/gatewayapi]** Support TLS and Backend TLS Policy SAN validation ([#13249](https://github.com/traefik/traefik/pull/13249) @aliamerj)
>
> **Bug fixes:**
> - **[accesslogs]** Escape double quotes in quoted log fields ([#13180](https://github.com/traefik/traefik/pull/13180) @KaanSimsek)
> - **[acme]** Bump github.com/go-acme/lego/v5 ([#13359](https://github.com/traefik/traefik/pull/13359) @juliens)
> - **[acme]** Bump software.sslmate.com/src/go-pkcs12 to v0.7.3 ([#13477](https://github.com/traefik/traefik/pull/13477) @rtribotte)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.3.1 ([#13547](https://github.com/traefik/traefik/pull/13547) @ldez)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.4.1 ([#13759](https://github.com/traefik/traefik/pull/13759) @ldez)
> - **[acme]** Disable recursive nss propagation by default for DNS challenge ([#13830](https://github.com/traefik/traefik/pull/13830) @rtribotte)
> - **[acme]** Do not require recursive nameservers propagation by default for the DNS-01 challenge ([#13710](https://github.com/traefik/traefik/pull/13710) @amazon7737)
> - **[acme]** Close the newly created ACME storage file on Windows ([#13860](https://github.com/traefik/traefik/pull/13860) @datrixlab)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.5.1 ([#13929](https://github.com/traefik/traefik/pull/13929) @ldez)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.5.2 ([#13952](https://github.com/traefik/traefik/pull/13952) @ldez)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.6.0 ([#14166](https://github.com/traefik/traefik/pull/14166) @ldez)
> - **[acme]** Bump github.com/go-jose/go-jose/v4 to v4.1.6 ([#14165](https://github.com/traefik/traefik/pull/14165) @Mheaus)
> - **[acme]** Bump github.com/go-acme/lego/v5 to v5.7.0 ([#14343](https://github.com/traefik/traefik/pull/14343) @ldez)
> - **[acme, logs]** Bump github.com/go-acme/lego/v5 ([#13154](https://github.com/traefik/traefik/pull/13154) @ldez)
> - **[acme, tls]** Ignore negated matchers when parsing rule domains ([#13725](https://github.com/traefik/traefik/pull/13725) @rtribotte)
> - **[acme, tls]** Keep the OCSP staple cache janitor alive ([#14257](https://github.com/traefik/traefik/pull/14257) @rtribotte)
> - **[authentication]** Limit BasicAuth password length ([#14168](https://github.com/traefik/traefik/pull/14168) @Neffi42)
> - **[authentication]** Support connection-bound authentication schemes in Proxy-Authorization ([#14203](https://github.com/traefik/traefik/pull/14203) @Neffi42)
> - **[authentication, service]** Support NTLM and Kerberos authentication in ForwardAuth ([#14084](https://github.com/traefik/traefik/pull/14084) @juliens)
> - **[authentication, service, k8s/ingress-nginx]** Support NTLM and Kerberos in ForwardAuth and ingress-nginx auth-url ([#14091](https://github.com/traefik/traefik/pull/14091) @juliens)
> - **[consulcatalog, nomad]** Build a collision-free item key in the Consul Catalog and Nomad providers ([#13741](https://github.com/traefik/traefik/pull/13741) @rtribotte)
> - **[docker]** Bump github.com/docker/cli to v29.8.1 ([#13934](https://github.com/traefik/traefik/pull/13934) @kevinpollet)
> - **[docker, docker/swarm, http, k8s/knative]** Redact static provider fields ([#14305](https://github.com/traefik/traefik/pull/14305) @jspdown)
> - **[docker, ecs]** Migrate to github.com/moby/moby modules ([#12672](https://github.com/traefik/traefik/pull/12672) @thaJeztah)
> - **[docker, ecs]** Migrate to github.com/moby/moby modules ([#13053](https://github.com/traefik/traefik/pull/13053) @mmatur)
> - **[fastproxy]** Reject out-of-range status codes from backends when using FastProxy ([#13635](https://github.com/traefik/traefik/pull/13635) @gndz07)
> - **[fastproxy]** Bump github.com/valyala/fasthttp to v1.73.0 ([#13769](https://github.com/traefik/traefik/pull/13769) @mmatur)
> - **[fastproxy]** Isolate NTLM and Negotiate backend connections in FastProxy ([#13914](https://github.com/traefik/traefik/pull/13914) @kevinpollet)
> - **[fastproxy]** Add a non-regression test for CR/LF in FastProxy request headers ([#13642](https://github.com/traefik/traefik/pull/13642) @mturac)
> - **[fastproxy]** Fix concurrent buffer reads on upgraded connections ([#14023](https://github.com/traefik/traefik/pull/14023) @juliens)
> - **[file]** Improve file provider behavior regarding dangling symlinks ([#12449](https://github.com/traefik/traefik/pull/12449) @fh-yuxiao-zeng)
> - **[file]** Include the filename in file provider configuration errors ([#13527](https://github.com/traefik/traefik/pull/13527) @lazerg)
> - **[healthcheck, cli]** Fix the default address of partially configured internal entry points ([#13939](https://github.com/traefik/traefik/pull/13939) @amazon7737)
> - **[http3]** Bump github.com/quic-go/quic-go to v0.59.1 ([#13300](https://github.com/traefik/traefik/pull/13300) @rtribotte)
> - **[http3]** Bump github.com/quic-go/quic-go to v0.61.0 ([#13688](https://github.com/traefik/traefik/pull/13688) @jnoordsij)
> - **[http3]** Apply read timeout, idle timeout, and max header bytes for HTTP/3 ([#13717](https://github.com/traefik/traefik/pull/13717) @gndz07)
> - **[http3]** Dedicate a transport per HTTP/3 client connection ([#13812](https://github.com/traefik/traefik/pull/13812) @sdelicata)
> - **[http3]** Bump github.com/quic-go/quic-go to v0.64.1 ([#14132](https://github.com/traefik/traefik/pull/14132) @janpachol)
> - **[http3]** Bump github.com/quic-go/quic-go to v0.65.0 ([#14258](https://github.com/traefik/traefik/pull/14258) @amazon7737)
> - **[k8s]** Index Kubernetes EndpointSlice by service name ([#13395](https://github.com/traefik/traefik/pull/13395) @kevinpollet)
> - **[k8s]** Detect EndpointSlice condition changes ([#13405](https://github.com/traefik/traefik/pull/13405) @kevinpollet)
> - **[k8s]** Sort endpointslices to keep backend IPs consistent across rebuilds ([#13406](https://github.com/traefik/traefik/pull/13406) @kevinpollet)
> - **[k8s]** Fix panic when endpointslice port value or name is nil ([#13481](https://github.com/traefik/traefik/pull/13481) @kevinpollet)
> - **[k8s]** Fix typos in docs and an OCSP log message ([#13722](https://github.com/traefik/traefik/pull/13722) @MsfPablo)
> - **[k8s]** Split YAML test fixtures on CRLF document separators ([#13866](https://github.com/traefik/traefik/pull/13866) @masharma2004)
> - **[k8s, k8s/gatewayapi]** Fix ExtensionRef filters on backendRefs to resolve against the HTTPRoute namespace ([#13462](https://github.com/traefik/traefik/pull/13462) @gndz07)
> - **[k8s, k8s/ingress-nginx]** Fix ingress-nginx ssl passthrough status updates ([#13212](https://github.com/traefik/traefik/pull/13212) @nickmnt)
> - **[k8s, k8s/ingress-nginx]** Fix redirect www host with a non-numeric port ([#13708](https://github.com/traefik/traefik/pull/13708) @mmatur)
> - **[k8s/crd]** Remove cross-provider sanitization for Kubernetes service loading ([#13087](https://github.com/traefik/traefik/pull/13087) @rtribotte)
> - **[k8s/crd]** Fix cross-provider ref check for Kubernetes CRD provider ([#13121](https://github.com/traefik/traefik/pull/13121) @rtribotte)
> - **[k8s/crd]** Fix cross-provider ref check for TCP ServersTransport in Kubernetes CRD provider ([#13458](https://github.com/traefik/traefik/pull/13458) @gndz07)
> - **[k8s/crd]** Fix cross-namespace service reference check in Kubernetes CRD provider ([#13573](https://github.com/traefik/traefik/pull/13573) @gndz07)
> …

## 3.7.18-2

- Migrate a static `traefik.yml` (not only `traefik.yaml`) out of the old dynamic folder into `/config`. Without this it was loaded as a dynamic route file and never found at the custom config path.
- Fix the service `finish` scripts: they called `s6-test`, which the base image does not ship ("unable to spawn s6-test").

## 3.7.18-1

- Use the app's own config folder (`app_config`, `/config`) instead of the Home Assistant config directory. Defaults are now `/config/dynamic/` and `/config/traefik.yaml`; existing files under `/homeassistant/traefik/` are migrated once.

## 3.7.18

- Upgrading from upstream version 3.7.17-6 -> 3.7.18

> Upstream v3.7.18: https://github.com/traefik/traefik/releases/tag/v3.7.18
>
> **Important:** Please read the [migration guide](https://doc.traefik.io/traefik/v3.7/migrate/v3/#v3718).
>
> **Bug fixes:**
> - **[authentication]** Limit BasicAuth password length ([#14168](https://github.com/traefik/traefik/pull/14168) @Neffi42)
> - **[authentication]** Support connection-bound authentication schemes in Proxy-Authorization ([#14203](https://github.com/traefik/traefik/pull/14203) @Neffi42)
> - **[k8s/ingress-nginx]** Apply host-less auth-tls annotations to the default TLS option ([#14224](https://github.com/traefik/traefik/pull/14224) @rtribotte)
> - **[k8s/ingress-nginx]** Apply Ingress NGINX CORS before the redirect annotations ([#14093](https://github.com/traefik/traefik/pull/14093) @lazerg)
> - **[k8s/ingress-nginx]** Fix Ssl-Client-* headers when Ingresses share a host ([#14160](https://github.com/traefik/traefik/pull/14160) @Neffi42)
> - **[k8s/knative]** Bump knative.dev/pkg to v0.0.0-20261102011501-7b6dcbbe4ea4 ([#14220](https://github.com/traefik/traefik/pull/14220) @kevinpollet)
> - **[middleware]** Accept uppercase Q weight in compress Accept-Encoding parsing ([#14153](https://github.com/traefik/traefik/pull/14153) @locker95)
> - **[middleware]** Bump github.com/vulcand/oxy to v2.3.2 ([#14241](https://github.com/traefik/traefik/pull/14241) @ldez)
> - **[middleware, performance]** Limit zstd encoder memory in the Compress middleware ([#14167](https://github.com/traefik/traefik/pull/14167) @juliens)
> - **[plugins]** Fix deterministic randomness in WASM plugins ([#14107](https://github.com/traefik/traefik/pull/14107) @yugfletcher)
> - **[plugins]** Bump github.com/traefik/yaegi to v0.16.3 ([#14231](https://github.com/traefik/traefik/pull/14231) @juliens)
> - **[server]** Validate HTTP Host matcher values ([#13571](https://github.com/traefik/traefik/pull/13571) @Milad93R)
> - **[server]** Resolve dot-segments and empty segments with path parameters ([#14188](https://github.com/traefik/traefik/pull/14188) @Neffi42)
> - **[server, grpc]** Add regression test for gRPC bidirectional streams ([#14037](https://github.com/traefik/traefik/pull/14037) @ozenyunus35)
> - **[service]** Fix SPIFFE configuration for the TCP servers transport ([#14200](https://github.com/traefik/traefik/pull/14200) @simpleqt)
> - **[tcp]** Detect TCP connection reset on read when the error is wrapped ([#14046](https://github.com/traefik/traefik/pull/14046) @noakky)
>
> **Documentation:**
> - **[k8s/ingress-nginx]** List missing ingress-nginx annotations as unsupported ([#14163](https://github.com/traefik/traefik/pull/14163) @lazerg)
> - **[middleware]** Use a Secret for basicAuth in the Chain middleware Kubernetes example ([#14143](https://github.com/traefik/traefik/pull/14143) @lazerg)
> - **[middleware]** Fix grammar in observability and InFlightReq pages ([#14209](https://github.com/traefik/traefik/pull/14209) @m-shahi)
> - **[plugins]** Fix typos in plugin type error and documentation ([#14186](https://github.com/traefik/traefik/pull/14186) @sarankumar1325)
> - Add version to the dot-segments migration note ([#14248](https://github.com/traefik/traefik/pull/14248) @kevinpollet)
> - Fix Docker Hub link in README ([#14198](https://github.com/traefik/traefik/pull/14198) @GUOZIJAN)
> - Fix broken anchors in providers overview, SPIFFE and v3 migration docs ([#14027](https://github.com/traefik/traefik/pull/14027) @SatvikMishra08)
> - Fix dead and redirecting external links ([#14139](https://github.com/traefik/traefik/pull/14139) @rachana5)
> - Move AI assistance disclosure to the pull request description ([#14194](https://github.com/traefik/traefik/pull/14194) @Neffi42)
> - Update download and GitHub star counts ([#14193](https://github.com/traefik/traefik/pull/14193) @tomatokoolaid)

## 3.7.17-6

- Create `/homeassistant/traefik/` on start. On a fresh install nothing created it, so the file provider failed with "unable to read directory".

## 3.7.17-5

- Treat `/addon_configs/<slug>` and `/config` as the same bind mount when
  they share an inode; skip copy/rm so start no longer fails.

## 3.7.17-4

- Refresh idempotent legacy migration helpers (comment trim).

## 3.7.17-3

- Fix start failure when `/homeassistant/traefik` already has files: merge used
  `cp -an`, which exits non-zero on existing paths under `set -e`. Migration is
  now idempotent (drop leftover `/config/traefik`, keep dest).

## 3.7.17-2

- One-shot migrate: copy leftover `/config/traefik` (and legacy `addon_configs/…_traefik`) into `/homeassistant/traefik`, then remove the legacy trees.

## 3.7.17-1

- Fix wrong default config directory. `3.7.17` mapped dynamic/custom paths to
  `/config/traefik/`, which is the app’s own config mount — not the Home
  Assistant configuration directory. Defaults are now `/homeassistant/traefik/`
  (`homeassistant_config`), i.e. `traefik/` next to `configuration.yaml` on
  disk. If you already put files under `/config/traefik/`, move them to
  `homeassistant/traefik/` (or set `dynamic_configuration_path` /
  `custom_config.config_file` explicitly).

## 3.7.17

- First release in this repository wrapping Traefik `v3.7.17` (binary from
  GitHub Releases on the HA base image).
- File-based dynamic config, optional Let's Encrypt, custom static config
  override, Ingress dashboard via nginx.
- Version tracked via `upstream_repo: traefik/traefik`.

> Upstream v3.7.17: https://github.com/traefik/traefik/releases/tag/v3.7.17
