# Changelog

## 2.12.13

- Upgrading from upstream version 2.12.12 -> 2.12.13

> Upstream v2.12.13: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.13
>
> > **On-Site Agent update (optional; the v2.12.10 Agent, unchanged in v2.12.11-v2.12.13):** the On-Gateway Agent lets Automatic Blocking act within seconds on the malicious hosts CyberSecure flags. It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, and press **Upgrade**. If you updated the Agent on v2.12.10-preview2, or on v2.12.10-v2.12.12, you're set.
>
> SNMP that restarts itself when a Device stops reporting traffic, LAN Health links you can mark repaired (and fewer false loss bursts on mesh), less Access Point load from Client Performance, a **Band** filter for the **All Clients** table, a quieter **Needs Attention** plus a Roll Back fix in Change Control, and Performance Tweaks on the UXG-Max, and on UniFi OS 6.2.7 EA for the UCG line.
>
> See [v2.12.12 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.12), [v2.12.11 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.11), [v2.12.10 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.10), [v2.12.9 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.9), [v2.12.8 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.8), [v2.12.7 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.7), [v2.12.6 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.6), [v2.12.5 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.5), [v2.12.4 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.4), [v2.12.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3), [v2.12.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.2), [v2.12.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1), and [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Coming Soon
>
> - **Device Details** - a page for each UniFi Device, with its charts, reboots, Alerts, and each port's LAN Health Score, plus a live list of what's using its CPU (with Gateway SSH or Device SSH configured). Try it now in [v2.13.0-preview2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.13.0-preview2).
>
> ## Monitoring
>
> ### SNMP
>
> - **SNMP restarts itself when a Device stops reporting traffic** - when a Device still answers SNMP but its interface charts go empty, Network Optimizer turns SNMP off and back on for it, the way you would in UniFi Network (at most once an hour, and less often when it keeps happening). An Info Alert tells you it worked, and a Warning tells you it didn't, that it keeps coming back, or that the UniFi account can't change Device settings.
> - **Known issue: a Device with idle interfaces can get an SNMP restart it doesn't need** - it can happen after a reboot or right after UniFi Network provisions it, and the **SNMP Counters Missing** or **SNMP Restarted** Alert that follows can be a false alarm. It's fixed in [v2.13.0-preview2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.13.0-preview2).
>
> ### LAN Health
>
> - **Mark a link repaired** - resolve its Link Errors or Link Flapping Alert, or press **Mark Repaired** on its Finding (Packet Loss too), and the link's **Timeline** shows the repair. The Finding reads Resolved after a clean day under the traffic it used to fail in, and errors, drops, or loss after the repair count again.
> - **Fix: links to a cellular modem or Device Bridge ignored their fabric probe** - LAN Health now counts its loss, as it does for an Access Point's.
> - **Fix: a lone lost ping through a non-MLO mesh link read as a loss burst** - single-band mesh drops the odd ping, so one alone no longer counts. Wired and MLO mesh links still count every lost ping.
> - **Fix: drops right after a Client's AP lock change counted against your links** - UniFi Network provisions every Access Point when an AP lock is added, changed, or removed. LAN Health now explains those drops from the Change Control record.
>
> ## Client Performance
>
> - **Fix: viewing a Wi-Fi Client covered by the AP Agent put extra load on its Access Point** - the page made the Access Point report to the Console several times a second (on a UX7, whose Access Point is the Gateway, CPU went from about 18% to 40%). A page left on a phone in the background, or on a PC gone to sleep, kept polling for up to 30 minutes, and now waits until you're back.
>
> ### All Clients Live Table
>
> - **Band filter** - list only your 2.4, 5, or 6 GHz Clients, or leave a band out. The **Network** filter works on your phone now too.
>
> ## Config Optimizer - Performance Tweaks
>
> - **UniFi OS 6.2.7 EA on the UCG line** - supported, verified against the UCG-Fiber and UCG-Max 6.2.7 firmware images. **If PostgreSQL on SSD is Active and your Gateway is on a version before 6.2.6, press Update on its card (if it shows one) before you install 6.2.7** (without it, a tweak last updated before v2.12.2 starts UniFi Network on data from the day you moved it to SSD).
> - **Fix: a UXG-Max read as unsupported** - the page offered it no tweaks, though Fan Control Tuning and Logging Offload support it (#1532, thanks @hmtellag-git for the report).
>
> ## Change Control
>
> - **Needs Attention leaves out Sites you hid on the Dashboard** - anything a hidden Site raises after you hid it still shows.
> - **Fix: Return to Baseline and Roll Back couldn't remove a Client's lock to an Access Point** - the Plan failed, and the Client stayed locked.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.12

- Upgrading from upstream version 2.12.8 -> 2.12.12

> Upstream v2.12.12: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.12
>
> > **On-Site Agent update (optional; the v2.12.10 Agent, unchanged in v2.12.11-v2.12.12):** the On-Gateway Agent lets Automatic Blocking act within seconds on the malicious hosts CyberSecure flags. It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, and press **Upgrade**. If you updated the Agent on v2.12.10-preview2, or on v2.12.10-v2.12.11, you're set.
>
> The new **All Clients** page on Client Performance puts every Client on your Site in one live table. The Signal Map now models open-air coverage between buildings, with height and tilt for each Access Point. Also a faster 7d Throughput chart, LAN Health fixes and new Mesh Backhaul charts, and a fix for a stuck "Reconnecting..." dialog. Performance Tweaks are unlocked on UniFi OS 6.2.6 EA for the UCG line (if you use PostgreSQL on SSD, update that tweak before you install it).
>
> See [v2.12.11 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.11), [v2.12.10 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.10), [v2.12.9 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.9), [v2.12.8 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.8), [v2.12.7 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.7), [v2.12.6 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.6), [v2.12.5 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.5), [v2.12.4 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.4), [v2.12.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3), [v2.12.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.2), [v2.12.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1), and [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Client Performance
>
> ### All Clients Live Table
>
> - **Live WAN and Total rates for every Client** - beside what each one is, where it connects, and its signal and link speed. Sort by a rate to see what's busy right now.
> - **Teleport, VPN, and Tailscale Clients too** - Tailscale Clients show with the Tailscale connection configured. Live rates for these need an On-Gateway Agent, and a Tailscale Client connected through a relay has none.
> - **Filters and presets** - by device type, Network, Access Point, or Switch. Offline Clients stay listed for 30 days, or as far back as you set.
> - **Default View** - open Client Performance to your own device or to **All Clients**. It's saved per browser, so your phone can open to itself for a walk test while your desktop opens to the list.
>
> ### Throughput
>
> - **Faster 7d range** - from about 4 seconds to under one on a fast server, for a Wi-Fi Client that roams. Like 30d, it shows averages without the peak line.
> - **Fix: an empty 1h chart for a wired Client on a Switch without SNMP** - a restart of Network Optimizer could also leave a false spike on that Client's chart.
>
> ### Connection
>
> - **SSIDs in Connection Events** - and with no events in the time range, a connected Client shows its latest one.
>
> ## Performance Tweaks
>
> - **UniFi OS 6.2.6 EA on the UCG line** - supported, verified against the UCG-Fiber and UCG-Max 6.2.6 firmware images.
> - **PostgreSQL on SSD follows UniFi OS 6.2.6 EA to PostgreSQL 18** - that firmware upgrades UniFi Network's database, and the tweak moves the upgraded database to your SSD on the first boot. **If PostgreSQL on SSD is Active on your Gateway, press Update on its card before you install 6.2.6** (without it, a tweak last updated before v2.12.2 starts UniFi Network on data from the day you moved it to SSD).
> - **If you're already on 6.2.6 EA with PostgreSQL on SSD, press Redeploy on its card (or Update, if that's what it shows)** - it moves the upgraded database to your SSD if it isn't there yet. If UniFi Network came up on old data after the upgrade, this also brings back your data from before it, and you'll need to redo any changes you've made since.
>
> ## Wi-Fi Optimizer - Signal Map
>
> - **Open-air coverage between buildings** - an outdoor Access Point's signal read too weak across a yard or lot, so the heatmap and Channel Recommendation now count the space between your drawn buildings as open air. Trees and vehicles aren't modeled, so treat it as a best case.
> - **Height and Tilt for each Access Point** - set them in its popup, for a real or planned Access Point, and see how aiming a wall or pole mount down changes its coverage. Height follows the mount type until you set one, and goes up to 60 ft outside your buildings.
> - **Fix: a wall-mounted Access Point imported from InnerSpace could face the wrong way** - to correct one you've already imported, import its floor again or set its **Facing** on the Signal Map.
>
> ## Monitoring - LAN Health
>
> - **Mesh Backhaul charts** - a mesh Link's page now charts link speed and signal on each band, in both directions. A backhaul that slows down in only one direction is easy to spot.
> - **Fix: a drop could hide a Link's errors** (a wired Link between UniFi Devices, or a server's port) - a Link with a real fault could keep a **Link Score** near 100, so a score can go down when you upgrade.
> - **Fix: a mesh backhaul still slow after a drop could read Resolved** - its **Mesh Rate Drop** or **MLO Link Rate Drop** can open again when you upgrade.
>
> ## Dashboard - Sites
>
> - **Hide a Site on your Dashboard** - handy for a planned Site, or one that's always dropping, and it only affects your account. A hidden Site still comes back with **New issue** if it goes offline or unhealthy after a day without trouble.
>
> ## Fixes
>
> - **Fix: "Reconnecting..." could stay up until you refreshed** - after a dropped connection, even with Network Optimizer up and reachable. After a restart, an open page also comes back in about 5 seconds instead of 20 to 40.
> - **Fix: Live Traffic could label an app behind your reverse proxy as Network Optimizer** - a media server, for example, when Network Optimizer is behind that proxy too.
> - **Fix: Guided Tours were shared by every account** (with two or more accounts) - one person taking or skipping a tour ended it for everyone else. Each account now keeps its own tour history, and **Guided Tours** on your account's **Security** page replays tours or turns the offers off.
> - Live Traffic now sorts by any column in its grouped views.
> - The **Audit Log** now records changes to an Access Point's placement on the Signal Map, with the old and new values.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).
>
> 3 older upstream releases omitted.

## 2.12.8

- Upgrading from upstream version 2.12.7 -> 2.12.8

> Upstream v2.12.8: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.8
>
> > **On-Site Agent update (optional):** the v2.12.8 Agent fixes false flood Alerts from WAN Flood Protection. It also carries v2.12.6's support for a UniFi 5G or LTE modem plugged straight into a Gateway WAN port, and every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, and press **Upgrade**.
>
> Security Audit now finds the gaps in your zone-based firewall: modem web UIs your IoT or Guest Networks can reach, blocks that miss a Network, and Firewall Policies you don't need. Plus **Roam** support for the UniFi Express 7.
>
> See [v2.12.7 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.7), [v2.12.6 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.6), [v2.12.5 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.5), [v2.12.4 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.4), [v2.12.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3), [v2.12.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.2), [v2.12.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1), and [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Security Audit
>
> The first three checks are for Sites on UniFi's zone-based firewall.
>
> - **Modem Management Exposed** - tells you when an untrusted Network (IoT or Guest, say) can reach SSH or the web UI of a modem, ONT, or Starlink dish you monitor, or of a UniFi cellular modem. **Fix it for me** drafts the block as a Change Control Plan for you to review, without cutting off Network Optimizer or your On-Site Agents.
> - **Incomplete Block** - when you block a private subnet in the External Zone (your modem's, say) for one Network, Security Audit now names any untrusted Network, or Device with its own Allow Policy, that can still reach it.
> - **Redundant Rule** - points out a Firewall Policy that another of your Policies already covers, so you can clean it up. **Orphaned Rule**, for a Policy that names a Network you've deleted, now works with the zone-based firewall too.
> - **Device Without Fixed IP** - points out a Firewall Policy or Port Forward that names an IP address your DHCP server could give to a different Device.
> - **UniFi Express 7 as an Access Point** - Security Audit now checks its Switch ports too, and tells you to make each change in the UniFi mobile app, because Port Manager doesn't list them. When an Express or Express 7 is your Gateway, UniFi can only turn its LAN port on or off, so advice for that port now says to disable it or connect a managed Switch.
> - **Fix: with a UniFi cellular WAN, Security Audit could miss a Network's internet access or a VPN leak** - UniFi's own Block Policy for Networks you leave off the cellular WAN covers only that WAN, but Security Audit counted it for every WAN. After you upgrade, you could see a new Finding for a Security or Management Network, or **VPN Kill Switch Not Enforced**.
>
> ## Client Performance
>
> - **Roam on the UniFi Express 7** (#1285, thanks @tempeduck for the research) - with AP Telemetry turned on, **Roam** can now ask a Client to move to an Express 7, to leave one on 6 GHz as well as 5 GHz, and to leave one that's a mesh Access Point. The Dream Router 7 should work the same way, but neither can ask an MLO Client to leave yet.
> - **Fix: Change Band left out a 6 GHz Radio running at 320 MHz** - it could ask the Client to move to 2.4 GHz instead, or tell you the Access Point had no other band.
>
> ## Wi-Fi Optimizer
>
> - **Fix: Run quick scan did nothing on an Access Point that doesn't support it** (#1514, thanks @dMopp for the testing) - UniFi Network refuses quick scans on some models, like the UK-Ultra and UAP-AC-Pro. Wi-Fi Optimizer now says which Access Points need an Airtime Scan in UniFi Network instead, and shows an error if a quick scan doesn't start.
> - **Fix: an MLO mesh link to a UniFi Express 7 Gateway showed as one combined link** - the Gateway's entry on the **Access Points** card now lists each band with its own signal and rates. Wi-Fi Optimizer could also suggest a narrower channel width on a band the mesh link was using.
>
> ## Monitoring - LAN Health
>
> - **Fix: a PC restarting could show as Link Flapping** - a PC can drop its link several times while it starts up, and LAN Health counted every drop. Each restart on a Client's Switch or Gateway port now counts once, so a few of them no longer raise an Alert.
>
> ## Fixes
>
> - **Fix: WAN Flood Protection could alert you to a flood that wasn't happening** - if you have it turned on, you could get a **WAN flood detected** Alert once your Gateway had dropped enough everyday internet scans, with the flood marked over about a minute later. The fix needs the v2.12.8 Agent on your Gateway.
> - **Fix: Device SSH with a key couldn't sign in to a UniFi Express 7 used as an Access Point** - so Network Optimizer couldn't deploy the AP Agent to it. If a Device closes the connection for your Device SSH username, Network Optimizer now tries the same key as root.
> - Also fixed: IP address fields labeled "IPS" in Change Control, and **DNS Exclusions** for Guest Networks staying locked in Security Audit after you changed **Allow Guest / Hotspot Public DNS**.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.7

- Upgrading from upstream version 2.12.5 -> 2.12.7

> Upstream v2.12.7: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.7
>
> > **On-Site Agent update (optional):** the v2.12.6 Agent, unchanged in v2.12.7, can read a UniFi 5G or LTE modem plugged straight into a Gateway WAN port, so update the Agent on any Site with that setup. If you updated on v2.12.6, you're set. It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, and press **Upgrade**.
>
> Config Optimizer now tells you when your UniFi Gateway is blocking Fast Roaming between your APs, and you get an Alert when an AP Agent deployment keeps failing. Plus Cable Modem Stats for the Sagemcom F@ST 3896 (Cogeco) and ONT Stats for the AT&T BGW720.
>
> See [v2.12.6 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.6), [v2.12.5 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.5), [v2.12.4 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.4), [v2.12.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3), [v2.12.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.2), [v2.12.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1), and [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Config Optimizer - Performance Suggestions
>
> - **Fast Roaming Blocked by the Gateway** - some UniFi Gateways block Fast Roaming (802.11r) between APs on the built-in Switch ports and APs on any other Gateway port or the Gateway's own Wi-Fi, so Clients can stay on a far AP with a closer one right there. Config Optimizer now names the APs and Gateway ports on each side and says what to change.
>
> ## AP Telemetry
>
> - **Alert for a failing AP Agent deployment** - with AP Telemetry turned on, you now get an Alert when Network Optimizer keeps failing to deploy the AP Agent to an AP, and another once it's running again. The Alert carries the error, plus what to check when SSH is the problem.
>
> ## Monitoring
>
> ### Cable Modem Stats
>
> - **Sagemcom F@ST 3896 (Cogeco)** support (#1505, thanks @mscrivo).
>
> ### ONT Stats
>
> - **AT&T BGW720** support (#1509, thanks @scoutbeer for the field mapping and sample data). It's built from that data and hasn't run against a live BGW720 yet.
>
> ## Fixes
>
> - **Fix: InfluxDB could stay busy for hours after every restart on newer installs** (thanks @KittyFarts for the report) - with less than 30 days of Monitoring history, Network Optimizer went back over the same empty hours each time it started. Now it picks up where it left off, after one last full run on your first start with this version.
> - **Fix: a page closed before it finished loading could keep refreshing in the background** - on Threat Intelligence, the refresh could last until Network Optimizer restarted and repeat the same error in its log. Many other pages that refresh themselves had the same problem.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).
>
> 1 older upstream releases omitted.

## 2.12.5

- Upgrading from upstream version 2.12.4 -> 2.12.5

> Upstream v2.12.5: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.5
>
> > **On-Site Agent update (optional; the v2.12.3 Agent, unchanged in v2.12.4-v2.12.5):** the On-Gateway Agent applies blocklist changes much more efficiently (see the [v2.12.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3)). It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, and press **Upgrade**. If you updated the Agent on v2.12.3 or a v2.12.3 preview, you're set.
>
> Scheduled Backup is here: a Full Export, daily or weekly, to a folder, an SFTP server, or an S3 bucket. LAN Health's Timeline now shows the load on a link just before each Error burst, and links a burst to the speed test it happened during.
>
> See [v2.12.4 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.4), [v2.12.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3), [v2.12.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.2), [v2.12.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1), and [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Data Management
>
> - **Scheduled Backup** - **Settings - Application - Data Management** can now save a Full Export daily or weekly to a folder (a local disk or an NFS or SMB mount), an SFTP server, or S3-compatible storage (Amazon S3, MinIO, Backblaze B2, Wasabi). SFTP signs in with a password, the **Managed SSH Key**, or a private key of its own. It keeps the last few backups, deleting only its own, and a run that fails raises the **Scheduled Task Failed** Alert.
> - **Keep the credential key out of your backups** - **Back Up** and **Scheduled Backup** now have **Include the credential key** (on by default), and with the key included, both ask you to confirm it's you before the key goes anywhere new. Leave the key out, and a copy of a backup can't open your saved credentials or two-factor secrets: save the key once in a password manager with **Download Credential Key**, and paste it back when you restore. A restore without the key still works, minus the saved credentials and Change Control Snapshots, and turns off two-factor authentication on every account (passkeys keep working).
> - **Fix: on Windows, backups and restores missed the credential key** - saved credentials didn't survive restoring a Windows backup on another machine, or another machine's backup on Windows. Backups and restores on Windows now carry the credential key, unless you leave it out.
> - **Fix: a restored Full Export had no Change Control content** - a restore listed every Snapshot with nothing behind it. Full Export now carries each Site's Snapshots and UniFi Console Backups (so expect a larger file), and a restore puts them back.
>
> ## Monitoring
>
> ### LAN Health - Timeline
>
> - **Load** - each Error burst now shows when its errors first appeared and the link's peak load in each direction just before, so errors that come only at line rate stand apart from errors on a quiet link (the burst still counts against the link either way). A burst during a speed test or a WAN Speed Test now links to that test, even when its errors show up a minute or two after the test ends.
> - **Chart and table linked** - click or tap a column on the chart, and its events highlight in the table below. Press an event, and its column highlights on the chart.
>
> ### Network Tools
>
> - **Fix: a working PPPoE WAN showed a red status** (#1436, thanks @Optic00) - **Inspect a Gateway Interface** drew the UNKNOWN state Linux reports for a working PPPoE interface as an error. UNKNOWN shows neutral now.
>
> ## Change Control - Snapshots + Templates - UniFi Console Backups
>
> - **Fix: older Console backups downloaded again every hour when the Console holds more than Change Control keeps** - On one remote Site, the re-downloads came to about 4.6 GB of upload a day. Each backup now downloads once (#1501, thanks @Sub-lime-time).
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.4

- Upgrading from upstream version 2.12.3 -> 2.12.4

> Upstream v2.12.4: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.4
>
> > **On-Site Agent update (optional; the v2.12.3 Agent, unchanged in v2.12.4):** the On-Gateway Agent applies blocklist changes much more efficiently (see the [v2.12.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3)). It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, and press **Upgrade**. If you updated the Agent on v2.12.3 or a v2.12.3 preview, you're set.
>
> A Security Audit check for VPN Kill Switch Routes that can still leave by a WAN, and Satisfaction Reasons for Wi-Fi Clients in Wi-Fi Optimizer. Busy, healthy links also no longer raise Link Errors in LAN Health. Plus Performance Tweaks now run on UniFi OS 6.1.12 EA for the UCG line.
>
> See [v2.12.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3), [v2.12.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.2), [v2.12.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1), and [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Security Audit
>
> - **VPN Kill Switch findings** - Kill Switch alone doesn't guarantee a VPN Policy-Based Route's traffic stays off your WANs, and UniFi Network 11.0.103+ lets a Block policy name your WANs to close that gap (thanks u/DoctorEsteban for the [PSA](https://www.reddit.com/r/Ubiquiti/comments/1yncxmr/psa_unifi_network_11s_forced_migration_to/)). Security Audit now flags each such Route that no Block covers, naming every WAN it can still leave by (a WAN you add later included).
>
> ## Wi-Fi Optimizer - Client Stats
>
> - **Satisfaction Reasons** - a Client's Satisfaction below 100% now shows UniFi's reasons for the drop (DNS Timeout, High Wi-Fi Retries, Low PHY Rate, and so on), on hover in the table and in the Client's details. With AP Telemetry configured, each reason also shows its own score, which UniFi Network does not expose.
>
> ## Monitoring - LAN Health
>
> - **Fix: Link Errors on a healthy link under heavy traffic** - a busy link (during 10 Gbps speed tests, for one) could log a few receive errors a day and raise **Link Errors**, though its error rate was inside the Ethernet spec. Link Errors now needs an out-of-spec error rate too.
>
> ## Performance Tweaks
>
> - **UniFi OS 6.1.12 EA on the UCG line** - supported, verified against the UCG-Fiber and UCG-Max 6.1.12 firmware images and live-verified on a UCG-Fiber.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.3

- Upgrading from upstream version 2.12.2 -> 2.12.3

> Upstream v2.12.3: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.3
>
> > **On-Site Agent update (optional):** the On-Gateway Agent applies blocklist changes much more efficiently (see **Threat Intelligence** below). It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, and press **Upgrade**. If you updated the Agent on a v2.12.3 preview, you're set.
>
> Automatic Blocking's blocklist updates no longer spike Gateway CPU, and the updates send a fraction of the data down the Agent's tunnel. Firmware Rollout's Paces are also much faster, and Security Audit now checks CyberSecure Intrusion Prevention.
>
> See [v2.12.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.2), [v2.12.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1), and [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Threat Intelligence
>
> ### Blocking
>
> - **Automatic Blocking updates no longer spike Gateway CPU on an On-Gateway Agent** (#1490, thanks @dpackham for the report and @mscrivo for the testing) - every ban change and every 10-minute resend used to rebuild all of the Public Block Lists entries on your Gateway (about 3 seconds of CPU each time on a UDR7) and send the whole set down the Agent's tunnel, up to a few hundred MB a day. Now only the entries that changed go out and get applied, so the tunnel carries a few MB a day and an unchanged resend no longer spikes Gateway CPU.
>
> ### Threat Timeline
>
> - **Fix: Malicious Hosts blocks showed as High events on UniFi Network 11.2** - Network 11.2 lists what its Malicious Hosts protection blocks as medium-risk flows, so an upgraded Site's blocked event count jumped and its Threat Timeline filled with High events. These events now show as Malicious Hosts at Low, and events already stored drop to Low when you update.
> - **Fix: the Threat Timeline redrew from blank every 30 seconds** - the chart now refreshes in place. A drag across the chart also sets the time range on desktop, like the other time charts, and every card on **Overview** follows that range.
>
> ## Firmware Rollout
>
> - **Much faster Paces** (thanks DigitalStorm on Discord for the request) - in our simulation of a large wired Site (25 Switches, 32 Access Points), **Fast** goes from about two hours to half an hour, and **Balanced** from nearly four hours to an hour and a half. **Fast** gets there by upgrading each level of the Site together, so Wi-Fi can drop across the Site while a wave reboots.
> - **If you had Fast selected, you're on Balanced now** - the new Fast trades coverage for speed, so no Site gets it without choosing it. Pick it again under **Pace**, which an Autopilot Site now sets on the **Autopilot Configuration** card.
> - **Fix: a Device that wasn't really online could become its model's canary** (thanks DigitalStorm on Discord for the report) - an Isolated mesh Access Point (or one stuck in Heartbeat Missed or a similar state) could be picked, and when it was skipped at its turn, every Device of its model was skipped with it. Canaries are now online Devices only, and Devices offline when the Plan is made upgrade last, ahead of the Gateway.
>
> ## Security Audit
>
> - **CyberSecure Intrusion Prevention findings** - Security Audit now flags Intrusion Prevention that's off, set to Notify, or missing a Network from **Selected Networks** (Management and camera Networks aside), and **Fix it for me** repairs each finding with the categories and Networks UniFi Network picks itself. With Gateway SSH, Security Audit also checks that Suricata is actually inspecting and blocking on each Selected Network, and Change Control now scores turning Intrusion Prevention down as a regression.
>
> ## Performance Tweaks
>
> - **UniFi OS 6.1.11 EA on the UXG line** - supported, verified against the UXG-Fiber and UXG-Max 6.1.11 firmware images and live-verified on a UXG-Fiber.
>
> ## Multi-Site
>
> - **Filter Sites** - with more than 10 Sites, **Multi-Site** gets a search by Site name, UniFi Console name, or Gateway model (each card shows the Gateway model now). A **Needs Attention** toggle narrows the page to Sites with a disconnected Console, an offline Agent, a license problem, or Site Health down, and the overview card at the top counts those Sites.
> - **Each Site's WAN addresses in Trusted Sources** - hover a Site's name in the **Trusted Sources** table on **Settings - Multi-Site / Agents** for its current WAN addresses, each with copy and **Trace**.
> - **Fix: false On-Site Agent offline Alerts during a Gateway update** - a Firmware Rollout or Device Restart of the Gateway in front of Network Optimizer no longer raises offline and reconnected Alerts for Agents that were fine.
>
> ## Dashboard
>
> - **Threat Trends shows which hours stood out** - the **Threat Trends** line turns amber, then red, where an hour ran well above the Site's normal for the day or carried High or Critical events, so a Site that is always a little noisy doesn't sit in red all day.
>
> ## Change Control
>
> - **Fix: Accept as Baseline didn't stick** - the Baseline was dropped right after you accepted it, so the Site read **No Baseline** and Drift from Baseline had nothing to compare against. **If you accepted a Baseline before this update, accept it again, or click Set as Baseline on its Snapshot** (that button was never affected).
> - **Fix: DNS redirects from Fix it for me could break the NAT rule list on UniFi Network 11.2.48 EA** - the redirects were created with no rule order, which 11.2.48 EA fails to load, and the Change alert then reported missing DNS protection. Change Control now orders every NAT rule it creates and adds the missing order to existing redirects while the Site is still on 11.1 (logged in the **Audit Log**).
> - **Fix: a setting UniFi Network 11.2 EA removed showed as Drift from Baseline** - Identity Certificate All Users no longer counts, and **Return to Baseline** leaves it out.
> - **Fix: Wi-Fi PHY on the Timeline read far too high with a wireless mesh Access Point** - the mesh backhaul counted as a Client. Wi-Fi PHY now reads Clients only, and hours from before the update keep the old reading.
> - **Fix: Set Up Zones could leave Network Optimizer unreachable from Internal** - when Network Optimizer runs on a Network you put in a Servers Zone, the **Server Services** port group the Plan created left out Network Optimizer's ports. The group now includes Network Optimizer's web UI, speed test, and iperf3 ports (your reverse proxy's port when you use one).
>
> ## Wi-Fi Optimizer
>
> ### Channel Recommendation
>
> - **Fix: Channel Recommendation counted your own Access Points as channel noise** - that could flip the 2.4 GHz plan back and forth between runs. Channel Recommendation now also plans with how loudly your Access Points hear each other, which the floor plan alone can miss.
>
> ### RF Environment
>
> - **Hidden Wi-Fi Direct networks name their Client** - a streaming stick like a Roku puts a hidden Wi-Fi Direct network on the air, usually on its Access Point's channel, so the network read as a mystery neighbor on your own channel. **Neighboring Networks** now shows which of your connected Clients each network comes from.
>
> ### Client Stats
>
> - **Satisfaction for each Client** - each online Client now shows UniFi Network's satisfaction score, as a sortable column on desktop and in the Client's details.
>
> ## Client Performance - Connection
>
> - **Fix: Connection History showed the wrong band** - a Client that changed band on the same Access Point showed one band for the whole bar (a Client on 6 GHz all day showed as 2.4 GHz). Each bar now splits where the band changed.
>
> ## Monitoring
>
> ### Live Traffic
>
> - **Fix: Live Traffic stuttered on a busy Site** - with a long flow list, every update dropped the page to about 15 fps, even on a fast desktop. The rows and **Where It's Going** now move at full frame rate.
>
> ### LAN Topology Flow Map / 3D LAN Flow Map
>
> - **The 3D LAN Flow Map's scroll wheel zooms toward the pointer** - in **Map** mode the wheel used to only walk forward and back.
> - **Fix: a Device Bridge's throughput froze** - the line to a Device Bridge and its Client held one reading for up to 5 minutes at a time. The line now changes with each reading from your UniFi Console.
>
> ### Latency & Packet Loss
>
> - **Fix: lines added after a link stayed dim on the Latency & Packet Loss charts** - after a link opened the charts on one Target (the Dashboard's packet-loss link, for one), every line you added with the chips drew faded until you pressed **Clear series filter**. A line you add now draws at full strength.
>
> ## Fixes
>
> - **Fix: coming back to the app reloaded the page and lost what you'd typed** - this hit the iPhone and iPad home-screen app most, where a short trip to another app was enough. The page now picks up where you left it, unsaved entries included, if you're back within half an hour.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> …

## 2.12.2

- Upgrading from upstream version 2.12.1 -> 2.12.2

> Upstream v2.12.2: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.2
>
> > **On-Site Agent update (optional; the v2.12.0 Agent, unchanged in v2.12.1 and v2.12.2):** if you skipped v2.12.0, its Agent lets LAN Health read drops and errors on your Gateway's own LAN ports, which UniFi Network doesn't keep. It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0 or v2.12.0-preview18, you're set.
>
> Performance Tweaks unlocked on UniFi OS 6.1.11 EA for the UCG line, PostgreSQL on SSD keeps the eMMC copy current for firmware upgrades, and a new AP Rate Drop Finding spots an Access Point that's slower than your others at the same signal. Plus Threat Intelligence loads much faster on a busy Site (and no longer calls a busy UniFi Console unresponsive), and fixes to Firmware Rollout and cable modem alerts.
>
> See [v2.12.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1) and [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Performance Tweaks
>
> - **UniFi OS 6.1.11 EA on the UCG line** - supported, verified against the UCG-Fiber and UCG-Max 6.1.11 firmware images and live-verified on a UCG-Fiber.
> - **PostgreSQL on SSD keeps the eMMC copy current** - it copies the database back at each clean shutdown, so a firmware that upgrades PostgreSQL at boot starts from current data. **If PostgreSQL on SSD is already Active on your Gateway, press Update on its card** (its new **Shutdown Sync** row shows a warning until you do).
> - **_Coming Soon_** - **SFP+ 2.5 G SGMII+ Patch** on the UDR7, for 2.5 Gbps through its SFP+ port ([unifi-perf-tweaks#22](https://github.com/Ozark-Connect/unifi-perf-tweaks/pull/22), thanks @MeGunes, building on [#1](https://github.com/Ozark-Connect/unifi-perf-tweaks/pull/1) by @Ninjalama1337).
>
> ## Wi-Fi Optimizer - Overview
>
> - **AP Rate Drop** - a new Finding in **Health Issues** for an Access Point whose Clients get well under the rate your other Access Points give at the same signal. It names any firmware upgrade, channel, or width change that came before the drop.
> - **LAN Health's mesh Findings, here too** - Mesh Rate Drop, Weak Mesh Signal, and the other mesh Findings now show in **Health Issues** as well.
>
> ## Monitoring
>
> ### LAN Health
>
> - **Fix: a UniFi Console outage put a Console Reachability Finding on every Access Point** - when the Console goes down outside a Firmware Rollout (maintenance, a Network app restart), LAN Health now shows one **Console Reachability** Finding on the UniFi Console, with the hours it covers.
> - **Next Steps names the upgrade a link's trouble started after** - when a link starts dropping, erroring, or losing rate soon after a Firmware Rollout upgrade of either end, its **Next Steps** names that upgrade.
> - **Mesh Rate Drop and MLO Link Rate Drop catch a link slowed in one direction** - and, like AP Rate Drop, they name any firmware upgrade, channel, or width change that came before it.
> - **Fix: Link Speed Keeps Dropping flagged a speed you set on purpose** - a port set to a lower speed by hand or by its Port Profile no longer counts as a drop. A fall below that speed still does.
> - Findings with several details read as a short list now.
>
> ### Cable Modem Stats
>
> - **Fix: false Channel Loss alerts on a UniFi Cable Internet** (#1480, thanks @owine) - it blanks locked channels for a moment many times a day, and each blank raised an alert.
> - **Downstream power alert range per Site** (#1480) - set it on the new **Cable Modem Alert Thresholds** card at the bottom of **CM Stats** (some ISPs run downstream power hotter on purpose). The default widens to -8 to 8 dBmV.
>
> ### ONT Stats
>
> - **Fix: gaps in the Upstream Grants chart** - one showed each time an ONT's counter rolled over.
>
> ## Site Health
>
> - **Fix: moderate packet loss under load scored like an outage** - a few percent of loss on a saturated Internet connection now costs Site Health in proportion.
>
> ## Threat Intelligence
>
> - **Much faster on a busy Site** - on a Site with a lot of stored events (one blocked Device retrying all day gets you there), the 30-day and 90-day Overview and IP drill-downs load several times faster, and a busy address's drill-down covers far more of its history. On a busy Site, the first start after the upgrade compacts the stored events once, so you'll notice higher CPU and disk usage for a few minutes (longer on low-powered hardware).
> - **Fix: "Console isn't responding" on a busy UniFi Console** - a couple of slow reads could raise it, and the threats in a failed read were missed.
> - **Fix: Threat Intelligence read the UniFi Console every minute** (installs that never saved **Background Collection Interval**) - **Settings - Security & Alerts** showed "Every 5 minutes", and now that's what it does. Web Application Firewall blocks still act within a minute.
>
> ### Blocking
>
> - **Public block lists update UniFi Network every 2 hours without an On-Gateway Agent** - each update reprovisions the Gateway, so the default moves from every 15 minutes (**Update UniFi Network every** in **Settings - Security & Alerts** sets it per Site). Your own changes and detected attackers still go out as before.
>
> ## Firmware Rollout
>
> ### Deploy Known Firmware
>
> - **Fix: picking one Device planned its whole firmware family** - a build shared by several models (the U7 Pro and U7 Pro Outdoor, for example) took in every Device of each, so the extras had to be excluded by hand. Now a picked **Device** gets that build alone, and a picked **Model** gets it on that model only. A picked Device also overrides its own exclusion, so you can roll back an Access Point you've excluded from Autopilot.
>
> ### Rollout Report
>
> - **Fix: a Device that upgraded fine could read Failed** - a busy Client right after the upgrade (a Wi-Fi speed test, for example) could fail the post-upgrade CPU check and stop the rest of that model's rollout. The check now allows for that load, and a Device on its new firmware that still fails the check reads **Flagged** instead (its model's rollout still stops).
>
> ## Alerts & Schedule - Rules
>
> - **Filter Alert Rules** - search by name or event pattern, narrow to a category, or show only the disabled rules.
>
> ## Multi-Site
>
> - **Agent install and upgrade commands wrap instead of scrolling sideways** (#1462, thanks @Optic00).
>
> ## Proxmox
>
> - **Any DNS provider for HTTPS via Traefik** - the installer asks for your DNS provider (Cloudflare stays the default) instead of only a Cloudflare token.
> - **Optional Web Application Firewall** - a new installer prompt (default No) puts it in front of Network Optimizer in detect mode.
> - **Fix: the installer accepted an admin password the app refuses** (#1483, thanks @nahall) - so no admin account was created. It asks again now, and a password with `#` or `$` reaches the container as typed.
> - Also fixed, on new installs: trusted proxy settings in `.env` doing nothing (with Traefik, the Audit Log showed the proxy's address for everyone); and a configuration import failing to copy its SSH keys.
> - **If you installed with the installer's Traefik option, add `- TRUSTED_PROXIES=127.0.0.1,::1` under `environment:` for `network-optimizer` in `/opt/network-optimizer/docker-compose.yml`, then run `docker compose up -d` there.** Until you do, the Audit Log shows the proxy's address for everyone, and login rate limiting counts every user as one.
>
> ## UniFi Console Connection
>
> - **Fix: a UniFi Console restarting for an upgrade could lock out Network Optimizer** (password connections) - repeated sign-in attempts hit the Console's login limit. Network Optimizer now waits out the restart and signs in once when the Console is back.
>
> ## Fixes
>
> - **Fix: `reset-password.sh` did nothing while `APP_PASSWORD` was set** (#1483, thanks @nahall) - it now says where `APP_PASSWORD` is set, and the log says how to fix one the app refuses.
>
> ## Documentation
>
> - **On-Site Agent install failing with a 403** - the [On-Site Agent README](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/src/NetworkOptimizer.Agent/README.md) troubleshooting table now covers it: an IP allow list in front of Network Optimizer refusing the Site, and how to let it in.
> - **Behind Cloudflare** - the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md) covers the trusted-proxy settings for Cloudflare's extra hop, and notes that an allow list must include every Site running an On-Site Agent.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
> …

## 2.12.1

- Upgrading from upstream version 2.12.0 -> 2.12.1

> Upstream v2.12.1: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.1
>
> > **On-Site Agent update (optional; the v2.12.0 Agent, unchanged in v2.12.1):** if you skipped v2.12.0, its Agent lets LAN Health read drops and errors on your Gateway's own LAN ports, which UniFi Network doesn't keep. It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0 or v2.12.0-preview18, you're set.
>
> More cable modems that Cable Modem Stats can read and fewer false Uncorrectable Errors Alerts, the SGMII+ v5 module on both SFP+ ports, Adaptive SQM speed tests you can turn off, fixes to LAN Health speed test grading and Path Map, and .NET security updates.
>
> See [v2.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0) for what's new in v2.12.0+.
>
> ## Monitoring
>
> ### Cable Modem Stats
>
> - **New modems** - the Motorola MB7621, ARRIS SB8200v3, Hitron CODA56, Netgear CM2000 and CM2500 (HTTPS only, on port 443), and Technicolor CGA437AORB (Orange Belgium Livebox Cable) (#1467, thanks @sergiopadure for the traces). SB8200 firmware that couldn't connect (AB01.01, early AB01.02, the PHP build, and firmware with no sign-in) connects now too. **If you added an MB7621 as Motorola (HNAP), press Edit on it in Settings - Monitoring - Cable Modem Monitoring and set its Provider to Motorola MB7621 (HTTP).**
> - **DOCSIS event log on the ARRIS S33 and Sagemcom F3896LG** - their T3 and T4 timeouts and ranging failures now mark **Cable Modem Signal History** and raise the **Cable Modem: T3 Timeout**, **T4 Timeout**, and **Ranging Failure** Alerts.
> - **Fix: repeated Cable Modem: Uncorrectable Errors Alerts on a modem that drops channels** (#1470, thanks @owine for the report and the data) - each time a downstream channel dropped out and came back, its whole error count counted again, in the Alerts, the card's totals, the **FEC Errors (per interval)** chart, and the ISP Health score. Counts already recorded aren't corrected.
> - **OFDM and OFDMA judged apart from SC-QAM** - an OFDM channel corrects billions of codewords, which hid SC-QAM damage, so ISP Health and **Cable Modem: Uncorrectable Errors** now judge each on its own thresholds, and ARRIS SB8200, Xfinity, and Sagemcom modems should raise fewer of these Alerts (thanks @Optic00). Upstream power leaves out OFDMA while an SC-QAM upstream is locked, since each vendor reports OFDMA power on its own basis. Expect two one-time changes at the upgrade: much larger Correctables on Netgear and UniFi Cable Internet (which now count OFDM codewords like every other modem), and a step in the **Upstream Power** chart on a modem with a locked OFDMA upstream.
> - **Fix: wrong or missing channel readings on several modems** - ARRIS SB8200 (HTTP) upstreams and Vodafone Station (TG3442DE) OFDMA upstreams read not locked; SB6183 channel IDs and frequencies were wrong; Netgear CM1100, CM1200, CM2050V, and CM3000 showed no OFDM or OFDMA channels; and the Netgear CM1100, some ARRIS SB6141 firmware, and the Technicolor CGA437A-TCH4, CGA4233, and CGA4236 read 0 codewords. Several were checked against modem captures published by [solentlabs/cable_modem_monitor](https://github.com/solentlabs/cable_modem_monitor).
> - Also fixed: a Netgear modem that refused its password showing no channels instead of the sign-in error; and the Motorola MB8611 named "Motorola (Prod_19.2_d31)".
>
> ### LAN Health
>
> - **Speed Tests shows the link's newest test** - when no speed test crossed a link in the time range, the link page's **Speed Tests** card now shows the newest one from the last 30 days, with its **Of Normal** and **Verdict**.
> - **Fix: a speed test with a slow upload read 100% Normal** - **Of Normal** took the better of download and upload. A test now reads as its worse direction, on the link page and in the **Slow Speed Tests** Finding.
> - **Fix: speed tests marked "During an incident" with nothing wrong while they ran** - one error or discard count anywhere in the hour marked every test that crossed the link, even one at 100% of normal, and kept them out of the **Slow Speed Tests** Finding. A test is now marked only by a link event while it ran, and its **Verdict** names the event ("During a drop", "During an error burst").
> - **Fix: MLO Imbalance on a healthy MLO mesh backhaul** - it read the normal signal gap between 5 GHz and 6 GHz as a fault. Two Findings replace it: **MLO Link Rate Drop** (one link's rate drops well below usual) and **MLO Signal Mismatch** (a 5 GHz / 6 GHz signal split that points at an antenna off aim).
> - Also fixed: a port speed change made in UniFi Network taking up to about 3 minutes to show on the link page.
>
> ### Path Map
>
> - **Fix: Path Map stuck on "Tracing routes"** - an ISP or Transit Target on another Target's route, but not drawn on it, kept the map waiting for a trace that never came. A WAN with a data cap did the same once a Target's one trace found no route.
> - **Fix: Path Map routes over a WAN behind CGNAT didn't start at your Site** (Multi-WAN Sites) - a cellular or Starlink WAN's routes began at their first placed hop. They now start where the Site's public WAN is, as a traceroute's Route Map in **Network Tools** does.
>
> ### Live View
>
> - **Fix: live charts drawing a few points stretched across the chart after the computer slept or the browser tab sat in the background** - the WAN chart on the Dashboard and Live View, and the **Live Throughput** chart in Client Performance, now show a spinner until the last 5 minutes are back.
>
> ### Live Traffic
>
> - **Big transfers stay in Ended for an hour** - on a busy network, the many small flows that end every minute could push a finished download or speed test out of **Ended** long before its ten minutes were up. A flow that moved 10 MB or more now stays an hour, and **Where It's Going** draws the ended flows by data instead of reading "Nothing is moving right now". Live Traffic still captures only while someone has the page open.
> - **Fix: an "abed" row in Live Traffic** (Sites with an On-Gateway Agent) - it held the WAN traffic no Client could be tied to, which the card is meant to leave out.
> - **Fix: empty Where It's Going, Live DNS, and Custom Apps cards on macOS native installs** - the live Live Traffic pieces in Client Performance were missing too. Re-run the install command below to pick it up.
>
> ### InfluxDB
>
> - **Fix: secondary Sites using the wrong InfluxDB buckets when the main Site uses custom bucket names** (Multi-Site) - they read and wrote the default `network_monitoring` buckets, so they either dropped their points or shared one bucket with every other secondary Site. Each Site uses its own buckets after the upgrade, and data already in `network_monitoring` stays there.
>
> ## Performance Tweaks
>
> - **SGMII+ v5 on both SFP+ ports** (#1464, thanks @Optic00 for the v5 module) - **SFP+ 2.5 G SGMII+ Patch (Port 6)** and **(Port 7)** can now run at the same time, and **Update** upgrades a deployed patch in place instead of refusing with "SFP module is already loaded". On a PPPoE WAN, expect the connection to redial while the port switches. If you run into any problems with it, please open a [GitHub issue](https://github.com/Ozark-Connect/NetworkOptimizer/issues/new).
> - **Fix: on a PPPoE WAN, removing an SGMII+ patch left the WAN down about 40 s before failover** (#1474, thanks @Optic00) - **Remove** now ends the PPPoE session before it unloads the module, so a second WAN should take over within seconds.
> - Also fixed: a port still at stock 1 Gbps showing a healthy **Clock Rate**; and an empty SFP+ cage reading 10 Gbps.
>
> ## Adaptive SQM
>
> - **Turn off the scheduled speed tests** - **Morning Speedtest** and **Evening Speedtest** each have a checkbox, and with both off Adaptive SQM calibrates only at deploy and at Gateway boot. On a WAN with a data cap set in **Alerts & Schedule - Data Usage**, the evening test is off by default, since every test counts against the cap. **If a WAN has a data cap, redeploy Adaptive SQM to drop its evening test.**
>
> ## Firmware Rollout
>
> - **Fix: "Internet down" and "is back" Alerts for a UniFi cellular modem's WAN while a Switch in front of it upgraded** - the modem's own offline Alert stayed quiet, but its WAN's pair went out. That WAN now stays quiet while any Switch between the modem and your Gateway upgrades, as it does when the modem itself upgrades.
>
> ## Fixes
>
> - **.NET security updates** - the Docker image and the Windows installer move to .NET 10.0.16, which fixes three denial-of-service vulnerabilities Microsoft published on December 9 (in JSON validation, ASP.NET Core, and ASP.NET Core Identity).
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0

- Upgrading from upstream version 2.11.7 -> 2.12.0

> Upstream v2.12.0: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0
>
> > **On-Site Agent update (optional):** upgrade so LAN Health can read drops and errors on your Gateway's own LAN ports, which UniFi Network doesn't keep (see **Monitoring - LAN Health** below). It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview18, you're set.
>
> UniFi Network counts port anomalies, but it misses short drops (an AP uplink down for three seconds, a few times a day) and never ties what it counts to anything else. LAN Health scores every wired and mesh link between your UniFi Devices, and every wired port. It lines up both ends and every source to show when the trouble started and which end it's on. It also knows what else happened on the Site, so a reboot, a Firmware Rollout step, a Change Control Change, or a PC asleep on its port is explained instead of scored.
>
> The 3D LAN Flow Map now looks like your actual building: the doors, windows, stairs, and cabinets you drew on the Signal Map, with cables along the walls and underground to other buildings. The walls between you and a room cut away as you turn, and the Signal Map's Wi-Fi coverage paints across every floor.
>
> Restart a Device from its Dashboard card: now, at a time you choose, or at the quietest hour of the next day. Power-cycle a hung one from its Switch port instead. Restarts wait out firmware upgrades and Firmware Rollouts, and a planned one raises no offline Alerts.
>
> ## What you missed on v2.11.1+
>
> - **Live Traffic** - every flow through your Gateway as it happens, with its app, destination, DNS lookup, and the Firewall Policy that let it through (live flows need the On-Gateway Agent).
> - **Path Map** - each Target's route drawn hop by hop on one live map, with every route change listed.
> - **Tailscale** - Client Performance, Live Traffic, and speed test results name tailnet devices and say whether they connect Direct or Relayed.
> - **Client Performance and the Signal Map** - a **WAN Test** from your own device, a **Connection History** timeline, and your UniFi InnerSpace scans and floor plans on the Signal Map.
> - **Easier on the eyes, and smoother** - a refreshed look across the app, UniFi Network's icon on every Client and Device, and a much smoother Live View, most of all on phones.
>
> See the [v2.11.7](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7), [v2.11.6](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.6), [v2.11.5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5), [v2.11.4](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4), [v2.11.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.3), [v2.11.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.2), and [v2.11.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1) release notes for the full detail.
>
> ## Monitoring
>
> ### LAN Health
>
> - **LAN Health** - a new tab that scores every link between your UniFi Devices (wired uplinks and mesh backhauls) and every wired access port, and says what it saw, on which link, and since when. **Explained** lists what looked wrong but has a cause, like a reboot, a Firmware Rollout step, or a Change Control Change. Site Admins can mute or exclude ports where churn is by design, like hotel rooms or a lab bench.
> - **What it catches** - short drops UniFi Network doesn't count, errors on one end only, speed downshifts and duplex mismatches, loops and broadcast storms, a Client hopping between Switch ports, weak SFP optics, PoE power loss, and a flaky mesh backhaul. It also checks STP, VLANs, Jumbo Frames, Flow Control, LACP, and multicast.
> - **View Link** - each link's page lines up both ends and every source side by side, with the speed tests that crossed it (or a link to run one that would). **Next Steps** range from a port swap test that tells a bad port from a bad Device to whether the drops stopped after a Change.
> - **Across Network Optimizer** - Site Health's LAN factor now comes from LAN Health, so expect it to move on a Site with a flapping link. Live View gets a **LAN Health** tile and score badges on the maps, Firmware Rollout holds a start while a fabric link is far below its normal, and five new link Alerts cover flapping, downshifts, errors, loops, and unusual utilization.
> - **What it needs** - the AP Agent's part needs AP Telemetry on, and the Gateway's own LAN ports need the updated On-Gateway Agent. On first start LAN Health builds 14 days of history from what Network Optimizer already recorded, so expect InfluxDB to be busier while it does.
>
> ### 3D LAN Flow Map
>
> - **The 3D map moves like a map** - drag to slide across your Site, pinch to zoom toward your fingers, scroll to move forward and back, and turn and tilt with two fingers or a right-drag. **If you'd rather drag to rotate as before, pick Orbit under Mode in the map's Controls panel** (Overlays on a phone).
> - **Wired links run like real cabling** - with floor plans on the Signal Map, each cable runs from its Device along the wall, under the floor or across the ceiling to the Device it serves, and a cable to another building goes underground. A cable's thickness follows its speed, and Wi-Fi, mesh, cellular, fixed wireless, and satellite links draw lighter and see-through.
> - **A building you can see into** - the walls between you and a room cut away as you turn the map (the roof too, from above), and Devices and cables cast soft shadows in lit rooms. Doors, windows, half walls, stairs, cabinets, decks, carports or sunrooms, and crawl spaces drawn on the Signal Map show as the real thing, and its heatmap counts a half wall, a door, or a window only where the signal passes through it.
> - **Wi-Fi heatmap in 3D** - turn on **Wi-Fi heatmap** in **Overlays** to paint the Signal Map's coverage on your walls, floors, ceilings, and the ground, with each Wi-Fi Client glowing in the color of its own signal. A Wi-Fi Client you haven't placed sits as far from its Access Point as its signal puts it.
> - **Fix: a server showed only its WAN traffic after Hide Group** - on a port a server shares with its VMs, the server's link now shows the port's real traffic, LAN included.
>
> ### Live View
>
> - **Port Statistics** - a **PoE** column with each port's draw. **Client** names a port's Client even after UniFi Network stops listing it (a TV in standby, a PC asleep), and a port several Clients share shows how many.
> - **Scroll past the map on a phone** - one finger scrolls the page past the 2D and 3D maps instead of getting caught by them; tap, swipe sideways, or rest a finger on a map to move it.
>
> ### ISP Health
>
> - **A modem restart isn't your carrier's outage** - an outage while your UniFi cellular modem upgrades its firmware, restarts, loses power, or crashes no longer costs its WAN ISP Health points, and its row says why (with the modem added under **Settings - Monitoring**). No **WAN Outage** or **WAN Partial Outage** Alert opens on that WAN while a Firmware Rollout or Device Restart has the modem down.
> - **An LTE/5G switch isn't a route change** - the step in round trip when a WAN's cellular modem moves between LTE and 5G now reads **LTE → 5G** or **5G → LTE** instead of **Path shift**, which sent you looking for a route change that never happened. This needs the modem added under **Settings - Monitoring**.
> - **Fix: the wrong ISP on a WAN behind CGNAT** (thanks @micallan17 for the report) - when an ISP announces none of its own first-mile routers, the ISP Health targets, the WAN globe, and Path Map named its transit provider instead. It now names the ISP UniFi Network reports for that WAN.
> ### Upstream Path Discovery
>
> - **A Target that leaves your path is paused, with the reason** - when a transit router's route moves onto a longer path, **Upstream Path Discovery** pauses that Target once several runs agree, and resumes it when the route comes back. It never touches a Target you added by hand. **Latency Targets** shows who paused a Target, when, and why.
> - **Fix: Upstream Path Discovery overrode pauses** - an automatic run turned a fallback Target you had paused back on, or (on a Multi-WAN Site) paused one on a non-primary WAN that nothing ever resumed. Automatic runs now resume only their own pauses and leave yours alone.
>
> ### Device Stats
>
> - **Access Point temperatures** - with AP Telemetry on, Access Points now report their CPU and each Radio's temperature (UniFi Network shows none for an Access Point), with their own high-temperature Alert threshold. Select only Access Points (or a Gateway with built-in Wi-Fi) to see the **Radio Temperatures** chart under **Temperature**.
> - **Wi-Fi: Radio Thermal Throttling** - a new Alert, on by default, for a Radio that starts throttling its transmissions to cool down. Each episode is also marked on the Device Stats charts.
> - **Search and type tabs** - find a Device on Device Stats by name, type, IP, model, firmware, or MAC, or narrow the charts to one type, as on the Dashboard's **Device Status** card.
>
> ### SFP Stats
>
> - **Fix: SFP Alerts from a module you don't monitor** - **SFP: Temperature High** Alerts came from modules you never pressed **Monitor** on in SFP Stats' **Optical (SFP / ONT)** card, like a 10GBASE-T copper module that runs hot by design. Now only monitored modules raise them. **To keep temperature Alerts on a standard module, press Monitor on it** (PON and AE modules are monitored already).
>
> ### Cable Modem Stats
>
> - **Fix: UniFi Cable Internet event log Alerts never fired** (#1457, #1458, thanks @owine for the reports and payloads) - on UCI firmware 1.5.3, no DOCSIS event log entry on **Cable Modem Stats** had a time, so **Cable Modem: T3 Timeout**, **T4 Timeout**, and **Ranging Failure** never fired. Its channels also sat off the **Channel Spectrum**'s frequency axis, and unused channel slots showed as rows. The downstream SNR average no longer counts the OFDM channel's unreported SNR as 0 dB.
>
> ## Device Restart
>
> - **Restart a Device** (Site Admin) - from the button on each card: now, at a time you choose, or at the quietest hour of the next day. A Device powered from a Switch or Gateway port can be power-cycled instead, which is also the last attempt for a hung one.
> - **Restarts that don't collide** - several close together run once each, top of the network first, and a restart waits out firmware upgrades, a Firmware Rollout, and a Change Control Plan being applied. A planned restart raises no offline or unexpected-reboot Alerts, and **Device: Restart Failed** alerts when one doesn't complete.
>
> ## Site Health
>
> - **The top issue explains the score beside it** - when a Site's current hour falls well below its day, the **Sites** panel names what is costing points right now, instead of a small issue that ran all day.
> - **Latency costs points only once you'd feel it** - a rise of a few milliseconds over a fiber WAN's normal no longer costs points, and the allowance widens for Starlink and cellular. Recent scores recompute after the upgrade, so dips from those small rises go away.
>
> ## Client Performance
>
> - **Links open the Client, not its old IP** - a Client linked from anywhere in the app opens by its MAC, so one that's asleep or long gone opens as itself.
> - **Live ping on Network Path** - the **Connection** tab shows the Client's RTT live next to the path's max speed.
> - **Teleport Clients by name** - speed test results from a Teleport Client show the name UniFi Network gives it (or its IP), and a Tailscale, Teleport, or VPN Client's **Speed** tab now lists its **Client WAN Test** results too.
> - **Fix: no Throughput card for an offline Client** - the **Speed** tab showed the card, and its history, only while the Client was online.
>
> ## Dashboard
>
> ### Device Status
>
> - **Search** and **Needs Attention** - find a Device by name, type, IP, model, firmware, or MAC, or narrow the card to the Devices that are offline, failed a restart, or rebooted unexpectedly.
>
> ### Cellular Stats (5G / LTE)
>
> - **Data Usage** - the card shows how much of your cap is used, the days remaining, and the billing cycle beside the signal readings. Turn on **Track data usage** (Alerts & Schedule - **Data Usage**) for the WAN a UniFi cellular modem carries. A third-party modem's card doesn't get it: UniFi Network doesn't say which WAN it's on.
>
> ## Change Control
>
> - **UniFi Network 11.1** - objects a Site Manager Fabric pushes carry a **Fabrics** badge, and a Plan never edits a locked one or deletes one Site Manager would put back. Port Automations are recorded, and a change to a WAN's Passthrough VLANs counts as a possible lockout.
> - **Created and removed objects show what they are** - on **Compare** and **Drift from Baseline**, a new or deleted Firewall Policy now lists its action, source, and destination (a Network its VLAN, subnet, and DHCP range) instead of just "New object".
> - **Fix: Compare's YAML view redrew a large section whole** - on a Site with more than a few dozen Firewall Policies, one new Policy showed every Policy as removed and re-added. It now shows only the lines that changed.
> …

## 2.11.7

- Upgrading from upstream version 2.11.6-oomtest1 -> 2.11.7

> Upstream v2.11.7: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7
>
> > **On-Site Agent update (optional; the v2.11.6 Agent, unchanged in v2.11.7):** if you skipped v2.11.6, the Agent on your UniFi Gateway times each connection's round trip for Live Traffic, and on the UDM-Beast, EFG, EF-Core, and UXG-Enterprise it fixes the Agent's out-of-memory errors. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and press **Run It for Me**. If you updated on v2.11.6, you're set.
>
> The Dashboard's speed test cards now keep up on their own, and Performance Tweaks supports UniFi OS 6.0.19 EA on the UCG line. See the [v2.11.6 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.6), the [v2.11.5 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5), the [v2.11.4 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4), the [v2.11.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.3), the [v2.11.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.2), the [v2.11.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1), and the [v2.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0) for what's new in v2.11.0+.
>
> ## Coming Soon
>
> - **LAN Health** - a score for every link between your UniFi Devices and every wired port, with when the trouble started and which end it's on, including drops UniFi Network never shows. Try it now in [v2.12.0-preview5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview5).
>
> ## Dashboard
>
> - **WAN Speed Test and LAN Speed Test cards update as tests finish** - a result shows on its card as soon as it's saved, a Client Speed Test from your phone included, with no reload. The device name and icon fill in a few seconds later, once Network Optimizer has matched the Client.
>
> ## Site Health
>
> - **Fix: A Gateway update read as ISP loss** - while your Gateway installed a UniFi OS update, Site Health labeled its packet loss "(ISP)". It now reads as the Gateway updating, and stored hours are recomputed after the upgrade.
>
> ## Monitoring
>
> ### Live Traffic
>
> - **Fix: Live Traffic waited forever with Monitoring off** (thanks Samfisher for the report) - the On-Site Agent reads flows only while the Site's Monitoring is on, so without it Live Traffic and a Client's Live Traffic card sat on "Measuring rates" for good. They now say Monitoring is off and link **Monitoring - Setup**, where **Enable Monitoring** turns it on.
>
> ### Network Performance
>
> - **Fix: Two transit hops with the same name after a rediscovery** - **Upstream Path Discovery** names a transit hop with no reverse DNS by number ("AT&T 1"), and a rediscovery that found a new one could give it the name of an older hop still saved. A new hop whose name is taken now gets a suffix ("AT&T 1-1"), the way hops sharing a number already did, and the next discovery renames an existing duplicate the same way.
>
> ### Network Tools
>
> - **Fix: No SFP data for a PPPoE WAN** (#1434, thanks @Optic00) - in **Inspect a Gateway Interface**, a PPPoE WAN showed its addresses but nothing under **SFP Module**, because the module sits on the port the PPPoE session runs over. It now reads the module from that port, as UniFi Network reports it, and the card names the port it read ("read from eth6").
>
> ## Change Control
>
> - **Fix: Your own edits after a Network app upgrade read as the upgrade's** - for an hour after UniFi Network updated, a change Network Optimizer couldn't tie to an admin was filed as "changed during Network app upgrade", and that included the port profile and switch port updates UniFi makes on its own when you add or remove a network. Those now go to whoever added or removed the network, and the upgrade's own window is down to the 10 minutes its migration actually takes.
> - **Fix: Add Network on UniFi Network 11.1** - a Network added in **Edit** applied as Partial ("Not applied by UniFi: DHCPv6, mDNS"); it now applies clean.
> - **Fix: A false "still used by" warning when you delete a Network in Edit** - it named UniFi's own Etherlighting colors, which UniFi clears itself, and said Review Plan would refuse the delete when it didn't.
> - **Fix: The Settings tab no longer jumps around** - on laptop-width windows, the **On this page** links flipped between the two columns several times a second, dragging the cards up and down with them. They now sit still above both columns (#1427, thanks @bondskin for the video).
>
> ## Security Audit
>
> - **Fix: A named Device needed acknowledging again on every AP, band, and offline** - acknowledging a Finding like **IoT Device Allowed on VLAN** for your TV covered it only on the AP and band it was on at the time. One acknowledgement now covers it wherever it connects, and while it's offline. Devices known only by their type ("Smart TV") still acknowledge one at a time.
> - **Fix: Security Audit settings saved values the audit could not read** - a VLAN list with a typo, or a grace period of 0, saved without complaint and the audit then ignored it. **Save Audit Settings** now shows the error under the field and saves nothing until every field passes.
>
> ## Alerts & Schedule
>
> - **Fix: Times in alerts name their time zone** - the On-Site Agent offline alert's "Last seen" and a Change Control approval's "Scheduled for" now read on the site's clock with the zone ("Nov 24, 7:47 AM CST"), as other alerts already did. Discord, Slack, Teams, ntfy, and email show an outage's start that way too, not as a raw UTC timestamp.
>
> ## Firmware Rollout
>
> - **Fix: Offline alerts mid-upgrade on a build you chose by hand** - a build pasted as a download link or picked in **Deploy Known Firmware** installs over SSH first, and the Device rebooted into its new firmware before the rollout had muted its alerts, so its offline alert fired anyway. Alerts for the Device, and for any Device behind it, now stay quiet the same as for any other upgrade.
> - **Fix: A pasted build installed over SSH went to the Console as well** - once the Device started flashing the build, the Console was sent the same upgrade too. The Console now gets it only when the Device never starts.
> - **Fix: An acknowledged Firmware Rollout Started alert stayed open** - acknowledging it while the rollout ran kept it open after the rollout finished. It now closes when the rollout does, acknowledged or not.
>
> ## On-Site Agent
>
> - **Settings - Multi-Site is now Multi-Site / Agents** (thanks Srinivas for the report) - On-Site Agents are set up there even for a single Site, and with one Site the site switcher in the top bar now stays hidden. Turning off **Enable multi-site / agent management** with an Agent enrolled now warns you first: the Agent keeps running, but you can't upgrade or configure it until the setting is back on.
>
> ## Managed SSH Key
>
> - **Fix: Remove from gateway took your own key with it** - with a key you already had on the Gateway as the managed key, **Remove from gateway**, or removing the stored key, took it out of authorized_keys too. A key that was there before Network Optimizer installed it now stays.
>
> ## Performance Tweaks
>
> - **UniFi OS 6.0.19 EA on the UCG line** - supported, verified against the UCG-Fiber 6.0.19 firmware image and live-verified on a UCG-Fiber.
>
> ## Fixes
>
> - **nginx 1.30.7 on Windows** - the nginx the MSI installs for the LAN speed test moves to 1.30.7, which carries nginx's November 18 security fixes.
> - **Fix: Remove from UniFi Network logged an error per deleted IP group** (#1424, thanks @bondskin) - on **Automatic Blocking**, an IP group UniFi had already deleted no longer logs an error.
> - Also fixed: smaller issues in the **Network Tools** traceroute tables on a phone; the Test History charts and Mbps tooltips in **WAN Speed Test** and **Client WAN Test**; the Back button, the floating Save, and the unsaved-changes warning; and Client names in Security Audit, Threat Intelligence, and speed test results.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.6-oomtest1

- Upgrading from upstream version 2.11.5 -> 2.11.6-oomtest1

> Upstream v2.11.6-oomtest1: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.6-oomtest1
>
> **Test build of the On-Site Agent for EFG and UDM-Beast class gateways. Not a regular release: stay on the stable line unless you were asked to try this.**
>
> This build carries two On-Site Agent changes ahead of v2.11.6:
>
> - **Fix: Automatic Blocking's public block lists draining on the gateway** - On 64K-page gateways (UDM-Beast, EFG, EF-Core, UXG-Enterprise), an out-of-memory error while applying the public block lists stopped them from refreshing, and the Security Audit then reported **Automatic Blocking: Gateway Blocklist Empty**. The agent now restarts itself when that happens, and the restarted agent re-applies the lists.
> - **Lower memory churn in Live Traffic sampling** - The conntrack sampler reuses its read buffer and parses without allocating a string per field, which cuts how often the agent's memory is collected.
>
> To install it on the gateway, re-run your On-Site Agent install command with `--release v2.11.6-oomtest1` added. Your existing configuration is kept. When v2.11.6 ships, your server offers the upgrade as usual.

## 2.11.5

- Upgrading from upstream version 2.11.4 -> 2.11.5

> Upstream v2.11.5: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5
>
> > **On-Site Agent update (optional; new in v2.11.5):** adds telemetry and a mitigation for an out-of-memory error on EFG and UDM-Beast class gateways while feeding Live Traffic (see **Live Traffic** below). Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.11.5-preview3, you're set.
>
> Meet the Path Map: every Target you monitor, and the route your traffic takes to get there, on one live map. Plus your actual devices on the 3D map, a signal meter and smoother layout changes on the 2D map, Recent columns in Live Traffic, and fixes for a UniFi Express used as an Access Point, Client names, Change Control, Adaptive SQM, and the Security Audit. See the [v2.11.4 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4), the [v2.11.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.3), the [v2.11.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.2), the [v2.11.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1), and the [v2.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0) for what's new in v2.11.0+.
>
> ## Monitoring
>
> ### Network Performance
>
> - **Path Map** - right above the **Latency & Packet Loss** charts, each Target's route drawn hop by hop across the map, lit by how that Target is doing against its own baseline. When something gets slow, you can see at a glance whether it's one destination, a transit network several of them cross, or your own ISP: routes that share a network share a line, so a problem upstream shows up on everything behind it. It follows whatever the charts are showing, WANs and time window included, and re-traces every minute while it's open (once per visit on a metered WAN).
> - **Route changes** - find out when your ISP or a transit network moves your traffic: each change is listed with the round trip before and after, and one click draws the old route next to the new one.
> - **All, Transit, and Local views** - the whole picture, just the networks between you and each Target, or a close-up of your ISP and where they hand off, with the round trip at each stop.
> - **A card on everything** - hover any Target, city, or leg of a route (or tap it on a phone) for the Targets there, then jump straight into their charts or run a traceroute in Network Tools.
> - **Improved UX around switching between Live View, ISP Health, and Network Performance** - links land on the right Targets and moment and show where you came from, the jumps back and forth keep your place, and the chart header (with the loss event stepper) stays in view on desktop.
>
> ### Live View
>
> - **Your actual devices on the 3D map** - every UniFi Device and Client now shows up as itself, sized by what it is: Access Points mounted the way you placed them on the **Signal Map**, TVs on the wall, and roofs that follow your buildings.
> - **Hide Device** - right-click anything you'd rather not see on the 3D map, like a management interface or a whole port group, and **Hidden Devices** in **Overlays** brings it back. Only your view changes.
> - **A smoother 2D map** - Clients joining, roaming, and leaving slide into place instead of jumping, and mesh APs, Device Bridges, and cellular modems set up in **Cellular Stats** carry a signal meter on their card.
> - **Cellular WANs and ISP logos** - on both maps, a cellular WAN runs from its modem to its WAN globe, with a live 5G or LTE badge when the modem is set up in **Cellular Stats**, and each globe shows your ISP's logo where UniFi Network has one.
> - **Double-click an Access Point or a cellular modem** - on both maps, to see its Clients in Wi-Fi Optimizer's **Client Stats**, or its charts in **Cellular Stats**.
> - **Fix: a UniFi Express used as an Access Point showing up as a second Gateway** (thanks @micallan17 for the report and the captures) - behind another UniFi Gateway, it was badged Gateway on **Setup**, left WAN Download and Upload blank on the Dashboard's **Live View**, and sat under the WAN globe on the map.
> - Also fixed: double-clicking a Switch or Gateway on the Dashboard's **Live View** card doing nothing (it now opens **Port Statistics** on Monitoring - Live View with that device picked); a client's rate label covering its name on the left-to-right layout when the client has a device icon; the map's timeline ignoring the time and date format setting; WAN Throughput freezing after you left Live View parked on a moment; and on the 3D map, unplaced Wi-Fi Clients of an Access Point in an outbuilding landing outside both buildings.
>
> ### Live Traffic
>
> - **Recent ↓ and Recent ↑** - each flow's data in each direction over the last 5 minutes, on the **Flows** table (summed per group when grouped) and on a client's **Live Traffic** in Client Performance. Click either one to list the busiest flows first.
> - **Fix: Live Traffic stopping with an error** - when a flow the Gateway's conntrack reads had missed came back and then ended again. Seen on a UDR7.
> - **Fix: "Reconnecting often" while Live Traffic is open on EFG and UDM-Beast class gateways** (thanks @jetlagalex for the report and the ongoing diagnosis on a UDM-Beast) - after about a day of uptime, the On-Gateway Agent hit out-of-memory errors until it was restarted by hand. It now restarts itself when that happens, and logs the detail needed to find the cause. Needs the Agent update above.
>
> ### Network Tools
>
> - **Fix: Set location on a hop also moving the routers after it** - on a hop whose replies come back late, like an MPLS hop.
> - Also fixed: some **Trace** links into Network Tools not filling in the target.
>
> ## Change Control
>
> - **Fix: a WLAN on an AP Group showing no Broadcasting APs in UniFi Network** - when Change Control created it (from the **Edit** tab or a Roll Back) on any AP Group other than All APs. **If you created one before this release, choose Group under Broadcasting APs for it in UniFi Network.**
> - **Fix: "overlaps 192.168.0.0/16, reached over the Vpn zone" in Re-address Networks** - a Firewall Policy matching a private range from the VPN or External Zone refused every pattern into that range (and a move out of it could leave addresses behind).
> - **Fix: Automatic Blocking exceptions left behind by Re-address Networks** - an exception for a Device on a moved Network stopped applying after the move.
> - **Fix: clearing a Client's name read as deleting the Client** - when the name was its only setting, and Roll Back then failed because UniFi refuses to create a Client that already exists. Clearing a name now reads and rolls back as a rename, and removing a name line in **Edit** no longer fails the Plan with "Name did not land".
> - **Fix: Client renames made in UniFi Network recorded as No admin recorded** - the Admin who made the rename now shows.
> - Also fixed: "Partial: Not applied by UniFi: PMF, Security, Security" on a new WLAN with WPA3 or 6 GHz, though the WLAN ended up exactly as planned; a renamed Access Point reading as a fix plus a regression in **Impact**; and a regenerated custom icon reading as unchanged ("Wall Server" to "Wall Server").
>
> ## Adaptive SQM
>
> - **Fix: a scheduled WAN Speed Test running during Adaptive SQM's own speed test** - when one landed on the Gateway's morning or evening Adaptive SQM test, each measured the other's load, and Adaptive SQM shaped to the wrong rate. A scheduled test now waits until the Adaptive SQM test is done.
>
> ## LAN Speed Test
>
> - **Fix: no device name on a test run from a UniFi Device** - an Access Point, Switch, or Gateway. Also fixed: the Dashboard's **LAN Speed Test** card showing 0 for a direction the test didn't run.
>
> ## Security Audit
>
> - **Fix: Acknowledge not sticking on Threat: Actively Targeted Port Forward** (thanks @Mancolt for the report) - the acknowledgement stopped matching whenever the finding's 30-day threat count changed, which is nearly every audit. It now holds until the forwarded port or its source restriction changes. **If you acknowledged it before this release, Acknowledge it once more.**
>
> ## Threat Intelligence
>
> - **Fix: a partial MaxMind GeoLite2 download shown as a success** (thanks @Optic00 for the report) - when one GeoLite2 database downloaded and the other failed, **Settings** showed the error in the green success box. It now shows as a warning naming the database that did load, and a rejected license key gets a hint that a new MaxMind license key can take a few minutes to start working.
>
> ## Fixes
>
> - **Fix: old and mismatched Client names** - a Client renamed in UniFi Network kept its old name for a few minutes in Client Performance (until a reload, if it was offline) and for good in Live Traffic History, and the Security Audit's offline Wireless Clients stayed under their Access Point's old name. Names now follow UniFi on every page: a UniFi Protect camera shows the name you gave it in Protect (and Client Performance no longer offers to rename it), and an unnamed Client in Live Traffic shows UniFi's name for it rather than its DHCP hostname.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.4

- Upgrading from upstream version 2.11.0 -> 2.11.4

> Upstream v2.11.4: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4
>
> > **On-Site Agent update (optional; unchanged since v2.11.3):** skipped v2.11.3? Press **Upgrade** on your Site in **Settings - Multi-Site** for its Upstream Path Discovery fix. If you updated on v2.11.3 or v2.11.3-preview1, you're set.
>
> A fix for Automatic Blocking's public block lists cutting off streaming and other apps some of the time, traceroutes that place each hop in a city and draw the route on a map, a much smoother 2D map, and hover cards on the external addresses in Network Performance and Threat Intelligence. See the [v2.11.3 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.3), the [v2.11.2 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.2), the [v2.11.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1), and the [v2.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0) for what's new in v2.11.0+.
>
> ## Threat Intelligence
>
> ### Automatic Blocking
>
> - **Fix: public block lists cutting off streaming and other apps some of the time** - on a Site that blocks at the Gateway, the lists' Firewall Policies in UniFi Network also dropped the replies to connections your own Devices opened, so an app was cut off whenever its servers sat on an address an attacker list still held (cloud addresses change hands often). The Policies match new inbound connections only now, as the On-Gateway Agent's rules already did, and the ones you have are corrected within minutes of upgrading. Outbound blocking is unchanged.
> - **Hover cards on external addresses** - hover an address or host name anywhere in Threat Intelligence, the blocked sources and public block list drops, or a Web Application Firewall event's source IP for the card Live Traffic shows for a destination: the address to copy, and **Trace**.
>
> ## Monitoring
>
> ### Network Tools
>
> - **Location on each traceroute hop** - the **Traceroute Result** table shows each hop's flag, city, and country. A transit router is placed by the city its name gives (Dallas for `dllstx14`), where an IP location database would put it wherever its network is registered; other hops are placed by a hop a few ms away, or by GeoLite2 City when installed. Hover a location for where it came from.
> - **Route Map** - below the **Traceroute Result** table, the path is drawn on a map, city to city, starting from your WAN's location when its address is public, with a dotted leg where the hops in between did not answer. Click a hop to find it on the map, or a point on the map to find its hops.
> - **Set location** - when a hop is placed in the wrong city, an Admin can set the right one from the hop's row (the pin icon after its location). It applies to that address on every Site's traces, and the hops around it are placed against it; only public addresses take one.
> - **Learned locations** - a transit router one trace placed by its name or a nearby hop keeps that city on later traces that have only GeoLite2 for it, marked **Learned** in the hover.
> - **Fix: an ICMP or TCP traceroute from a Gateway over SSH ran as UDP** - and a trace whose far end never answered showed an empty table and "Did not reach target", where it now shows the hops it reached.
>
> ### Network Performance
>
> - **Hover cards on external hosts** - hover a host's chip on the chart or in the statistics table, a **Latency Targets** address, or an address in **Upstream Path Discovery** for the same card: the address to copy, and **Trace**.
> - **Fix: a Target's RTT Mean and Max reading an impossible round trip** - one corrupted ping reply can print a time of years, and it set the Target's RTT Mean and Max in the statistics table (and scaled its chart) for every window that included it. It's dropped now, whether an On-Site Agent or the server sent the ping (no Agent update needed); a value already stored stays.
>
> ### ISP Health
>
> - **Location in the hop table** - on desktop, an episode's hop table shows each hop's location, read the same way as in Network Tools (**Set location** works here too), and an open hop table now uses the full width of the event.
>
> ### Live View
>
> - **A much smoother 2D map** - it runs at a higher frame rate now, without skipping as you pan and zoom. The Dashboard's **Live View** card and the **Firmware Rollout** map get it too.
>
> ## Maps
>
> - **Scrolling past a map** - the mouse wheel zooms a map only after the pointer rests on it for a moment, or after a click, so a page scroll no longer stops at a map and zooms it. Every map has it; a fullscreen map zooms right away.
> - **Dark street map** - the **Speed / Coverage Map** and the floor plan editor use the same dark street map as the Route Map. Satellite imagery keeps its own colors.
>
> ## Wi-Fi Optimizer
>
> - **Fix: Channel Recommendation counting one neighbor's SSIDs as several interferers** - a neighbor radio broadcasting several SSIDs (hidden ones included) weighed once per SSID on its channel, and counts once now. RF Environment's **Neighboring Networks** and **Channel Density** still list each network.
> - **Fix: a radio free to move straight back into the 160 MHz channel it just left** - Channel Recommendation's soak period missed a radio that left a 160 MHz channel from any but the block's first channel (ch116 in 100-128).
> - **SSID in Client Stats** - each Client's SSID, as a sortable column in the table (on desktop) and in the Client details.
>
> ## Security Audit
>
> - **Fix: a WAN on a disabled port flagged Critical** - **Gateway Firewall: WAN Not in External Zone** flagged a WAN still assigned to a port you disabled in UniFi Network, which carries no traffic. A disabled port the Gateway still puts in the wrong Zone is still flagged.
>
> ## Fixes
>
> - **Fix: a dropdown closing right after it opened** - in Chrome and Edge, a list opened just after scrolling the page could shut on its own.
>
> ## Installation
>
> **Windows**: Download the MSI installer below
>
> **Docker (Upgrade)**:
> ```bash
> docker compose pull && docker compose up -d
> ```
>
> **macOS** (native, recommended for accurate speed tests vs Docker Desktop):
> ```bash
> git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
> # or if you already have it cloned
> cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
> ```
>
> **Proxmox**:
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
> # or if you just need to update
> pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
> ```
>
> For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).
>
> Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).
>
> 3 older upstream releases omitted.

## 2.11.0

- Upgrading from upstream version 2.10.7-1 -> 2.11.0

> Upstream v2.11.0: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0
>
> > **On-Site Agent update (optional):** if you'll apply Change Control Plans on a Site behind an On-Site Agent, upgrade the Agent so that it can automatically roll back a Change that inadvertently cuts the Site off from Network Optimizer. It also carries every Agent fix and improvement since v2.10.0. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.11.0-preview19, you're set.
>
> The headline is Change Control. Every configuration Change on your Sites is recorded as it happens: who made it (an admin, Network Optimizer, or UniFi on its own), exactly which fields moved, what it did to your Security Audit, and what latency, throughput, and Wi-Fi Clients did in the hour after. When something breaks, the Incident lists the Changes from the two hours before it, you can roll any one of them back, and a Plan you apply to a Device's management path or a WAN reverts itself if a Device drops off.
>
> On top of that history, you can edit any Site's config in one place, save the Networks, Wi-Fi, and firewall you got right as a Template, and roll it out to your other Sites or a brand new one, with the Security Audit impact shown before anything is written. When a Site needs restructuring, Migrate / Restore moves a Device's config to new hardware, groups Networks into Firewall Zones, and re-addresses LAN Networks along with every address that depends on them.
>
> Outside Change Control, the Wi-Fi Optimizer tells your own APs from your neighbors', Adaptive SQM gets an experimental CAKE download shaper, and pages, charts, and Alerts run on each Site's own clock.
>
> ## What you missed on v2.10.1+
>
> - **Path Localization** (#1334) - when one destination degrades while the rest of your connection stays clean, ISP Health traces the route to it and says where the problem first shows up, or that it's most likely on the return path. An episode across several destination networks lowers Transit Health, so a Site with evening congestion will see its score drop.
> - **Automatic Blocking Exceptions** - let specific traffic through when a public block list catches something a Site needs, narrowed to a Device, an address, a protocol, or a port, with an optional expiry.
> - **Fix: no Wi-Fi metrics on UniFi Network 11** - **Metrics**, **Environment**, Client Performance's signal history from UniFi Network, and Channel Recommendation's history were empty.
> - **Throughput history** (Client Performance - Speed) - the Throughput card gets its own range from 1h to 30d, with average and peak, the measured WAN share, and the Client's speed tests as marks that open their result.
> - **Console Access** in Security Audit (#1342) - flags API Keys and Local Admin accounts unused for 7+ days, Critical after 30.
> - **Cable Modem Stats, Cellular Stats, and ONT Stats** - new cable modems: the FRITZ!Box 6690 Cable (#1299, thanks @gmdfalk), ARRIS SURFboard SB6141 (thanks Conlan for the HAR), and Xfinity XB7 (thanks @papisosa for the HAR). New cellular modems: the UDR-5G-Max's built-in modem (over Gateway SSH) and MikroTik LTE routers on RouterOS 7 (thanks @kongkr-code for the output). And the Richerlink RL821GWV-D ONT (thanks Srinivas for the traces and his bridge script).
>
> See the [v2.10.7](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7), [v2.10.6](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.6), [v2.10.5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5), [v2.10.4](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.4), [v2.10.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.3), [v2.10.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2), and [v2.10.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.1) release notes for the full detail.
>
> ## Change Control
>
> - **Change Control** - a new page that takes a Snapshot of each Site's config whenever UniFi Network logs a Change or a Device is provisioned, plus once a day. Each Change names who made it: an admin, Network Optimizer, UniFi itself after an upgrade, or **Unattributed**.
> - **Overview** covers every Site you can see: recent Changes, **Needs Attention**, Plans in progress and drafts, and the last UniFi Network upgrade.
> - **Site Health** - one hourly score per Site, for how much of the time your users had good service across internet, Devices, Wi-Fi, and LAN, with the top issue and what it cost. It backfills 90 days and alerts when it falls after a Change.
> - **Change Alerts** fire on a Change that adds a Security Audit issue, an unattributed Change to the management path or sensitive settings like Wi-Fi security, a Console admin added or removed, and each UniFi Network upgrade.
> - **Alerts & Schedule - Incidents** lists the config Changes from the two hours before an Incident a Change could cause, such as a Device going offline, each with **Roll Back**.
> - **Firmware Rollout** pins a Snapshot before every rollout and pauses one when the UniFi Network upgrade leaves a new Security Audit issue or an unattributed Change. After a firmware rollback, **Compare Config Snapshot** shows what moved.
> - **UniFi Network 11 upgrades** - **Needs Attention** lists anything an upgrade deleted (in testing, two disabled Static Routes whose WAN no longer existed).
> - **Snapshots and Retention** on the Settings tab sets how long Snapshots and copies of UniFi's .unf Backups are kept, and the disk space they use.
>
> ### Changes
>
> - **A timeline per Site** with loaded latency, Change markers by who made them, and Incident bands. Expand a Site for WAN latency, loss, and throughput, Gateway CPU, and Wi-Fi Clients by band on the same time axis.
> - **A Change opens to what changed**: its Security Audit impact first, each setting in UniFi Network's own names (Port Mode: Infrastructure to Edge) and moved Firewall Rules with their neighbors, and the hour before and after it with the Incidents that followed. Firmware and UniFi Network upgrades are on the timeline too.
>
> ### Snapshots + Templates
>
> - **Compare** two Snapshots, or one against live, with the Security Audit impact first and a field-by-field or YAML diff. Drift from the Baseline is flagged, and **Return to Baseline** applies in one click when there's nothing to review.
> - **Templates** - save part of a Site's config (Networks, Wi-Fi, firewall) from live or any Snapshot, and apply it to another Site, a new one, or as that Site's Baseline. It only adds and updates, matched to each Site's own objects, and never deletes.
> - **UniFi Console Backups** - hourly copies of UniFi Network's own Autobackups, for Site Admins to download. Restoring one stays UniFi's job.
>
> ### Edit
>
> - **A YAML editor for every config collection**, in UniFi's field names, with completion from the Site's own config and problems shown as you type. **Review Plan** turns the edit into a Plan.
> - **+ Add** creates WLANs, Networks, Port Profiles, Firewall Policies and Zones, Groups, and Local DNS records from UniFi's own defaults. Firewall Policies are grouped by Zone pair with arrows to reorder them, and UniFi's predefined objects and Network Optimizer's own are **Read-only**. Removing a Client forgets it in UniFi Network.
> - **Search across every collection** - by field name, value, or the name you'd call it (VLAN finds Networks, SSID finds WLANs), with a match count per collection.
> - **YAML** and **Collection YAML** download the whole Site or one collection to edit offline and upload back, and **Problems** warns about anything the upload would delete.
> - **Secrets stay masked** (Wi-Fi passphrases, PPSK, VPN keys): a Site Admin can **Show** one, which is audited.
> - **Templates are edited here too**, with the same editor and checks.
>
> ### Review Plan
>
> - **Every apply is a Plan** (a rollback, an edit, a Template, a migration), with the Security Audit impact first and a lockout check for anything on a Device's management path or a WAN, confirmed by typing the Site's name. Deletes, passphrase Changes, and a firewall Change that cuts a Network off the internet need acknowledging. **When to Apply** suggests the quietest hour from the last 14 days of WAN traffic.
> - **Commit-confirmed** - a Plan that touches the management or WAN path is watched after it applies, and reverts on its own if a Device that was online drops off or the Console loses internet (a re-address of the Devices' management Network alerts instead, since Devices drop while they move). With **Approvals** on, a Plan waits for a Site Admin.
> - **The Security Audit runs after a Plan applies**, so its score shows the new config without a **Run Audit**.
>
> ### Migrate / Restore
>
> - **Restore a Snapshot** from any of your Sites onto this one, optionally removing what the Snapshot lacks. **Write Device Config** sends the Snapshot's config to a Device you adopt afterwards.
> - **Replace Device** - moves a Device's config to new hardware, a different model included, with ports and AP Radios mapped to the new model and a re-cabling sheet PDF. A replacement on older firmware links to Firmware Rollout's **Deploy Known Firmware** for that build.
> - **Set Up Zones** - group LAN Networks into Firewall Zones by trust level from their Security Audit purposes. Named exceptions allow only their ports, untrusted Zones are kept off the Gateway's SSH and web UI, and the Security Audit checks the result live. Your existing Policies move into the new Zones (where UniFi Network only pauses them), redundant Block Rules are removed, and Isolation Findings link here with **Fix with zones**.
> - **Translate Legacy Rules** - after UniFi Network moves a Site to Zone-Based Firewall, turns its legacy Firewall Rules into Zone Policies and lists the ones it can't translate, which you accept by name.
> - **Re-address Networks** - move LAN Networks to new subnets by a pattern (`10.42.{vlan}.0/24`) or per Network, and every address that depends on them moves too, from Reservations and Local DNS to Firewall Policies and Device static IPs, and a Network Device that doesn't reconnect gets set-inform over SSH. Client Reservations and their Local DNS names move with their Network, where UniFi Network drops them when a subnet changes.
> - **Moving Clients** - the dry run lists Clients with a static address set on the Client itself. **Lower Lease Times** before the move and **Reconnect Clients** after it get Clients onto their new addresses within minutes.
>
> ## Security Audit
>
> - **Fix it for me** on DNS Findings - opens a Change Control Plan with the fix, built on your existing Firewall Rules where it can, so you review it before anything is written.
> - **DoH is checked per Network**, like DoT and DoQ - a partial block reads **Partially Blocked** with the Networks it misses.
> - **Guest and Hotspot Networks are held to the same DNS bar** - UniFi's Hotspot blocks only hold until a guest is authorized, so they no longer count. Expect new DNS Findings on guest Networks; **Allow Guest / Hotspot Public DNS** in the **Security Audit** settings leaves them out.
> - **Gateway Firewall** (Gateway SSH) - the audit checks your Gateway's own firewall against UniFi Network: each WAN and Network in its Zone, every enabled Policy present and no disabled ones, and Automatic Blocking in place.
>
> ## Dashboard
>
> - **Sites** (Multi-Site) says which Site needs you and why: Site Health and its trend, worst first, and each Site's top issue, which opens the page to investigate it. A Firmware Rollout scheduled, running, or just finished shows as a pill.
> - **Signal history behind Cable Modem Stats, ONT Stats, and Cellular Stats** - the last 24 hours of downstream SNR, Rx optical power, or signal quality sits faintly behind the reading.
>
> ## Date & Time
>
> - **Times on each Site's own clock** - pages, charts, Alerts, and the Security Audit PDF use the Site's time zone from its UniFi Console, and name it. Before, they followed the server's (`America/Chicago` on a Docker or Proxmox install that never set `TZ`).
> - **Your own time zone and format** - set your time zone, 12- or 24-hour time, and date order (ISO 8601 included) on your account's **Security** page. A Global Admin sets the defaults in **Settings - Application**.
> - **Fix: Site schedules ran on the server's clock** - on an install whose time zone differs from a Site's, ISP Health read Adaptive SQM's speed test schedule on the server's clock, so those speed tests counted against the ISP score, and Data Usage billing cycles started at the server's midnight.
>
> ## Monitoring
>
> ### Live View
>
> - **Last-hour history behind the ISP, Transit, and Gateway tiles** - RTT, loss, CPU, memory, and temperature sit faintly behind each tile's value.
>
> ### ISP Health
>
> - **Acknowledge a recurring path Finding that can't be pinned on a hop** (Site Admin) - it stays scored but stops raising the banner, until the problem spreads or starts costing points.
> - **Fix: a route change scored as Path Congestion** - a rise in RTT with no loss and steady jitter is a **Path shift** now, with no score impact.
> - **Fix: your own WAN load blamed on your ISP's nearest hop** - when every path slowed under your own load and one far path slowed more, ISP Health showed **Congestion** there and counted it against the score. It reads as **Loaded Latency** now.
>
> ### Network Performance
>
> …

## 2.10.7-1

- Fix `UnauthorizedAccessException` on `/app/data/keys`: chown the real HA
  `/data/{data,ssh-keys,logs}` dirs for upstream’s `app` user. Upstream’s
  `chown -R /app/data` does not follow our persistence symlinks.

## 2.10.7

- First Home Assistant app release wrapping upstream Network Optimizer
  `2.10.7` (`ghcr.io/ozark-connect/network-optimizer`).
- Thin image: official `/entrypoint.sh` preserved; HA options → env.
- Host networking + `NET_RAW` for traceroute / path analysis (upstream
  compose parity).
- Full compose env surface, including `HOST_*` / `REVERSE_PROXIED_*` so
  assigned public URLs work (unlike the minimal LOOHP community add-on).
- Upstream brand icon/logo; track-upstream via GitHub releases.

> Upstream v2.10.7: https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7
