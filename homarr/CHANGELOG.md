# Changelog

## 2.17.1

- Upgrading from upstream version 2.16.0 -> 2.17.1

> Upstream v2.17.1: https://github.com/homarr-labs/homarr/releases/tag/v2.17.1
>
> # Homarr v2.17.1: Fix widget placement across deck layouts
>
> Adding a widget no longer fails when it fits the selected deck layout but another layout is full.
>
> ## Fixed
>
> - **Card decks:** Widgets are added at the chosen position in the selected layout. Other layouts find space on the same card, growing non-scrollable decks vertically when needed. If the chosen cell is no longer free, the editor keeps the draft open instead of silently moving the widget. by @ajnart in [#7938](https://github.com/homarr-labs/homarr/pull/7938)
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.17.0...v2.17.1
>
> 1 older upstream releases omitted.

## 2.16.0

- Upgrading from upstream version 2.15.0 -> 2.16.0

> Upstream v2.16.0: https://github.com/homarr-labs/homarr/releases/tag/v2.16.0
>
> # Homarr v2.16.0: Custom Smart Home layouts and a Metric graph widget
>
> Build custom Smart Home layouts and graph integration metrics over time. Smart Home controls now show live camera streams, and the Dockhand integration adds container statistics and activity notifications.
>
> > [!TIP]
> > To enable writes on an existing read-only MCP connection, remove the connection in your MCP client and add it again, then choose **Read and write** when Homarr asks for consent.
>
> ## Highlights
>
> ### Custom Smart Home layouts
>
> Arrange device controls, readings, graphs, and cameras on custom cards in Smart Home controls. Use the drag-and-drop editor to move and resize cards and controls, or import a saved layout.
>
> <img src="https://github.com/user-attachments/assets/f7e48010-674b-4fe3-821a-34db00842c17" alt="Smart Home controls arranged in a custom layout" width="600">
>
> ### Metric graph widget
>
> Graph up to four statistics or smart home sensor readings over a range from 15 minutes to 24 hours. Plot them together or on separate cards, and move across the graph to see readings at a specific time.
>
> <img src="https://github.com/user-attachments/assets/7b91ac1d-c916-4766-9ccd-1dca33ef6706" alt="Metric graph widget displaying integration values over time" width="600">
>
> ### Live cameras and TV controls
>
> Watch live streams from supported Home Assistant and Homey cameras on your board. Supported Home Assistant media players gain power, mute, and input controls.
>
> <img src="https://github.com/user-attachments/assets/391dca90-ece8-4d1c-99e2-a30847c3e984" alt="Live camera tile in Smart Home controls" width="600">
>
> <img src="https://github.com/user-attachments/assets/b341399b-af91-4305-a766-5ca34e3a7d43" alt="Power, mute and HDMI input controls" width="600">
>
> ### Dockhand integration
>
> Connect Dockhand 1.0.25 or later to show container and stack counts in Statistics and recent container events in Notifications. The integration guide provides two Custom Widget definitions for container controls and image updates.
>
> ## New integrations and widgets
>
> <img src="https://github.com/homarr-labs/homarr/releases/download/v2.16.0/whats-new.png" alt="New in Homarr v2.16.0: the Dockhand integration and the Metric graph widget" width="600">
>
> | Icon | Name | What it does |
> | --- | --- | --- |
> | <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons@master/png/dockhand.png" alt="" width="24" height="24"> | Dockhand | Shows Docker container and stack statistics, available updates, and recent container events. |
> | <img src="https://cdn.jsdelivr.net/npm/@tabler/icons@3.44.0/icons/outline/chart-line.svg" alt="" width="24" height="24"> | Metric graph | Plots up to four statistics or smart home sensor readings over time. |
>
> ## New
>
> - **Smart Home layouts:** Build custom layouts with resizable cards and controls in a drag-and-drop editor. by @spkesDE in [#7683](https://github.com/homarr-labs/homarr/pull/7683)
> - **Metric graph:** Plot up to four integration values together or on separate cards. by @spkesDE in [#7685](https://github.com/homarr-labs/homarr/pull/7685)
> - **Live cameras:** Stream supported Home Assistant and Homey cameras while their tiles are visible. by @spkesDE in [#7680](https://github.com/homarr-labs/homarr/pull/7680)
> - **TV controls:** Turn supported Home Assistant media players on or off, mute them, and switch inputs. by @ajnart in [#7612](https://github.com/homarr-labs/homarr/pull/7612)
> - **Dockhand:** Show container statistics and activity on the board, with optional Custom Widgets for container controls and image updates. by @Nerdy-Technician in [#7706](https://github.com/homarr-labs/homarr/pull/7706)
> - **Device grouping:** Group a device’s controls and readings on one card or row in Smart Home controls. by @spkesDE in [#7678](https://github.com/homarr-labs/homarr/pull/7678)
>
> ## Improved
>
> - **App links:** Prefetched App links are visible and clickable as soon as the board first appears. by @liulei732 in [#7746](https://github.com/homarr-labs/homarr/pull/7746)
> - **Smart Home history:** Move across history graphs to see the timestamp and values for each line. by @spkesDE in [#7679](https://github.com/homarr-labs/homarr/pull/7679)
> - **Smart Home tiles:** Media controls adapt to narrow tiles, and the entity picker shows icons, devices, and rooms when available. by @spkesDE in [#7681](https://github.com/homarr-labs/homarr/pull/7681)
> - **Icon search:** Icon picker searches return results faster. by @ajnart in [#7702](https://github.com/homarr-labs/homarr/pull/7702)
> - **Board loading:** Large boards stay unresponsive for about half as long after they first appear. by @ajnart in [#7764](https://github.com/homarr-labs/homarr/pull/7764)
>
> ## Fixed
>
> - **MCP consent:** Compatible MCP clients can offer read and write access during consent. Read-only remains the default. by @ajnart in [#7759](https://github.com/homarr-labs/homarr/pull/7759)
> - **Assistant sessions:** The Assistant refreshes a near-expiry Workshop session before sending a request to the Homarr provider. If the session has expired, it prompts you to sign in again. by @ajnart in [#7767](https://github.com/homarr-labs/homarr/pull/7767)
> - **App deletion:** On SQLite, deleting an app linked to an integration now removes the app and keeps the integration. by @ajnart in [#7763](https://github.com/homarr-labs/homarr/pull/7763)
> - **Speedtest Tracker:** Latest Result and Recent Results use timezone-aware timestamps when available. by @ajnart in [#7760](https://github.com/homarr-labs/homarr/pull/7760)
> - **UniFi certificates:** The connection test identifies the endpoint with a certificate error so you can trust the correct certificate. by @ajnart in [#7761](https://github.com/homarr-labs/homarr/pull/7761)
> - **Smart Home precision:** Number controls preserve reported decimals, such as `0.25` with a step of `1`. by @ajnart in [#7790](https://github.com/homarr-labs/homarr/pull/7790)
> - **Editor dialogs:** Dialogs opened from the in-place widget editor, such as Add and Edit repository in the Releases widget, open centered. by @ajnart in [#7792](https://github.com/homarr-labs/homarr/pull/7792)
>
> <details><summary>All changes</summary>
>
> ### Improved
>
> - **Homarr provider model:** The Homarr provider now defaults to GPT-6.1 Terra with high reasoning. by @ajnart in [#7642](https://github.com/homarr-labs/homarr/pull/7642)
>
> ### Fixed
>
> - **Homarr provider:** Homarr provider requests no longer fail with "run out of shared credits" when shared OpenRouter credits are exhausted. by @ajnart in [#7765](https://github.com/homarr-labs/homarr/pull/7765)
> - **Assistant diagnostics:** Homarr provider logs identify whether a failed request hit an account credit limit or a key limit when that information is available. by @ajnart in [#7768](https://github.com/homarr-labs/homarr/pull/7768)
> - **Board tab focus:** Keyboard focus outlines stay visible at the edges of the tab strip. by @ajnart in [#7733](https://github.com/homarr-labs/homarr/pull/7733)
> - **Delete confirmation:** Inline delete buttons tell you to click again to confirm. by @ajnart in [#7762](https://github.com/homarr-labs/homarr/pull/7762)
> - **Disk health:** Health Monitoring only shows a disk health badge when the integration reports SMART status. by @ajnart in [#7732](https://github.com/homarr-labs/homarr/pull/7732)
> - **Network and monitor labels:** System resources charts use upload and download labels, and Uptime Kuma shows the correct monitor statuses in French. by @letchepare in [#7755](https://github.com/homarr-labs/homarr/pull/7755)
> - **Narrow resource charts:** System resources shortens chart titles to keep values visible on narrow tiles. by @letchepare in [#7772](https://github.com/homarr-labs/homarr/pull/7772)
> - **Installed web app:** The window chrome follows the light or dark color scheme. It updates without a reload when you switch schemes. by @anbreaker in [#7705](https://github.com/homarr-labs/homarr/pull/7705)
>
> </details>
>
> ## Thanks
>
> Thanks to first-time contributors @liulei732 in [#7746](https://github.com/homarr-labs/homarr/pull/7746), @letchepare in [#7755](https://github.com/homarr-labs/homarr/pull/7755), and @anbreaker in [#7705](https://github.com/homarr-labs/homarr/pull/7705).
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.15.0...v2.16.0

## 2.15.0

- Upgrading from upstream version 2.14.0 -> 2.15.0

> Upstream v2.15.0: https://github.com/homarr-labs/homarr/releases/tag/v2.15.0
>
> # Homarr v2.15.0 — Docker-linked apps and faster boards
>
> Link Docker containers to your dashboard apps, monitor pfSense and Youtarr, and edit boards more comfortably on a phone. Boards load less JavaScript up front, with editor code loaded when you need it.
>
> ## Highlights
>
> ### Docker controls on App widgets
>
> Administrators can link an app to a Docker container in App settings. Import an app from Docker to save the link automatically. App widgets inherit the saved link and still support per-widget overrides. Hover or focus the app to reveal the control and see the container’s state. If the container or Docker endpoint is unavailable, the app link still opens. [#7498](https://github.com/homarr-labs/homarr/pull/7498)
>
> <img src="https://github.com/user-attachments/assets/4a542327-2bfe-4701-8319-f66dd357f832" alt="Homarr dashboard showing a Docker control on the hovered app" width="600">
>
> ### pfSense and Youtarr integrations
>
> - **pfSense** joins Firewall Monitoring with version, CPU, memory usage and interface traffic. CPU usage is also available in Statistics. Set up the pfSense REST API v2 package and a read-only API key. [Setup guide](https://github.com/homarr-labs/homarr/blob/5c397fde92a5717ab0b69869b5a41e7316b08df7/apps/docs/docs/integrations/pfsense/index.mdx) · [#7621](https://github.com/homarr-labs/homarr/pull/7621)
> - **Youtarr** adds channel and video counts, storage usage, the last run’s downloads and failures, and Youtarr and yt-dlp versions to Statistics. Use Youtarr 1.94.0 or newer and a read-only status API key. [Setup guide](https://github.com/homarr-labs/homarr/blob/5c397fde92a5717ab0b69869b5a41e7316b08df7/apps/docs/docs/integrations/youtarr/index.mdx) · [#7665](https://github.com/homarr-labs/homarr/pull/7665)
>
> <img src="https://github.com/user-attachments/assets/30ab6220-0b1f-48e1-90bc-1d4f721f9ec5" alt="Firewall Monitoring showing pfSense version, CPU, memory and traffic" width="600">
>
> ### Lighter boards and smoother phone editing
>
> - Homarr prioritizes the active tab and visible side sections. Hovering or focusing another tab can warm up its widgets. Board editing, media and clipboard tools load on demand, with inline retry for failed editor downloads. Several management pages and widget previews also load less initial JavaScript. [#7653](https://github.com/homarr-labs/homarr/pull/7653) · [#7673](https://github.com/homarr-labs/homarr/pull/7673) · [#7701](https://github.com/homarr-labs/homarr/pull/7701)
> - On phones, dragging a widget in edit mode keeps its action menu closed. Container edit buttons fit in narrow layouts, and the setup checklist leaves edit controls tappable. [#7714](https://github.com/homarr-labs/homarr/pull/7714) · [#7715](https://github.com/homarr-labs/homarr/pull/7715) · [#7716](https://github.com/homarr-labs/homarr/pull/7716)
>
> ## More fixes
>
> - **Boards** — Private instance home boards expose **Make public** where applicable. Signed-in users get Homarr’s recovery page when their home board is missing or inaccessible, including behind proxies that replace 404 pages. The Add content button now has a tooltip. [#7659](https://github.com/homarr-labs/homarr/pull/7659) · [#7472](https://github.com/homarr-labs/homarr/pull/7472) · [#7712](https://github.com/homarr-labs/homarr/pull/7712)
> - **Releases, Sonarr and Plex** — The Releases widget centers the Docker import dialog and remembers which sections you opened in the current browser. Sonarr calendar details show the episode overview. Plex links open correctly in Plex-hosted Web and self-hosted instances. [#7713](https://github.com/homarr-labs/homarr/pull/7713) · [#7711](https://github.com/homarr-labs/homarr/pull/7711) · [#7669](https://github.com/homarr-labs/homarr/pull/7669)
> - **Assistant and Custom Widgets** — Assistant messages are easier to read inside the widget, and stream errors explain when shared credits run out. Editing an invalid Workshop source URL keeps the setup fields visible so you can fix it in place. [#7672](https://github.com/homarr-labs/homarr/pull/7672) · [#7699](https://github.com/homarr-labs/homarr/pull/7699) · [#7658](https://github.com/homarr-labs/homarr/pull/7658)
> - **Weather and air quality** — Open-Meteo city search and Air Quality requests time out even when the response body stalls. Logs include more context to help diagnose upstream failures. [#7677](https://github.com/homarr-labs/homarr/pull/7677)
> - **Sign-in information** — Users can see their SSO provider, subject, email and Homarr groups on their user page. Administrators can also view those details for other users. [#7420](https://github.com/homarr-labs/homarr/pull/7420)
>
> ## Upgrading
>
> The Docker-linked app migration runs automatically on first start with SQLite or PostgreSQL. Existing apps retain their settings and can be linked later. Back up your Homarr data before upgrading. [#7498](https://github.com/homarr-labs/homarr/pull/7498)
>
> For container installs, Homarr now avoids stale Nginx proxy temporary subdirectories after an upgrade. The bundled Bun runtime is updated to 1.4.5. [#7635](https://github.com/homarr-labs/homarr/pull/7635) · [#7698](https://github.com/homarr-labs/homarr/pull/7698) · [#7687](https://github.com/homarr-labs/homarr/pull/7687)
>
> **Full changelog** · [v2.14.0…v2.15.0](https://github.com/homarr-labs/homarr/compare/v2.14.0...v2.15.0)
>
> <details>
> <summary>Pull requests and contributor credits</summary>
>
> ### New
> * fix(app-widget): reveal Docker controls on hover and show container state by @ajnart in https://github.com/homarr-labs/homarr/pull/7498
> ### Fixed
> * fix(assistant): restore readable widget message text by @ajnart in https://github.com/homarr-labs/homarr/pull/7672
> * fix(boards): restore visibility control for private starter boards by @ajnart in https://github.com/homarr-labs/homarr/pull/7659
> * fix(nginx): avoid stale proxy temp buckets after upgrades by @ajnart in https://github.com/homarr-labs/homarr/pull/7635
> * fix(board): recover when the home board is unavailable by @ajnart in https://github.com/homarr-labs/homarr/pull/7472
> ### Other changes
> * perf(boards): prioritize active widgets and defer editor loading by @ajnart in https://github.com/homarr-labs/homarr/pull/7653
> * fix(custom-widgets): keep source setup visible while editing invalid URLs by @xfdzcoder in https://github.com/homarr-labs/homarr/pull/7658
> * feat(integrations): add Youtarr integration for the stats widget by @dialmaster in https://github.com/homarr-labs/homarr/pull/7665
> * feat(users): show SSO sign-in details on the user page by @BharathLakkoju in https://github.com/homarr-labs/homarr/pull/7420
> * fix(board): show a tooltip on the add content button by @ajnart in https://github.com/homarr-labs/homarr/pull/7712
> * fix(releases): remember Docker import sections and center the dialog by @ajnart in https://github.com/homarr-labs/homarr/pull/7713
> * fix(sonarr): show the episode overview in calendar details by @ajnart in https://github.com/homarr-labs/homarr/pull/7711
> * fix(board): keep item actions closed during phone touch drags by @ajnart in https://github.com/homarr-labs/homarr/pull/7714
> * fix(board): fit container edit buttons on phones by @ajnart in https://github.com/homarr-labs/homarr/pull/7715
> * fix(board): keep the setup checklist clear of phone edit controls by @ajnart in https://github.com/homarr-labs/homarr/pull/7716
> * fix(widgets): improve Open-Meteo timeout handling and logging by @ajnart in https://github.com/homarr-labs/homarr/pull/7677
> * fix(assistant): explain shared credits in stream errors by @ajnart in https://github.com/homarr-labs/homarr/pull/7699
> * fix(renovate): keep the catalog compiler API on TypeScript 6 by @ajnart in https://github.com/homarr-labs/homarr/pull/7700
> * refactor(boards): move grid engine to @homarr/boards/grid by @spkesDE in https://github.com/homarr-labs/homarr/pull/7682
> * perf: reduce management and widget preview startup JavaScript by @ajnart in https://github.com/homarr-labs/homarr/pull/7701
> * feat(integrations): add pfSense integration by @grregis in https://github.com/homarr-labs/homarr/pull/7621
> * fix(plex): build correct Plex Web links for hosted and self-hosted URLs by @manuel-rw in https://github.com/homarr-labs/homarr/pull/7669
> * perf(board): ship less JavaScript on board page load by @ajnart in https://github.com/homarr-labs/homarr/pull/7673
>
> ## New Contributors
> * @dialmaster made their first contribution in https://github.com/homarr-labs/homarr/pull/7665
> * @BharathLakkoju made their first contribution in https://github.com/homarr-labs/homarr/pull/7420
> * @grregis made their first contribution in https://github.com/homarr-labs/homarr/pull/7621
>
> </details>

## 2.14.0

- Upgrading from upstream version 2.13.1 -> 2.14.0

> Upstream v2.14.0: https://github.com/homarr-labs/homarr/releases/tag/v2.14.0
>
> # Homarr v2.14.0: Header widgets and shareable themes
>
> Put widgets and notifications in your header, share complete themes through Workshop, and connect a Homey Pro or Yuvomi instance. Boards finish loading while slow integrations fetch their data.
>
> > [!IMPORTANT]
> > If you self-host Workshop, back up its `pb_data` volume before upgrading Workshop. Wait until clients support themes before converting legacy CSS listings, and take a fresh backup before conversion. Reload any listing edits opened before the upgrade to pick up the new revision. [Workshop upgrade instructions](https://github.com/homarr-labs/homarr/blob/v2.14.0/apps/workshop/README.md#convert-legacy-css-listings)
> >
> > If you run Homarr from source, use Node.js 24.22.3 or later. The Docker image already bundles the security update. [#7604](https://github.com/homarr-labs/homarr/pull/7604)
>
> ## Highlights
>
> ### Widgets and notifications in the header
>
> Add personal Widget and Notifications controls to the header. Click a control to open its popover, or open it in board edit mode to configure the widget and popover size. Notifications now include Beszel alerts, dismissible Home Assistant notifications, and Uptime Kuma incidents and monitor status.
>
> <img src="https://github.com/user-attachments/assets/f203061a-d9f5-4541-a3c3-11abda6ee586" alt="Notifications from Beszel, Home Assistant, and Uptime Kuma in the header popover" width="600">
>
> ### Complete themes in Workshop
>
> Browse and publish complete themes through Workshop, or copy and paste a theme as JSON. Choose whether to apply an imported preset or custom CSS, then save to apply your changes. On desktop, the CSS editor sits beside the live board preview.
>
> <img src="https://github.com/user-attachments/assets/164e10de-6760-44f0-a052-6aaa227062f4" alt="Theme editor with Workshop and JSON controls and a CSS editor beside the live preview" width="600">
>
> ### Guided Custom Widget setup
>
> Connect an API and test a request in the guided editor, then use the response to build and preview your widget. Use Advanced mode for manual authoring, define typed widget options, and optionally share the result through Workshop.
>
> <img src="https://github.com/user-attachments/assets/54d16f74-79e4-4d59-8527-8130340f62ab" alt="Custom Widget creation with guided API sources, named requests, and the live preview panel" width="600">
>
> ### Containers that adapt to media activity
>
> A container can watch a Media Server widget and collapse or hide when nobody is watching. When a stream starts, it reappears and can shrink to fit its content. Media Server can also show playback details when only a few streams are active.
>
> <img src="https://github.com/user-attachments/assets/14ba0967-c8b4-4856-ab33-1fa018ad379d" alt="An idle media container is hidden and an active container shrinks to fit its stream" width="600">
>
> ## New integrations and widgets
>
> <img src="https://github.com/homarr-labs/homarr/releases/download/v2.14.0/whats-new.png" alt="Two new integrations in Homarr v2.14.0, Homey and Yuvomi" width="600">
>
> | Icon | Name | What it does |
> | --- | --- | --- |
> | <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons@master/svg/homey.svg" alt="" width="24" height="24"> | Homey Pro | Control devices, run flows, and show Homey Insights history and metrics in existing smart home widgets. |
> | <img src="https://cdn.jsdelivr.net/gh/selfhst/icons/svg/yuvomi.svg" alt="" width="24" height="24"> | Yuvomi | Show open tasks, high-priority tasks, and remaining shopping items in the Statistics widget. |
>
> <details><summary>Integration screenshots</summary>
>
> <img src="https://github.com/user-attachments/assets/97bff887-b993-4c8e-b7c7-1aa9a23f9c51" alt="Homey Pro powers device controls, entity state, flows, and statistics on a board" width="600">
>
> <img src="https://github.com/user-attachments/assets/0377104c-d824-48be-9d3c-917386f2b16f" alt="Yuvomi metrics in the Statistics widget and its editor" width="600">
>
> </details>
>
> ## New
>
> - **Header controls:** Open personal widget and notification popovers and receive alerts from Beszel, Home Assistant, and Uptime Kuma. by @ajnart in [#7608](https://github.com/homarr-labs/homarr/pull/7608)
> - **Workshop themes:** Browse, publish, and import complete themes and edit CSS alongside the live preview. by @ajnart in [#7645](https://github.com/homarr-labs/homarr/pull/7645)
> - **Custom Widgets:** Set up APIs with a guided editor, use typed options, and share widgets through Workshop. by @ajnart in [#7358](https://github.com/homarr-labs/homarr/pull/7358)
> - **Smart Containers:** Collapse or hide idle media containers, fit active content, and see more playback details. by @Bergasha in [#7394](https://github.com/homarr-labs/homarr/pull/7394)
> - **Homey Pro:** Connect Homey Pro to existing smart home widgets. Entity State and Execute Automation now offer searchable pickers for both Homey and Home Assistant. by @spkesDE in [#7646](https://github.com/homarr-labs/homarr/pull/7646)
> - **Yuvomi:** Track open tasks, high-priority tasks, and items to buy with the Statistics widget. by @ulsklyc in [#7493](https://github.com/homarr-labs/homarr/pull/7493)
> - **Download categories:** Set or clear categories for qBittorrent and Deluge, or labels for Transmission, from the Download Client widget. by @heathlarsen in [#7370](https://github.com/homarr-labs/homarr/pull/7370)
>
> ## Improved
>
> - **Widget refresh intervals:** Set how often Health Monitoring and System resources refresh under Advanced options. by @spkesDE in [#7599](https://github.com/homarr-labs/homarr/pull/7599)
> - **More polling widgets:** Set refresh intervals for System disks, Download Client, Media Server, Media Transcoding, DNS Hole, Firewall, and Docker containers. by @spkesDE in [#7631](https://github.com/homarr-labs/homarr/pull/7631)
> - **Board loading:** Home and named boards can finish loading while requests for live widget data run separately. by @ajnart in [#7651](https://github.com/homarr-labs/homarr/pull/7651)
> - **RSS publishers:** Show each article’s feed title in the widget and expanded view, with an option to hide it. by @Pieeeeeeeeeeeee in [#7576](https://github.com/homarr-labs/homarr/pull/7576)
> - **RSS appearance:** Set poster width and height and hide the blurred article background in the board view. by @Pieeeeeeeeeeeee in [#7622](https://github.com/homarr-labs/homarr/pull/7622)
>
> ## Fixed
>
> - **App editing:** Edit app settings again from the dashboard and keep drafts when switching between widget and app settings. by @ajnart in [#7643](https://github.com/homarr-labs/homarr/pull/7643)
> - **Item dialogs:** Repository and app creation dialogs open above the item editor, with usable dropdowns and keyboard focus. by @ajnart in [#7609](https://github.com/homarr-labs/homarr/pull/7609)
> - **Assistant board edits:** Keep enabled tools across chat continuations and edit individual widget options while preserving layouts and integration bindings. by @ajnart in [#7611](https://github.com/homarr-labs/homarr/pull/7611)
> - **RSS dates and descriptions:** Use publication dates to order Atom and YouTube entries and show YouTube video descriptions when provided. by @TbhVishal in [#7545](https://github.com/homarr-labs/homarr/pull/7545)
> - **Board saves and undo:** Keep edits and undo actions on their original board and enforce timeouts on supported integration requests. by @ajnart in [#7302](https://github.com/homarr-labs/homarr/pull/7302)
>
> <details><summary>All changes</summary>
>
> ### Improved
>
> - **Demo board:** Explore widgets on dedicated Home, Media, and Systems tabs with layouts for phones. by @ajnart in [#7577](https://github.com/homarr-labs/homarr/pull/7577)
> - **System resource charts:** Lightweight sparklines reduce rendering work on boards with many charts. by @spkesDE in [#7623](https://github.com/homarr-labs/homarr/pull/7623)
> - **Media Releases:** Long release lists render in batches as you scroll. by @spkesDE in [#7624](https://github.com/homarr-labs/homarr/pull/7624)
>
> ### Fixed
>
> - **Custom Widget diagnostics:** See clearer preview errors and confirm exactly which options or other definition elements will be removed before saving an update. by @ajnart in [#7413](https://github.com/homarr-labs/homarr/pull/7413)
> - **Homey devices:** Keep device status and controls available when a flow request fails, and show motion for covers that report it without a position. by @ajnart in [#7650](https://github.com/homarr-labs/homarr/pull/7650)
> - **Plex release links:** Open Plex Web without duplicate path segments and preserve reverse-proxy prefixes. by @ajnart in [#7613](https://github.com/homarr-labs/homarr/pull/7613)
> - **Release groups:** Remember manually expanded groups after a reload. by @ajnart in [#7570](https://github.com/homarr-labs/homarr/pull/7570)
> - **Chart alignment:** Align system resource charts when their groups have no scrollbar. by @spkesDE in [#7600](https://github.com/homarr-labs/homarr/pull/7600)
> - **Spanish Uptime Kuma status:** Label a down monitor “Caído.” by @bfs2021 in [#7625](https://github.com/homarr-labs/homarr/pull/7625)
> - **Bundled NGINX:** Update NGINX in the Docker image to 1.30.7 for upstream security fixes. by @AnalyticETH in [#7639](https://github.com/homarr-labs/homarr/pull/7639)
> - **Bundled Redis:** Update the Redis server and CLI in the Docker image to 8.8.4 for upstream security fixes. by @ajnart in [#7606](https://github.com/homarr-labs/homarr/pull/7606)
> - **Next.js security updates:** Update the application runtime to Next.js 16.4.6. by @ajnart in [#7640](https://github.com/homarr-labs/homarr/pull/7640)
> …

## 2.13.1

- Upgrading from upstream version 2.12.0-1 -> 2.13.1

> Upstream v2.13.1: https://github.com/homarr-labs/homarr/releases/tag/v2.13.1
>
> <!-- Release notes generated using configuration in .github/release.yml at d37c954601bae7e2bfbefdc91cd3ff52e716554b -->
>
> ## What's Changed
> ### Fixed
> * fix: restore production WebSocket connections by @ajnart in https://github.com/homarr-labs/homarr/pull/7589
> ### Other changes
> * chore(build): retain Linux bcrypt prebuilds by @ajnart in https://github.com/homarr-labs/homarr/pull/7574
> * fix(beszel): keep chart tooltips visible outside widgets by @ajnart in https://github.com/homarr-labs/homarr/pull/7587
> * fix: preserve board tab names and themed renaming by @ajnart in https://github.com/homarr-labs/homarr/pull/7583
> * fix(smart-home): keep thermostat controls inside narrow tiles by @ajnart in https://github.com/homarr-labs/homarr/pull/7579
> * fix(board): inherit canvas scale in item preview by @ajnart in https://github.com/homarr-labs/homarr/pull/7584
> * fix(assistant): retain provider error diagnostics by @ajnart in https://github.com/homarr-labs/homarr/pull/7585
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.13.0...v2.13.1

## 2.12.0-1

- Remove the empty `oidc_token_endpoint_auth_method` default, which failed the option schema and stopped the app from starting.

## 2.12.0

- Upgrading from upstream version 2.11.1-2 -> 2.12.0

> Upstream v2.12.0: https://github.com/homarr-labs/homarr/releases/tag/v2.12.0
>
> ## What's Changed
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7470
> * fix(deps): update tailwindcss monorepo to ^4.3.4 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7479
> * fix(docker): restore wget for existing health checks by @ajnart in https://github.com/homarr-labs/homarr/pull/7475
> * fix(docker): run nginx workers as www-data by @ajnart in https://github.com/homarr-labs/homarr/pull/7487
> * fix(releases): avoid URL limits for repository batches by @ajnart in https://github.com/homarr-labs/homarr/pull/7425
> * fix(auth): resolve namespaced OIDC claim names by @ajnart in https://github.com/homarr-labs/homarr/pull/7482
> * fix(pi-hole): reuse stored v6 session for custom widget requests by @Epoustouflant in https://github.com/homarr-labs/homarr/pull/7481
> * feat: salvage OMV TOTP, explicit container tracks, bookmark URLs and RSS fallback decoding by @ajnart in https://github.com/homarr-labs/homarr/pull/7462
> * docs(triage): record out-of-scope decisions by @ajnart in https://github.com/homarr-labs/homarr/pull/7489
> * ci(workshop): publish when dev moves without Workshop changes by @ajnart in https://github.com/homarr-labs/homarr/pull/7491
> * docs(triage): correct viewer identity rejection rationale by @ajnart in https://github.com/homarr-labs/homarr/pull/7492
> * fix(board): stop scrollbar resize loop by @ajnart in https://github.com/homarr-labs/homarr/pull/7485
> * fix(jackett): test indexers independently by @ajnart in https://github.com/homarr-labs/homarr/pull/7484
> * fix(frigate): report which authentication step failed by @ajnart in https://github.com/homarr-labs/homarr/pull/7486
> * chore(deps): update crowdin/github-action action to v3.5.1 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7476
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7466
> * fix(icons): prefer a curated icon match over a dropped url's own favicon by @mawcs in https://github.com/homarr-labs/homarr/pull/7392
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/7474
> * feat(coolify): redesign widget and retain status on project errors by @Rhiz3K in https://github.com/homarr-labs/homarr/pull/7463
> * feat(app-widget): start and stop a linked docker container from the tile by @junkerderprovinz in https://github.com/homarr-labs/homarr/pull/7428
> * chore(release): automatic release v2.12.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7495
>
> ## New Contributors
> * @Epoustouflant made their first contribution in https://github.com/homarr-labs/homarr/pull/7481
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.11.1...v2.12.0

## 2.11.1-2

- Document Pocket ID OIDC (requires `client_secret_post`, `BASE_URL`, scopes).
- Constrain `oidc_token_endpoint_auth_method` to Homarr’s supported values.

## 2.11.1-1

- Expose `BASE_URL` and `HOMARR_TRUSTED_PROXIES` for Traefik / TLS-terminated
  OIDC (public origin + trusted proxy CIDRs).
- Expose `AUTH_OIDC_ENABLE_DANGEROUS_CREDENTIALS_LINKING` for linking OIDC to
  an existing local credentials user by verified email.

## 2.11.1

- Fix build: install `jq` with `apt-get` — Homarr 2.11+ is Debian Trixie, not Alpine
- Upgrading from upstream version 2.10.1 -> 2.11.1

> Upstream v2.11.1: https://github.com/homarr-labs/homarr/releases/tag/v2.11.1
>
> ## What's Changed
> * fix(startup): create nginx runtime directory for native installs by @ajnart in https://github.com/homarr-labs/homarr/pull/7471
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.11.0...v2.11.1
>
> Upstream v2.11.0: https://github.com/homarr-labs/homarr/releases/tag/v2.11.0
>
> ## What's Changed
> * chore(deps): update dependency @assistant-ui/core to v0.3.32 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7423
> * chore(deps): update dependency assistant-cloud to v0.2.9 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7424
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7422
> * chore(deps): update node.js to v24.22.2 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7431
> * fix(ci): regenerate Crowdin PRs from dev by @ajnart in https://github.com/homarr-labs/homarr/pull/7430
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7433
> * i18n: monthly sync of the Chinese catalog (10 new keys) by @ApplesBear-X in https://github.com/homarr-labs/homarr/pull/7429
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7412
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7434
> * fix(deps): update dependency three to ^0.187.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7450
> * fix(deps): update module charm.land/bubbletea/v2 to v2.1.1 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7449
> * chore(deps): update dependency @types/three to ^0.187.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7453
> * fix(deps): update dependency swiper to ^14.4.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7454
> * fix(assistant): send the Workshop token after runtime options load by @ajnart in https://github.com/homarr-labs/homarr/pull/7457
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/7418
> * fix(board): show one discard dialog when leaving edit mode by @Anandumv in https://github.com/homarr-labs/homarr/pull/7426
> * feat(assistant): switch the Homarr model from GPT-6 Luna to GPT-6.1 Sol for smarter, less lazy and faster answers by @ajnart in https://github.com/homarr-labs/homarr/pull/7458
> * feat(integrations): add external URL field for widget links by @ajnart in https://github.com/homarr-labs/homarr/pull/7296
> * perf: apply 5 fixes to reduce RAM usage and optimize widget bundles by @ajnart in https://github.com/homarr-labs/homarr/pull/7160
> * chore(deps): update dependency node to v24.22.2 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7432
> * feat(docker): honor icon labels in the Docker widget by @ajnart in https://github.com/homarr-labs/homarr/pull/7459
> * fix(calendar): preserve iCal all-day dates across timezones by @ajnart in https://github.com/homarr-labs/homarr/pull/7460
> * feat(auth): share read-only access across API keys and MCP by @ajnart in https://github.com/homarr-labs/homarr/pull/7297
> * perf: streamline widget runtime, builds and shared UI by @ajnart in https://github.com/homarr-labs/homarr/pull/7217
> * chore(release): automatic release v2.11.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7465
>
> ## New Contributors
> * @Anandumv made their first contribution in https://github.com/homarr-labs/homarr/pull/7426
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.10.1...v2.11.0

## 2.10.1

- Upgrading from upstream version 2.9.1 -> 2.10.1

> Upstream v2.10.1: https://github.com/homarr-labs/homarr/releases/tag/v2.10.1
>
> ## What's Changed
> * chore: update contributors by @homarr-update-contributors[bot] in https://github.com/homarr-labs/homarr/pull/7415
> * fix(deps): update dependency @tabler/icons to ^3.50.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7417
> * chore(release): automatic release v2.10.1 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7419
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.10.0...v2.10.1
>
> Upstream v2.10.0: https://github.com/homarr-labs/homarr/releases/tag/v2.10.0
>
> ## What's Changed
> * chore(deps): update crowdin/github-action action to v3.5.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7373
> * fix(widgets): repair download resizing and table column options by @ajnart in https://github.com/homarr-labs/homarr/pull/7374
> * docs(triage): require value and compatibility decisions by @ajnart in https://github.com/homarr-labs/homarr/pull/7365
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7357
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7372
> * feat(branding): allow hiding authentication background marquee by @ajnart in https://github.com/homarr-labs/homarr/pull/7381
> * chore(security): audit and harden dependencies, images and CI by @ajnart in https://github.com/homarr-labs/homarr/pull/7343
> * feat(homebox): support API key authentication by @ajnart in https://github.com/homarr-labs/homarr/pull/7237
> * docs: note that board viewers can read placed integrations by @szw-dariusz in https://github.com/homarr-labs/homarr/pull/7371
> * feat: add release list controls and correct board preview colors by @ajnart in https://github.com/homarr-labs/homarr/pull/7383
> * fix(truenas): query completed reporting intervals by @ajnart in https://github.com/homarr-labs/homarr/pull/7386
> * chore(deps): update dependency assistant-cloud to v0.2.8 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7389
> * chore(deps): update dependency @assistant-ui/core to v0.3.31 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7388
> * fix(deps): update module github.com/pocketbase/pocketbase to v0.40.6 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7403
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7395
> * fix(deps): update dependency postcss to ^8.5.32 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7409
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7410
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/7254
> * chore(deps): pin dependencies by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7387
> * feat(wud): support personal API tokens by @xfdzcoder in https://github.com/homarr-labs/homarr/pull/7275
> * feat(beszel): add Fahrenheit option to System Grid and Table by @Octopus-98 in https://github.com/homarr-labs/homarr/pull/7399
> * feat(releases): persist section collapse state by @Octopus-98 in https://github.com/homarr-labs/homarr/pull/7401
> * fix(board): paint image background before video HEAD resolves by @Octopus-98 in https://github.com/homarr-labs/homarr/pull/7400
> * fix: target llama.cpp stats to displayed model by @ajnart in https://github.com/homarr-labs/homarr/pull/7150
> * fix(assistant): make availability controls clear and immediate by @ajnart in https://github.com/homarr-labs/homarr/pull/7282
> * perf(dashboard): retain loading gains without prepared pages by @ajnart in https://github.com/homarr-labs/homarr/pull/7406
> * fix(onboarding): align address review and skipped connections by @ajnart in https://github.com/homarr-labs/homarr/pull/7391
> * chore(release): automatic release v2.10.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7411
>
> ## New Contributors
> * @szw-dariusz made their first contribution in https://github.com/homarr-labs/homarr/pull/7371
> * @xfdzcoder made their first contribution in https://github.com/homarr-labs/homarr/pull/7275
> * @Octopus-98 made their first contribution in https://github.com/homarr-labs/homarr/pull/7399
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.9.1...v2.10.0

## 2.9.1

- Upgrading from upstream version 2.9.0 -> 2.9.1

> Upstream v2.9.1: https://github.com/homarr-labs/homarr/releases/tag/v2.9.1
>
> ## What's Changed
> * chore(deps): update dependency @assistant-ui/store to v0.3.22 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7360
> * chore(deps): update dependency @assistant-ui/core to v0.3.30 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7359
> * chore(deps): update dependency @assistant-ui/tap to v0.9.24 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7361
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7362
> * fix(board): restore saved container dimensions by @ajnart in https://github.com/homarr-labs/homarr/pull/7363
> * chore(release): automatic release v2.9.1 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7364
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.9.0...v2.9.1

## 2.9.0

- Upgrading from upstream version 2.8.2 -> 2.9.0

> Upstream v2.9.0: https://github.com/homarr-labs/homarr/releases/tag/v2.9.0
>
> ## What's Changed
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7289
> * fix(board): preserve square tiles inside categories by @ajnart in https://github.com/homarr-labs/homarr/pull/7265
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7277
> * feat(board): add apps by dropping a URL onto the board in edit mode by @mawcs in https://github.com/homarr-labs/homarr/pull/7210
> * feat(releases): fix registry and rate-limit errors and rebuild the widget by @ajnart in https://github.com/homarr-labs/homarr/pull/7270
> * chore(renovate): re-enable automatic dependency update PRs by @ajnart in https://github.com/homarr-labs/homarr/pull/7303
> * docs(agents): scope the triage disclaimer ban to contributors by @ajnart in https://github.com/homarr-labs/homarr/pull/7304
> * perf(manage): prefetch navigation and align primary actions by @ajnart in https://github.com/homarr-labs/homarr/pull/7301
> * ci(bots): only auto-merge Renovate PRs it marks for automerge by @ajnart in https://github.com/homarr-labs/homarr/pull/7342
> * chore(deps): update ghcr.io/muchobien/pocketbase docker tag to v0.40.6 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7322
> * chore(deps): update alpine docker tag to v3.24.3 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7306
> * fix(deps): update module charm.land/bubbletea/v2 to v2.1.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7332
> * chore(deps): update golang docker tag to v1.27.3 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7324
> * fix(deps): update dependency @tabler/icons to ^3.49.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7326
> * chore(deps): update docker/dockerfile docker tag to v1.28 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7320
> * chore(deps): update dependency @assistant-ui/tap to v0.9.23 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7309
> * chore(deps): update dependency playwright-core to ^1.64.1 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7318
> * fix(deps): update module github.com/pocketbase/pocketbase to v0.40.5 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7333
> * chore(deps): update docker/login-action action to v4.7.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7321
> * fix(deps): update dependency postcss to ^8.5.31 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7313
> * fix(deps): update dependency mysql2 to v3.24.6 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7327
> * chore(deps): update oven/bun docker tag to v1.4.4 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7312
> * chore(deps): update dependency assistant-cloud to v0.2.7 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7316
> * chore(deps): update dependency typescript-compiler-api to v6.0.3 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7311
> * fix(deps): update dependency tailwind-merge to ^3.7.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7329
> * chore(deps): update dependency react-is to ^19.3.1 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7319
> * chore(deps): update dependency @assistant-ui/store to v0.3.21 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7308
> * fix(integrations): declare http-cookie-agent dependency to unbreak dev image build by @ajnart in https://github.com/homarr-labs/homarr/pull/7345
> * chore(deps): update go module directive to v1.27.3 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7323
> * fix(deps): update module charm.land/lipgloss/v2 to v2.0.6 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7314
> * fix(deps): update dependency three to ^0.186.1 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7330
> * fix(deps): update tailwindcss monorepo to ^4.3.3 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7315
> * fix(deps): update module charm.land/bubbles/v2 to v2.2.1 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7331
> * fix(deps): update dependency swiper to ^14.3.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7328
> * fix(truenas): normalize legacy memory and reporting columns by @ajnart in https://github.com/homarr-labs/homarr/pull/7298
> * chore(deps): update actions/cache action to v6 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7334
> * chore(deps): update actions/github-script action to v9 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7335
> * chore(deps): update actions/setup-node action to v7 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7336
> * chore(deps): update crowdin/github-action action to v3 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7337
> * chore(deps): update endbug/add-and-commit action to v11 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7340
> * chore(deps): update dependency bun to v1.4.4 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7310
> * fix(deps): update dependency @base-ui/react to ^1.9.0 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7325
> * fix(bookmarks): show vertical hostnames when rows fit by @ajnart in https://github.com/homarr-labs/homarr/pull/7291
> * fix(downloads): filter Transmission and Deluge before limiting by @ajnart in https://github.com/homarr-labs/homarr/pull/7292
> * fix(header): add consistent account and board action feedback by @ajnart in https://github.com/homarr-labs/homarr/pull/7293
> * fix(board): isolate dropped icons and preserve editable drops by @ajnart in https://github.com/homarr-labs/homarr/pull/7300
> * fix(custom-widgets): exclude cache hits from query budgets by @ajnart in https://github.com/homarr-labs/homarr/pull/7305
> * feat(media): support mp4 and webm board backgrounds by @AmalkrishnaAS in https://github.com/homarr-labs/homarr/pull/7299
> * chore(deps): update dependency esbuild to ^0.28.2 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7317
> * chore(deps): update dependency ubuntu to v26 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7339
> * feat(assistant): modernize assistant-ui and preserve conversation state by @ajnart in https://github.com/homarr-labs/homarr/pull/7346
> * feat(custom-widgets): support multiple encrypted headers by @ajnart in https://github.com/homarr-labs/homarr/pull/7241
> * feat(app): add opening modes and URL format help by @DooSys in https://github.com/homarr-labs/homarr/pull/7196
> * fix(custom-widgets): use trusted certificates for HTTP sources by @ajnart in https://github.com/homarr-labs/homarr/pull/7349
> * fix(boards): validate item layout bounds and repair invalid layouts in the editor by @ajnart in https://github.com/homarr-labs/homarr/pull/7351
> * feat(releases): sync viewed versions across devices by @ajnart in https://github.com/homarr-labs/homarr/pull/7295
> * chore(release): automatic release v2.9.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7356
>
> ## New Contributors
> * @mawcs made their first contribution in https://github.com/homarr-labs/homarr/pull/7210
> * @AmalkrishnaAS made their first contribution in https://github.com/homarr-labs/homarr/pull/7299
> * @DooSys made their first contribution in https://github.com/homarr-labs/homarr/pull/7196
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.8.2...v2.9.0

## 2.8.2

- Upgrading from upstream version 2.8.0 -> 2.8.2

> Upstream v2.8.2: https://github.com/homarr-labs/homarr/releases/tag/v2.8.2
>
> ## What's Changed
> * docs(agents): require browser before/after evidence for AI PRs and restrict triage skill to maintainers by @ajnart in https://github.com/homarr-labs/homarr/pull/7283
> * fix(tdarr): refresh media transcoding data automatically by @Riccardo-Vecchi in https://github.com/homarr-labs/homarr/pull/7278
> * fix(calendar): restore compact calendar font sizing by @ajnart in https://github.com/homarr-labs/homarr/pull/7284
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7279
> * chore(release): automatic release v2.8.2 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7288
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.8.1...v2.8.2
>
> Upstream v2.8.1: https://github.com/homarr-labs/homarr/releases/tag/v2.8.1
>
> ## What's Changed
> * fix(deps): patch Next.js security vulnerabilities by @ajnart in https://github.com/homarr-labs/homarr/pull/7280
> * chore(release): automatic release v2.8.1 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7281
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.8.0...v2.8.1

## 2.8.0

- Upgrading from upstream version 2.7.0 -> 2.8.0

> Upstream v2.8.0: https://github.com/homarr-labs/homarr/releases/tag/v2.8.0
>
> ## What's Changed
> * feat(ci): sync triage replies with GitHub Projects by @ajnart in https://github.com/homarr-labs/homarr/pull/7249
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7251
> * i18n(cn): complete the Simplified Chinese catalog (266 missing keys) by @ApplesBear-X in https://github.com/homarr-labs/homarr/pull/7252
> * fix: remove custom widget network filtering by @ajnart in https://github.com/homarr-labs/homarr/pull/7120
> * chore(deps): update node.js to v24.22.1 [security] by @RedwindA in https://github.com/homarr-labs/homarr/pull/7267
> * chore(deps): update oven/bun docker tag to v1.4.3 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7269
> * chore(deps): update dependency bun to v1.4.3 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7268
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7259
> * fix(coolify): use linked app URL for widget links by @darbyjack in https://github.com/homarr-labs/homarr/pull/7261
> * feat(jellyfin): show series name on episode release tiles by @darbyjack in https://github.com/homarr-labs/homarr/pull/7260
> * feat(uptime-kuma): add summary-only mode and per-widget status pages by @ajnart in https://github.com/homarr-labs/homarr/pull/7264
> * docs(agents): add Homarr triage skill by @ajnart in https://github.com/homarr-labs/homarr/pull/7263
> * fix(calendar): make view a widget option only and use hover for details by @ajnart in https://github.com/homarr-labs/homarr/pull/7266
> * chore(release): automatic release v2.8.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7276
>
> ## New Contributors
> * @ApplesBear-X made their first contribution in https://github.com/homarr-labs/homarr/pull/7252
> * @RedwindA made their first contribution in https://github.com/homarr-labs/homarr/pull/7267
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.7.0...v2.8.0

## 2.7.0

- Upgrading from upstream version 2.6.0 -> 2.7.0

> Upstream v2.7.0: https://github.com/homarr-labs/homarr/releases/tag/v2.7.0
>
> ## What's Changed
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7204
> * docs: clarify request limits, Kuma API checks, and JSX icons by @ajnart in https://github.com/homarr-labs/homarr/pull/7205
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/7203
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7173
> * chore: update contributors by @homarr-update-contributors[bot] in https://github.com/homarr-labs/homarr/pull/7208
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7212
> * feat(calendar): add saved calendar view switching by @ajnart in https://github.com/homarr-labs/homarr/pull/7125
> * fix: restore DNS behavior from 2.0.0 by @ajnart in https://github.com/homarr-labs/homarr/pull/7207
> * fix(auth): support anonymous LDAP service binds by @ajnart in https://github.com/homarr-labs/homarr/pull/7175
> * fix(downloads): select qBittorrent jobs before display limit by @ajnart in https://github.com/homarr-labs/homarr/pull/7107
> * fix(media-server): let page scrolling pass through the streams widget by @Bergasha in https://github.com/homarr-labs/homarr/pull/7227
> * docs(env): document ENABLE_DOCKER and ENABLE_KUBERNETES by @pcbeingused333 in https://github.com/homarr-labs/homarr/pull/7221
> * fix(ui): preserve profile theme selection by @ajnart in https://github.com/homarr-labs/homarr/pull/7218
> * fix(docker): retain configured columns and compact table widths by @ajnart in https://github.com/homarr-labs/homarr/pull/7101
> * docs(env): clarify Docker demo exception by @ajnart in https://github.com/homarr-labs/homarr/pull/7230
> * ci: pin the third-party actions, branch-scope the image caches and drop the checkout token where nothing pushes by @Totara-thib in https://github.com/homarr-labs/homarr/pull/7072
> * feat(integrations): add sportarr by @Sportarr in https://github.com/homarr-labs/homarr/pull/6518
> * chore: update integrations list readme by @homarr-update-contributors[bot] in https://github.com/homarr-labs/homarr/pull/7234
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7222
> * fix(board): preserve collapsed container order by @ajnart in https://github.com/homarr-labs/homarr/pull/7200
> * fix(board): clip collapsed container overflow by @ajnart in https://github.com/homarr-labs/homarr/pull/7232
> * fix(apps): remove app URL validation by @ajnart in https://github.com/homarr-labs/homarr/pull/7238
> * fix(synology): submit login parameters in form body by @ajnart in https://github.com/homarr-labs/homarr/pull/7229
> * fix(releases): avoid long provider loading delays by @ajnart in https://github.com/homarr-labs/homarr/pull/7193
> * fix(beszel): align usage color thresholds with upstream by @ajnart in https://github.com/homarr-labs/homarr/pull/7244
> * feat(auth): log client IP on failed logins by @TameTheGame in https://github.com/homarr-labs/homarr/pull/7242
> * feat(media-server): redesign the session details popup by @Bergasha in https://github.com/homarr-labs/homarr/pull/7228
> * fix(integrations): make Emby RunTimeTicks optional for media releases by @pcbeingused333 in https://github.com/homarr-labs/homarr/pull/7220
> * fix(widgets): keep docker rows visible on wide cards by @ZikriBen in https://github.com/homarr-labs/homarr/pull/7168
> * feat(app-form): suggest the icon of the app website in the image picker by @junkerderprovinz in https://github.com/homarr-labs/homarr/pull/6562
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7246
> * fix(security): harden session payload, integration grants, integration test, releases and RSS by @ajnart in https://github.com/homarr-labs/homarr/pull/7243
> * feat(uptime-kuma): rework integration and widget around status page heartbeats by @ajnart in https://github.com/homarr-labs/homarr/pull/7213
> * feat(integrations): add Thingport integration and widgets by @TautvydasDerzinskas in https://github.com/homarr-labs/homarr/pull/7223
> * feat(releases): hide Docker suggestions per item by @ajnart in https://github.com/homarr-labs/homarr/pull/7239
> * chore: update integrations list readme by @homarr-update-contributors[bot] in https://github.com/homarr-labs/homarr/pull/7248
> * fix(wazuh): consolidate views and indexer certificate handling by @Nerdy-Technician in https://github.com/homarr-labs/homarr/pull/7211
> * chore(release): automatic release v2.7.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7250
>
> ## New Contributors
> * @pcbeingused333 made their first contribution in https://github.com/homarr-labs/homarr/pull/7221
> * @Totara-thib made their first contribution in https://github.com/homarr-labs/homarr/pull/7072
> * @Sportarr made their first contribution in https://github.com/homarr-labs/homarr/pull/6518
> * @TameTheGame made their first contribution in https://github.com/homarr-labs/homarr/pull/7242
> * @TautvydasDerzinskas made their first contribution in https://github.com/homarr-labs/homarr/pull/7223
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.6.0...v2.7.0

## 2.6.0

- Upgrading from upstream version 2.5.2 -> 2.6.0

> Upstream v2.6.0: https://github.com/homarr-labs/homarr/releases/tag/v2.6.0
>
> ## What's Changed
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7169
> * feat(releases): show running versions from linked integrations by @hasier in https://github.com/homarr-labs/homarr/pull/7149
> * ci: don't fail integration list workflow when readme is unchanged by @ajnart in https://github.com/homarr-labs/homarr/pull/7171
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7179
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7190
> * revert: restore previous ping behavior by @ajnart in https://github.com/homarr-labs/homarr/pull/7189
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/7184
> * fix(prowlarr): use POST to test all indexers by @bmarden in https://github.com/homarr-labs/homarr/pull/7183
> * fix(custom-widgets): support all Tabler icons with local SVG sprites by @ajnart in https://github.com/homarr-labs/homarr/pull/7198
> * fix(board): keep widget UI density consistent by @ajnart in https://github.com/homarr-labs/homarr/pull/7192
> * fix(board): avoid extra scrolling on short boards by @ajnart in https://github.com/homarr-labs/homarr/pull/7199
> * perf(dashboard): prioritize cached startup and parallel refreshes by @ajnart in https://github.com/homarr-labs/homarr/pull/7176
> * fix: group recent Jellyfin episode batches by series by @ajnart in https://github.com/homarr-labs/homarr/pull/7103
> * chore(release): automatic release v2.6.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7201
>
> ## New Contributors
> * @hasier made their first contribution in https://github.com/homarr-labs/homarr/pull/7149
> * @bmarden made their first contribution in https://github.com/homarr-labs/homarr/pull/7183
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.5.2...v2.6.0

## 2.5.2

- Upgrading from upstream version 2.4.1 -> 2.5.2

> Upstream v2.5.2: https://github.com/homarr-labs/homarr/releases/tag/v2.5.2
>
> ## What's Changed
> * fix: preserve widget backgrounds in Beszel charts by @ajnart in https://github.com/homarr-labs/homarr/pull/7172
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.5.1...v2.5.2
>
> Upstream v2.5.1: https://github.com/homarr-labs/homarr/releases/tag/v2.5.1
>
> ## What's Changed
> * fix: protect integration credentials and DNS summaries by @ajnart in https://github.com/homarr-labs/homarr/pull/7170
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.5.0...v2.5.1
>
> Upstream v2.5.0: https://github.com/homarr-labs/homarr/releases/tag/v2.5.0
>
> ## What's Changed
> * fix: fit Beszel Y-axis labels by @ajnart in https://github.com/homarr-labs/homarr/pull/7137
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7144
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7119
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/7124
> * fix(release): generate changelogs with GitHub release notes by @ajnart in https://github.com/homarr-labs/homarr/pull/7121
> * fix: unify collapsible container headers and spacing by @ajnart in https://github.com/homarr-labs/homarr/pull/7153
> * perf: apply 57 performance and accessibility improvements across dashboards and services by @ajnart in https://github.com/homarr-labs/homarr/pull/7154
> * fix(ci): speed up checks and fix Workshop publication by @ajnart in https://github.com/homarr-labs/homarr/pull/7138
> * fix: match native Beszel chart colors and hover points by @ajnart in https://github.com/homarr-labs/homarr/pull/7159
> * docs(brand): add Homarr share images and their generator by @ajnart in https://github.com/homarr-labs/homarr/pull/7158
> * fix: honor container border color by @ajnart in https://github.com/homarr-labs/homarr/pull/7151
> * feat: allow health widget tab order by @ajnart in https://github.com/homarr-labs/homarr/pull/7152
> * fix(auth): synchronize singleton OIDC group claims by @Riccardo-Vecchi in https://github.com/homarr-labs/homarr/pull/7089
> * fix: enable assistant by default and preserve onboarding state by @ajnart in https://github.com/homarr-labs/homarr/pull/7135
> * feat(releases): use compact localized release ages by @ajnart in https://github.com/homarr-labs/homarr/pull/7155
> * fix: reveal resize grips on item hover and focus by @ajnart in https://github.com/homarr-labs/homarr/pull/7157
> * perf(plex): index proxied release images by @Riccardo-Vecchi in https://github.com/homarr-labs/homarr/pull/7100
> * fix(ping): treat every HTTP response as reachable by @ajnart in https://github.com/homarr-labs/homarr/pull/7133
> * chore(audit): security, runtime, widget and maintenance bundle by @ajnart in https://github.com/homarr-labs/homarr/pull/7146
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7162
> * chore(release): prepare v2.5.0 by @ajnart in https://github.com/homarr-labs/homarr/pull/7167
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.4.1...v2.5.0

## 2.4.1

- Upgrading from upstream version 2.4.0 -> 2.4.1

> Upstream v2.4.1: https://github.com/homarr-labs/homarr/releases/tag/v2.4.1
>
> ## Fixes
>
> - Restore widget and app alignment after the v2.4.0 regression. An invisible widget control occupied 22px of layout space, causing widgets to shift down and overlap adjacent apps. [#7130](https://github.com/homarr-labs/homarr/pull/7130)
> - Recognize revert-only hotfixes as patch releases. [#7131](https://github.com/homarr-labs/homarr/pull/7131)
>
> The board snapshot debugging feature introduced in #7112 is temporarily removed while it is reworked. Saved dashboard layouts do not need to be changed.
>
> [Full changelog](https://github.com/homarr-labs/homarr/compare/v2.4.0...v2.4.1)

## 2.4.0

- Upgrading from upstream version 2.3.0 -> 2.4.0

> Upstream v2.4.0: https://github.com/homarr-labs/homarr/releases/tag/v2.4.0
>
> ## [2.4.0](https://github.com/homarr-labs/homarr/compare/v2.3.0...v2.4.0) (2026-10-09)
>
> ## What's Changed
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7091
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7084
> * fix(release): restore glibc SQLite bindings in Debian archives by @ajnart in https://github.com/homarr-labs/homarr/pull/7098
> * fix(aria2): remove active and queued download jobs correctly by @Riccardo-Vecchi in https://github.com/homarr-labs/homarr/pull/7088
> * fix(stocks): prevent compact quote overlap by @ajnart in https://github.com/homarr-labs/homarr/pull/7079
> * fix: collapse mobile management navigation after link selection by @ajnart in https://github.com/homarr-labs/homarr/pull/7102
> * perf(downloads): bound Transmission and Deluge item mapping by @Riccardo-Vecchi in https://github.com/homarr-labs/homarr/pull/7095
> * Revert "fix(onboarding): return to welcome before administrator creation" by @ajnart in https://github.com/homarr-labs/homarr/pull/7111
> * chore(deps): update alpine docker tag to v3.24.2 by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7114
> * feat: add Docker name filter matching controls by @ajnart in https://github.com/homarr-labs/homarr/pull/7105
> * fix(health-monitoring): remember cluster accordion choices by @ajnart in https://github.com/homarr-labs/homarr/pull/7104
> * feat: group bookmarks and streamline app creation by @ajnart in https://github.com/homarr-labs/homarr/pull/7080
> * feat: add board snapshot playground by @ajnart in https://github.com/homarr-labs/homarr/pull/7112
> * perf(request-handler): reduce cache expiry work by @darbyjack in https://github.com/homarr-labs/homarr/pull/7108
> * perf(media): revalidate uploaded images with ETags by @darbyjack in https://github.com/homarr-labs/homarr/pull/7116
> * perf(ical): index recurrence exceptions by UID by @Riccardo-Vecchi in https://github.com/homarr-labs/homarr/pull/7090
> * chore(release): automatic release v2.4.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7118
>
> ## New Contributors
> * @Riccardo-Vecchi made their first contribution in https://github.com/homarr-labs/homarr/pull/7088
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.3.0...v2.4.0

## 2.3.0

- Upgrading from upstream version 2.2.0 -> 2.3.0

> Upstream v2.3.0: https://github.com/homarr-labs/homarr/releases/tag/v2.3.0
>
> ## [2.3.0](https://github.com/homarr-labs/homarr/compare/v2.2.0...v2.3.0) (2026-10-07)
>
> ## What's Changed
> * fix(lang): restore English UK labels corrupted by Crowdin by @ajnart in https://github.com/homarr-labs/homarr/pull/7050
> * fix: avoid Pi-hole discovery authentication failures by @ajnart in https://github.com/homarr-labs/homarr/pull/7032
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/7049
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/7046
> * fix: allow unlimited sidebar content while editing by @ajnart in https://github.com/homarr-labs/homarr/pull/7061
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7044
> * fix: return dashboard settings header to current board by @ajnart in https://github.com/homarr-labs/homarr/pull/7059
> * fix(dns-hole-summary): restore colors and fit compact cards by @ajnart in https://github.com/homarr-labs/homarr/pull/7045
> * fix(db): explain unsupported MySQL upgrade options by @ajnart in https://github.com/homarr-labs/homarr/pull/7063
> * fix: keep dashboard CSS out of board settings by @ajnart in https://github.com/homarr-labs/homarr/pull/7066
> * fix: collapse Beszel controls on touch screens by @ajnart in https://github.com/homarr-labs/homarr/pull/7065
> * fix(widgets): allow narrow Docker and downloads tables to scroll by @ajnart in https://github.com/homarr-labs/homarr/pull/7067
> * fix(boards): reduce phone outer gutters by @ajnart in https://github.com/homarr-labs/homarr/pull/7070
> * chore(deps): update dependency shell-quote@<1.8.5 to v1.11.0 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/7071
> * feat(api): expose existing dashboard controls by @rfdrew in https://github.com/homarr-labs/homarr/pull/6546
> * fix: avoid stretching Beszel charts while rows overflow by @ajnart in https://github.com/homarr-labs/homarr/pull/7074
> * chore: use Bun package management and Turbo remote caching by @ajnart in https://github.com/homarr-labs/homarr/pull/6978
> * fix(board): separate nested container headers by @ajnart in https://github.com/homarr-labs/homarr/pull/7060
> * fix(widgets): restore readable summary text and icons by @ajnart in https://github.com/homarr-labs/homarr/pull/7068
> * fix(docs): simplify integration secrets styling by @ajnart in https://github.com/homarr-labs/homarr/pull/7076
> * feat(rss-feed): add configurable description max length by @ZikriBen in https://github.com/homarr-labs/homarr/pull/7051
> * chore(release): automatic release v2.3.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7077
> * chore(release): automatic release v2.3.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7082
>
> ## New Contributors
> * @rfdrew made their first contribution in https://github.com/homarr-labs/homarr/pull/6546
> * @ZikriBen made their first contribution in https://github.com/homarr-labs/homarr/pull/7051
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.2.0...v2.3.0

## 2.2.0

- Upgrading from upstream version 2.1.2 -> 2.2.0

> Upstream v2.2.0: https://github.com/homarr-labs/homarr/releases/tag/v2.2.0
>
> ## [2.2.0](https://github.com/homarr-labs/homarr/compare/v2.1.2...v2.2.0) (2026-10-05)
>
> ## What's Changed
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/7039
> * feat: add create-only root certificate API by @ajnart in https://github.com/homarr-labs/homarr/pull/7033
> * fix(demo): stop seeded widget background polling by @ajnart in https://github.com/homarr-labs/homarr/pull/6980
> * feat(sabnzbd): add archived history options to the Downloads widget by @Sobe1ac in https://github.com/homarr-labs/homarr/pull/6515
> * chore(lang): updated translations from crowdin by @homarr-crowdin[bot] in https://github.com/homarr-labs/homarr/pull/6986
> * feat: support Unraid storage pools by @ajnart in https://github.com/homarr-labs/homarr/pull/7038
> * feat(widgets): add GPU metrics to Beszel system stats by @SmilingJoe in https://github.com/homarr-labs/homarr/pull/6645
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/7028
> * fix: report GitHub icon indexing failures clearly by @ajnart in https://github.com/homarr-labs/homarr/pull/7008
> * chore(release): automatic release v2.2.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7043
>
> ## New Contributors
> * @Sobe1ac made their first contribution in https://github.com/homarr-labs/homarr/pull/6515
> * @SmilingJoe made their first contribution in https://github.com/homarr-labs/homarr/pull/6645
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.1.2...v2.2.0

## 2.1.2

- Upgrading from upstream version 2.1.1 -> 2.1.2

All notable changes to the Homarr app are documented here.
The version tracks the upstream Homarr release it is built from
(with a `-N` suffix for app-only revisions between upstream releases).

## 2.1.1

- Upgrading from upstream version 1.77.2 -> 2.1.1

> Upstream v2.1.1: https://github.com/homarr-labs/homarr/releases/tag/v2.1.1
>
> ## [2.1.1](https://github.com/homarr-labs/homarr/compare/v2.1.0...v2.1.1) (2026-10-03)
>
> Upstream v2.1.0: https://github.com/homarr-labs/homarr/releases/tag/v2.1.0
>
> ## [2.1.0](https://github.com/homarr-labs/homarr/compare/v2.0.0...v2.1.0) (2026-10-03)
>
> ## What's Changed
> * chore: update contributors by @homarr-update-contributors[bot] in https://github.com/homarr-labs/homarr/pull/6911
> * chore(deps): update dependency brace-expansion@>=4.0.0 <5.0.9 to v5.0.12 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6958
> * fix(deps): update dependency mysql2 to v3.23.1 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6965
> * chore(deps): update dependency fast-uri@>=3.0.0 <3.1.6 to v3.1.8 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6959
> * chore(deps): update dependency axios@>=1.0.0 <1.18.1 to v1.20.0 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6962
> * chore(deps): update dependency ip-address@<10.3.1 to v10.7.1 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6964
> * chore(deps): update dependency @grpc/grpc-js@<1.12.7 to v1.13.6 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6961
> * fix: restore app icon sizing on scaled boards by @ajnart in https://github.com/homarr-labs/homarr/pull/6972
> * docs(helm): update chart installation page by @homarr-charts-docs-sync[bot] in https://github.com/homarr-labs/homarr/pull/6970
> * chore: update bug report template by @homarr-releases[bot] in https://github.com/homarr-labs/homarr/pull/6957
> * chore(deps): update dependency brace-expansion@>=2.0.0 <2.1.4 to v2.1.7 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6967
> * chore(deps): update dependency next to v16.3.6 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6960
> * chore(deps): update dependency brace-expansion@>=1.0.0 <1.1.18 to v1.1.21 [security] by @homarr-renovate[bot] in https://github.com/homarr-labs/homarr/pull/6966
> * docs(readme): fix installation links and sync integrations by @ajnart in https://github.com/homarr-labs/homarr/pull/6996
> * fix: use native DNS resolution by default for Docker services by @ajnart in https://github.com/homarr-labs/homarr/pull/6997
> * chore: trim supporting files from Docker DNS fix by @ajnart in https://github.com/homarr-labs/homarr/pull/7011
> * feat(api): test connections using stored integration credentials by @ajnart in https://github.com/homarr-labs/homarr/pull/7014
> * fix: classify Plex music releases correctly by @ajnart in https://github.com/homarr-labs/homarr/pull/6977
> * fix(board): restore layouts after column changes by @ajnart in https://github.com/homarr-labs/homarr/pull/6979
> * fix(integrations): accept persisted IDs when updating by @ajnart in https://github.com/homarr-labs/homarr/pull/6985
> * docs(migration): explain backups and board scaling by @ajnart in https://github.com/homarr-labs/homarr/pull/6991
> * fix(board): persist setup checklist dismissal by @ajnart in https://github.com/homarr-labs/homarr/pull/6992
> * fix: include Jellyfin releases across mixed libraries by @ajnart in https://github.com/homarr-labs/homarr/pull/6998
> * fix(board): make container headers fully clickable by @ajnart in https://github.com/homarr-labs/homarr/pull/7006
> * fix(onboarding): return to welcome before administrator creation by @ajnart in https://github.com/homarr-labs/homarr/pull/7012
> * fix(unifi): count active remote VPN sessions by @ajnart in https://github.com/homarr-labs/homarr/pull/7013
> * fix(docker): resolve Homepage Dashboard Icons keys by @ajnart in https://github.com/homarr-labs/homarr/pull/7004
> * docs: require agent docs and tests only when user-critical by @ajnart in https://github.com/homarr-labs/homarr/pull/7021
> * fix(integrations): authenticate Frigate stats and HTTP requests by @ajnart in https://github.com/homarr-labs/homarr/pull/7019
> * chore(release): automatic release v2.1.0 by @github-actions[bot] in https://github.com/homarr-labs/homarr/pull/7026
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v2.0.0...v2.1.0
>
> Upstream v2.0.0: https://github.com/homarr-labs/homarr/releases/tag/v2.0.0
>
> ## [2.0.0](https://github.com/homarr-labs/homarr/compare/v1.77.2...v2.0.0) (2026-10-02)
>
>
> <img width="1920" height="1080" alt="file-501fe61d3e0c510fc079deed55ed606e" src="https://github.com/user-attachments/assets/7caedb7f-f782-4e39-8d04-5a2a353f106f" />
>
> # We just shipped Homarr 2.0.0, the biggest homarr update ever
> # The big two: Custom Widgets and Workshop
>
> Custom Widgets v2 lets you build almost any widgets. Build it with JSX, define the options it has and add it to your instance. Write them yourself, or describe what you want and generate it. Custom widgets can re-use existing integrations without the need to enter credentials or support any API endpoint.
>
> Workshop pairs nicely with it: You can publish, vote on, explore and install widgets & custom CSS other users have shared. We ask that you test and validate your slop before submitting it, or other users will downvote you into oblivion
>
> Board editing has been rebuilt
>
> New drag and drop system based on dnd-kit, doesn't suck anymore Containers replace Groups and dynamic sections. We added sidebars back, they stay put while the board scrolls.
>
> # Why "the front door to your homelab"?
>
> Homarr already connects to your services through integrations. In v2, Integration Requests let other Homarr features reuse those connections without exposing the underlying service credentials.
>
> For example, a Custom Widget can request data from Sonarr through Homarr. Homarr checks that the request is allowed, makes the request using the credentials stored on your instance, and returns the result.  The same system is available over HTTP and, optionally, MCP. This means you can give an MCP-compatible client access to selected Homarr capabilities without giving that client the API keys for every service in your homelab nor direct network access to those services.
>
> # TLDR, if an app's  api can do it, you are now able to do it through Homarr, even when there is no button for it, with a custom widget, an api call or the mcp.
>
> # What else changed?
>
> * Onboarding is completely reworked, you should be able to get started in less time than it took you to read this post
> * Configure every item in the header, and hide what you don't need.
> * Press shift on widgets for advanced view, revealing more info and controls
> * Instance branding: name, logo, favicon, colors and global CSS can be setup instance-wide.
> * Statistics widget combines metrics from different services in one grid, compatible with every integration
> * 31 new integrations, including Autobrr, FileFlows, Frigate, Gatus, Karakeep, Linkwarden, Prometheus, RomM and more
> * Docker and Podman support with multiple endpoints, assisted setup and docker labels
> * Performance: startup work runs in parallel, heavy screens load on demand, duplicate requests share cache And a\*\* very\*\* long list of bug fixes
>
> Thank you! To everyone who tested rough builds, found bugs, translated, answered questions or contributed code: this would not exist without you. We are planning free limited-edition swag for our favorite workshop contributions as well as a few randomly picked community members on the way, stay tuned.
>
> We hope you are as excited about this release as we are to share it with you!
>
> Checkout the v2 recap video on the blog : [https://homarr.dev/blog/2026/09/03/homarr-2.0/](https://homarr.dev/blog/2026/09/03/homarr-2.0/)
>
> **Try the demo and browse Workshop:**
> Demo: [https://demo.homarr.dev/](https://demo.homarr.dev/)
>
> Workshop:  [https://homarr.dev/workshop](https://homarr.dev/workshop)
>
>
>
> **Full Changelog**: https://github.com/homarr-labs/homarr/compare/v1.77.2...v2.0.0

## 1.77.2

- Upgrade Homarr v1.77.1 -> v1.77.2

## 1.77.1

- Upgrade Homarr v1.70.0 -> v1.77.1.

## 1.70.0-2

- **Revert a bad prior edit**: an earlier commit (labeled "FIXED") had
  quietly switched the registry from the private Forgejo registry to a
  public GHCR path, downgraded the required Home Assistant version, and
  flipped `init` to `true` (which fights Homarr's own entrypoint). All
  three are reverted back to the working configuration.
- CI/registry: image now builds via **GitHub Actions** and publishes to
  **GHCR** (`ghcr.io/charlestephen/hassio-addons-homarr-{arch}`), replacing
  the Forgejo self-hosted runner / private registry pipeline. The image is
  now public, so no registry credentials are needed to install this app.

- Docs: renamed "add-on" → "app" throughout (branding only, no
  functional change).

## 1.70.0-1

- Fix: database could not be created when running as a non-root user. The
  wrapper now runs as root before Homarr drops privileges and chowns both
  HA's `/data` and Homarr's `/appdata` volume to the configured `PUID:PGID`,
  so any user/group set in the options works. Homarr's own entrypoint only
  chowns `/app` and nginx dirs, which left the data volumes root-owned.

## 1.70.0

Initial release.

- Thin Home Assistant wrapper around the official
  `ghcr.io/homarr-labs/homarr:1.70.0` image (multi-arch: `aarch64`, `amd64`).
- Homarr's own entrypoint (redis + nginx + Next.js) is preserved; the app
  only injects configuration as environment variables.
- SQLite database is persisted to the app `/data` volume
  (`DB_URL=/data/db/db.sqlite`) so it survives updates and restarts.
- `SECRET_ENCRYPTION_KEY` is auto-generated once and persisted to `/data`
  when left blank, so encrypted secrets remain readable across restarts.
- Full environment-variable surface exposed as app options, including:
  - Authentication: `AUTH_PROVIDERS`, session expiry, cookie prefix, logout URL.
  - **OIDC/SSO**: issuer, client id/secret/name, scope overwrite, groups
    attribute, auto-login, local group management, force-userinfo, account
    linking, token endpoint auth method, name attribute overwrite.
  - **LDAP**: URI, base, bind DN/password, attribute and group mappings,
    search scope, extra filter args.
  - Optional external database and external Redis.
  - Docker integration (remote hosts) and outbound proxy settings.
