# Changelog

## 13.4.1

- Upgrading from upstream version 13.4.0 -> 13.4.1

> Upstream v13.4.1: https://github.com/grafana/grafana/releases/tag/v13.4.1
>
> [Download page](https://grafana.com/grafana/download/13.4.1)
> [What's new highlights](https://grafana.com/docs/grafana/latest/whatsnew/)
>
> ### Security
>
> - Security: Fix CVE-2026-110329
> - Security: Fix CVE-2026-111006
> - Security: Fix CVE-2026-119063
> - Security: Fix CVE-2026-130388
> - Security: Fix CVE-2026-130389
> - Security: Fix CVE-2026-130404
> - Security: Fix CVE-2026-142621
>
> ### Features and enhancements
>
> - **Git Sync:** Keep user annotations in files and report the ones it ignores [#140177](https://github.com/grafana/grafana/pull/140177), [@grafana-writer[bot]](https://github.com/grafana-writer[bot])
> - **Provisioning:** Stop requesting branches when the branch can't be changed [#140114](https://github.com/grafana/grafana/pull/140114), [@grafana-writer[bot]](https://github.com/grafana-writer[bot])
>
> ### Bug fixes
>
> - **Dashboards:** Fix crash when a constant variable references itself [#140829](https://github.com/grafana/grafana/pull/140829), [@ivanortegaalba](https://github.com/ivanortegaalba)
> - **Dashboards:** Keep row and tab variables working after undoing a layout switch [#140297](https://github.com/grafana/grafana/pull/140297), [@jackeddisciple](https://github.com/jackeddisciple)
> - **Dashboards:** Reject v2 specs on v0 and v1 updates [#140663](https://github.com/grafana/grafana/pull/140663), [@grafana-writer[bot]](https://github.com/grafana-writer[bot])
> - **Public dashboards:** Fix rendering across organizations [#140559](https://github.com/grafana/grafana/pull/140559), [@grafana-writer[bot]](https://github.com/grafana-writer[bot])

## 13.4.0

- Upgrading from upstream version 13.3.2 -> 13.4.0

> Upstream v13.4.0: https://github.com/grafana/grafana/releases/tag/v13.4.0
>
> [Download page](https://grafana.com/grafana/download/13.4.0)
> [What's new highlights](https://grafana.com/docs/grafana/latest/whatsnew/)
>
> ### Security
>
> - Security: Fix CVE-2026-88965
>
> ### Features and enhancements
>
> - **Alerting:** Ignore Threshold expression evaluators in rule fingerprint [#136385](https://github.com/grafana/grafana/pull/136385), [@yuri-tceretian](https://github.com/yuri-tceretian)
> - **AuthN:** Fetch tenant quota settings (Enterprise)
> - **BrowseDashboards:** Stop the request per selected search result [#139695](https://github.com/grafana/grafana/pull/139695), [@Clarity-89](https://github.com/Clarity-89)
> - **Combobox:** Truncate clipped values with an ellipsis [#135856](https://github.com/grafana/grafana/pull/135856), [@Clarity-89](https://github.com/Clarity-89)
> - **Command palette:** Ignore Shift+Enter for result activation [#137579](https://github.com/grafana/grafana/pull/137579), [@Clarity-89](https://github.com/Clarity-89)
> - **Dashboards:** Keep ad hoc multi-value operators after a version restore, JSON save or discard [#137380](https://github.com/grafana/grafana/pull/137380), [@nicwestvold](https://github.com/nicwestvold)
> - **Dashboards:** Restore deleted dashboards when their legacy ID was taken [#138152](https://github.com/grafana/grafana/pull/138152), [@Clarity-89](https://github.com/Clarity-89)
> - **Data Source:** Add series_limit option to fail Prometheus queries with too many series [#137921](https://github.com/grafana/grafana/pull/137921), [@adamyeats](https://github.com/adamyeats)
> - **Folders:** Enable starred folders for all users [#136846](https://github.com/grafana/grafana/pull/136846), [@Clarity-89](https://github.com/Clarity-89)
> - **Folders:** Remove the foldersAppPlatformAPI feature toggle [#136936](https://github.com/grafana/grafana/pull/136936), [@Clarity-89](https://github.com/Clarity-89)
> - **Git Sync:** Track queue entries separately and exclude retry backoff [#134741](https://github.com/grafana/grafana/pull/134741), [@ferruvich](https://github.com/ferruvich)
> - **Home:** Show your next on-call shift up to six months ahead [#139206](https://github.com/grafana/grafana/pull/139206), [@Clarity-89](https://github.com/Clarity-89)
> - **Homepage:** Show the redesigned homepage to all users [#136272](https://github.com/grafana/grafana/pull/136272), [@Clarity-89](https://github.com/Clarity-89)
> - **Log Details Stack Trace:** Add support to display full screen [#137088](https://github.com/grafana/grafana/pull/137088), [@matyax](https://github.com/matyax)
> - **Log Details:** Fully deprecate displayed fields controls - #136291 [#136332](https://github.com/grafana/grafana/pull/136332), [@matyax](https://github.com/matyax)
> - **Log Line:** Show in the list when a log line containts log-related fields or a stack trace [#136039](https://github.com/grafana/grafana/pull/136039), [@matyax](https://github.com/matyax)
> - **Logs Panel:** Extract infinite scroll log line renderer for better performance [#136345](https://github.com/grafana/grafana/pull/136345), [@matyax](https://github.com/matyax)
> - **Logs Table:** Show in the list when a log line containts log-related fields or a stack trace [#136161](https://github.com/grafana/grafana/pull/136161), [@matyax](https://github.com/matyax)
> - **Logs:** Add support for infinite scrolling in the top direction [#138121](https://github.com/grafana/grafana/pull/138121), [@matyax](https://github.com/matyax)
> - **Middleware:** Stop logging gzip warnings for 304 and 204 responses [#136097](https://github.com/grafana/grafana/pull/136097), [@lazerg](https://github.com/lazerg)
> - **Notebooks:** Open a new notebook from the kind registry in edit mode [#139573](https://github.com/grafana/grafana/pull/139573), [@Clarity-89](https://github.com/Clarity-89)
> - **Playlists:** Add per-dashboard interval support [#137146](https://github.com/grafana/grafana/pull/137146), [@evictorero](https://github.com/evictorero)
> - **Plugins:** Preinstall Grafana Assistant Onboarding app [#139549](https://github.com/grafana/grafana/pull/139549), [@svennergr](https://github.com/svennergr)
> - **Plugins:** add callAppPluginProxy [#137300](https://github.com/grafana/grafana/pull/137300), [@hugohaggmark](https://github.com/hugohaggmark)
> - **Plugins:** add getAppPluginHealth [#136816](https://github.com/grafana/grafana/pull/136816), [@hugohaggmark](https://github.com/hugohaggmark)
> - **Provisioning:** Always create and maintain folder metadata [#134727](https://github.com/grafana/grafana/pull/134727), [@ferruvich](https://github.com/ferruvich)
> - **Provisioning:** Don't prompt about unsaved changes when deleting a repository [#139311](https://github.com/grafana/grafana/pull/139311), [@Clarity-89](https://github.com/Clarity-89)
> - **Provisioning:** Filter repository resources by type [#137985](https://github.com/grafana/grafana/pull/137985), [@amalavet](https://github.com/amalavet)
> - **Provisioning:** Preserve existing folder identities when creating children [#137429](https://github.com/grafana/grafana/pull/137429), [@ferruvich](https://github.com/ferruvich)
> - **Provisioning:** Remove obsolete folder metadata flag plumbing [#134728](https://github.com/grafana/grafana/pull/134728), [@ferruvich](https://github.com/ferruvich)
> - **Provisioning:** Retire provisioningFolderMetadata feature flag [#134729](https://github.com/grafana/grafana/pull/134729), [@ferruvich](https://github.com/ferruvich)
> - **Provisioning:** Show live resource summary during initial sync [#137553](https://github.com/grafana/grafana/pull/137553), [@ferruvich](https://github.com/ferruvich)
> - **Provisioning:** Stop the unsaved changes prompt after saving a new dashboard [#139378](https://github.com/grafana/grafana/pull/139378), [@amalavet](https://github.com/amalavet)
> - **Provisioning:** allow same-host URL change on connection-backed repositories [#137070](https://github.com/grafana/grafana/pull/137070), [@MissingRoberto](https://github.com/MissingRoberto)
> - **Query Editor:** Promote queryEditorNext to GA [#137627](https://github.com/grafana/grafana/pull/137627), [@Develer](https://github.com/Develer)
> - **Server:** Prefer the system time zone database over a bundled copy [#139395](https://github.com/grafana/grafana/pull/139395), [@hairyhenderson](https://github.com/hairyhenderson)
> - **Stars:** Expose the stars service and star button to plugins [#138612](https://github.com/grafana/grafana/pull/138612), [@Clarity-89](https://github.com/Clarity-89)
> - **Stars:** Show starred objects of other app platform kinds [#136105](https://github.com/grafana/grafana/pull/136105), [@Clarity-89](https://github.com/Clarity-89)
> - **Trace view:** Show a collapsible summary for the erroring span [#135276](https://github.com/grafana/grafana/pull/135276), [@joey-grafana](https://github.com/joey-grafana)
> - **Tracing:** Deprecate Jaeger text-map propagation [#139747](https://github.com/grafana/grafana/pull/139747), [@AshrithaSB](https://github.com/AshrithaSB)
> - **Tracing:** Deprecate the Jaeger exporter [#139739](https://github.com/grafana/grafana/pull/139739), [@hairyhenderson](https://github.com/hairyhenderson)
>
> ### Bug fixes
>
> - **(fix) Provisioning:** Original dashboard should not be overriden after save as copy [#139556](https://github.com/grafana/grafana/pull/139556), [@floriecai](https://github.com/floriecai)
> - **API server:** Fix frontend crash when a discovery version has no resources [#138984](https://github.com/grafana/grafana/pull/138984), [@Clarity-89](https://github.com/Clarity-89)
> - **Dashboard Import:** Fix importing v2 dashboards by Grafana.com ID [#137389](https://github.com/grafana/grafana/pull/137389), [@nicwestvold](https://github.com/nicwestvold)
> - **Dashboards:** Fix panic in v2 conversion for group by variables without a data source type [#137555](https://github.com/grafana/grafana/pull/137555), [@leventebalogh](https://github.com/leventebalogh)
> - **Expressions:** Set `X-Grafana-From-Expr` on data source requests [#136342](https://github.com/grafana/grafana/pull/136342), [@nicwestvold](https://github.com/nicwestvold)
> - **Expressions:** Skip empty data source queries that no expression uses [#136665](https://github.com/grafana/grafana/pull/136665), [@nicwestvold](https://github.com/nicwestvold)
> - **Graphite:** Resolve `#A` references in `interpolateVariablesInQueries` [#136024](https://github.com/grafana/grafana/pull/136024), [@nicwestvold](https://github.com/nicwestvold)
> - **Homepage:** Fix firing alerts failing to load for users in many teams [#138866](https://github.com/grafana/grafana/pull/138866), [@Clarity-89](https://github.com/Clarity-89)
> - **Provisioning:** Fix bulk delete and move of provisioned search results [#139712](https://github.com/grafana/grafana/pull/139712), [@Clarity-89](https://github.com/Clarity-89)
> - **SQL Expressions:** Interpolate each data source's queries together [#134874](https://github.com/grafana/grafana/pull/134874), [@nicwestvold](https://github.com/nicwestvold)
> - **SQL Expressions:** Keep every row from queries that return more than one frame type [#136380](https://github.com/grafana/grafana/pull/136380), [@nicwestvold](https://github.com/nicwestvold)
> - **SQL Expressions:** Return NULL from JSON functions, and isolate node panics [#136341](https://github.com/grafana/grafana/pull/136341), [@nicwestvold](https://github.com/nicwestvold)
> - **Scopes:** Fix removed scopes coming back on dashboards with scope-dependent variables [#135784](https://github.com/grafana/grafana/pull/135784), [@ericrshields](https://github.com/ericrshields)
> - **Unified search:** Fix empty results when all query words are under 3 chars [#137304](https://github.com/grafana/grafana/pull/137304), [@RafaelPaulovic](https://github.com/RafaelPaulovic)
>
> ### Breaking changes
>
> - **Annotations:** Drop deprecated alertId annotations query parameter and add support for alertUID [#135813](https://github.com/grafana/grafana/pull/135813), [@khalilhaji](https://github.com/khalilhaji)
>
> ### Plugin development fixes & changes
>
> - **Collapse:** Forward data attributes to the toggle button [#139035](https://github.com/grafana/grafana/pull/139035), [@ckbedwell](https://github.com/ckbedwell)
> - **Combobox:** Forward data attributes to the combobox input [#138991](https://github.com/grafana/grafana/pull/138991), [@ckbedwell](https://github.com/ckbedwell)
> - **ConfirmButton:** Forward data attributes to the trigger button [#138236](https://github.com/grafana/grafana/pull/138236), [@ckbedwell](https://github.com/ckbedwell)
> - **ConfirmModal:** Forward data attributes to the dialog element [#138992](https://github.com/grafana/grafana/pull/138992), [@ckbedwell](https://github.com/ckbedwell)
> - **Kinds:** Let app plugins add their kinds to the kind registry [#136375](https://github.com/grafana/grafana/pull/136375), [@amalavet](https://github.com/amalavet)
> - **Menu:** Forward data attributes on Menu.Item to the menuitem element [#138235](https://github.com/grafana/grafana/pull/138235), [@ckbedwell](https://github.com/ckbedwell)
>
> Upstream v13.3.3: https://github.com/grafana/grafana/releases/tag/v13.3.3
>
> [Download page](https://grafana.com/grafana/download/13.3.3)
> [What's new highlights](https://grafana.com/docs/grafana/latest/whatsnew/)
>
> ### Security
>
> - Security: Fix CVE-2026-111006
> - Security: Fix CVE-2026-88965
>
> ### Bug fixes
>
> - **Homepage:** Fix firing alerts failing to load for users in many teams [#139098](https://github.com/grafana/grafana/pull/139098), [@grafana-writer[bot]](https://github.com/grafana-writer[bot])

## 13.3.2

- Upgrading from upstream version 13.3.1-1 -> 13.3.2

> Upstream v13.3.2: https://github.com/grafana/grafana/releases/tag/v13.3.2
>
> [Download page](https://grafana.com/grafana/download/13.3.2)
> [What's new highlights](https://grafana.com/docs/grafana/latest/whatsnew/)
>
> ### Security
>
> - Security: Fix CVE-2026-107561
> - Security: Fix CVE-2026-88960
>
> ### Features and enhancements
>
> - **Provisioning:** Preserve existing folder identities when creating children [#137552](https://github.com/grafana/grafana/pull/137552), [@grafana-writer[bot]](https://github.com/grafana-writer[bot])

## 13.3.1-1

- First release: Grafana 13.3.1 with data under `/data/grafana`.
