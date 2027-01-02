# Changelog

## 1.0.62

- Upgrading from upstream version 1.0.60 -> 1.0.62

> Upstream v1.0.62: https://github.com/Finsys/dockhand/releases/tag/v1.0.62
>
> ## Before you upgrade
>
> This release changes behaviour you may need to check. Read the [upgrade notes for v1.0.62](https://github.com/Finsys/dockhand/blob/v1.0.62/src/lib/data/upgrade-notes.md#1062) before updating, also on [dockhand.pro](https://dockhand.pro/upgrade-notes.html#v1.0.62).
>
> ## What's new in v1.0.62
>
> - ✨ images list shows and filters Docker Hardened Image status (hardened, ending soon, end of life)
> - ✨ dedicated Docker Hardened Images browser, with catalog filters and per-image supply-chain details
> - ✨ pick the Docker network the backup helper joins, to reach a repo on a user-defined network (#1942)
> - ✨ review a git stack's changes before a manual deploy with git diff
> - ✨ an in-place backup restore of a git stack keeps it linked to its repository (optional, on by default)
> - ✨ set a static IP address on a container's primary network (#1170)
> - ✨ stack containers get the same edit and actions as in the Containers view (#1989, PR#2026, @MagnanGG)
> - ✨ Vaultwarden as a secret provider: bulk pull of a folder or collection and bwv:// references (#2005, PR#2035, @jkoehler11)
> - 🐛 self-update works on hosts that keep the Docker store under a subvolume, such as UGREEN NAS (#2002)
> - 🐛 self-update works on SELinux hosts that run with a label security option (#2003)
> - 🐛 git stacks too large for a Hawser agent now fail with a clear message (#2008)
> - 🐛 the selective-update button is no longer cut off on mobile (#2007)
> - 🐛 locally built images on the containerd image store are no longer checked against a registry (#2009)
> - 🐛 SFTP backups and connection tests work when Dockhand runs as a user with no passwd entry, such as on TrueNAS (#2012)
> - 🐛 git stacks apply an additional env file kept outside the compose or context directory; check its values before updating (#1018)
> - 🐛 Hawser deploys also apply the .env beside the compose file; check its values before updating
> - 🐛 each user's dashboard layout is saved for that user, not shared (#2016)
> - 🐛 start, stop and restart of a git stack keep its additional env file values
> - 🐛 a change to only the additional env file redeploys from webhooks and scheduled syncs
> - 🐛 the git stack view shows variables from the additional env file
> - 🐛 changing a git stack's context directory removes the files the old one put on the host
> - 🐛 deleting a git stack cleans up its stale clone
> - 🐛 copy buttons work over HTTP when other hidden dialogs are on the page (#2023, PR#2024, @golden-willow)
> - 🐛 editing a backup created via the API with all volumes and an empty selection no longer turns off volume backups (#2027, PR#2028, @rmarinchev)
> - 🐛 the stack editor shows why a compose file could not be loaded and blocks saving, instead of opening empty (#2022)
> - ✨ set a container's default terminal shell with a dockhand.shell label (#2036)
> - 🐛 relative volume binds in a compose file with Windows line endings are now translated to host paths properly (#2041)
>
> ## Docker image
>
> ```bash
> docker pull fnsys/dockhand:v1.0.62
> ```
>
> Also available as `fnsys/dockhand:latest`
>
> [View on Docker Hub](https://hub.docker.com/r/fnsys/dockhand)
>
> Upstream v1.0.61: https://github.com/Finsys/dockhand/releases/tag/v1.0.61
>
> ## What's new in v1.0.61
>
> - ✨ view containers, stacks, images, volumes and networks from multiple environments in one view
> - ✨ container and stack backups are enabled by default; set FEAT_BACKUPS_ENABLED=false to turn them off
> - 🐛 batch and scheduled updates no longer fail for containers on the default bridge network with alias (#1957)
> - 🐛 shows the ssh-keygen reason when an SFTP backup private key is rejected (#1981)
> - 🐛 the SSO role-mapping claim field (groups vs roles) is editable in the provider form, for Azure AD app roles
> - 🐛 scheduled and batch updates follow the new image's command and healthcheck (#1985)
> - 🐛 container CPU on Podman matches podman stats instead of reading 10-15x too high (#1975)
> - ✨ faster containers and images lists and shared container stats, for hosts with thousands of containers
> - 🐛 accurate dashboard top containers and CPU tile on hosts with thousands of containers and on Podman
> - 🐛 image pull, push and copy work with a registry saved without https:// (#1990)
> - 🐛 secret values no longer appear in the container recreation diff log during auto-update (#1992)
> - 🐛 compose file content is logged only with LOG_LEVEL=debug
> - 🐛 validate an SFTP backup SSH key when the container runs under a UID not in /etc/passwd, such as on TrueNAS (#1993)
> - 🐛 DISABLE_EVENTS and DISABLE_METRICS work on their own again, and the per-environment activity toggle stops event collection
> - 🐛 notifications show the environment name once, and Telegram keeps its brackets (#2000)
> - 🐛 webhook and Zabbix notification titles include the environment, like the other channels
>
> ## Docker image
>
> ```bash
> docker pull fnsys/dockhand:v1.0.61
> ```
>
> Also available as `fnsys/dockhand:latest`
>
> [View on Docker Hub](https://hub.docker.com/r/fnsys/dockhand)

## 1.0.60

- Upgrading from upstream version 1.0.59 -> 1.0.60

> Upstream v1.0.60: https://github.com/Finsys/dockhand/releases/tag/v1.0.60
>
> ## What's new in v1.0.60
>
> - ✨ re-pull a container's image from the edit modal (#1943, PR#1943, @vgezer)
> - ✨ Bitwarden inline references with bws://<secret-UUID> (PR#1952, @tuvokian)
> - ✨ EXTRA_STACK_ROOTS authorizes stack directories kept outside DATA_DIR (#1964)
> - ✨ prune the Docker build cache from the images page and on a per-environment schedule (#1937)
> - ✨ update a service's image tag in the compose file from the version popup (#1830, PR#1961, @OlliWare)
> - ✨ Italian interface translation
> - ✨ Dutch interface translation
> - 🐛 host CPU is no longer underreported for Hawser edge environments (#1969)
> - 🐛 clears a removed git stack env override from the local .env.dockhand (#1888, PR#1949, @Totopo27)
> - 🐛 marking a variable as secret removes the stale plain-value .env from a Hawser host (#1954)
> - 🐛 batch and scheduled updates no longer fail for containers on the default bridge network (#1957, PR#1958, @raetha)
> - 🐛 newer-version count reflects the installed build, not the pinned tag (#1880)
> - 🐛 serializes concurrent scans of the same scanner type so Trivy no longer fails on database lock errors (#1970)
> - 🐛 an offline Hawser environment no longer floods the log with per-cycle connection errors (#1966, #1739)
> - 🐛 a forced stack removal warns when compose down failed and volumes may be left behind (#1968)
> - 🐛 a stack recreate no longer restarts every container afterwards, which killed network_mode: service dependents mid-startup (#1873)
>
> ## Docker image
>
> ```bash
> docker pull fnsys/dockhand:v1.0.60
> ```
>
> Also available as `fnsys/dockhand:latest`
>
> [View on Docker Hub](https://hub.docker.com/r/fnsys/dockhand)

## 1.0.59

- Upgrading from upstream version 1.0.58 -> 1.0.59

> Upstream v1.0.59: https://github.com/Finsys/dockhand/releases/tag/v1.0.59
>
> ## What's new in v1.0.59
>
> - ✨ vulnerability counts per container, image or stack in one API call (#1916, PR#1923, @raetha)
> - ✨ Bulgarian interface translation (PR#1919, @Bare7a)
> - ✨ Japanese interface translation (PR#1931, @HUNTER-TA)
> - ✨ container updates show on the Activity page (#1864, PR#1865, @peremunoz)
> - 🐛 poll mode no longer misses container events between polls (#1886, PR#1922, @raetha)
> - 🐛 Dockhand's own helper containers (scanners, backup helpers) no longer show in container lists (#1911, PR#1921, @raetha)
> - 🐛 the compose editor shows the variable badge for a ${VAR} that follows escaped $$ (#1926)
> - 🐛 scheduled and batch updates restore a missing compose service alias, so service-name DNS in the stack works again (#1928)
> - 🐛 stack deploys retry an image pull the registry rate-limits, as container updates do (#1551)
> - 🐛 additional permission and environment-variable hardening across settings and compose validation
> - 🐛 update Node.js to 24.22.3 and docker-compose to 5.7.1-r1 for security fixes
>
> ## Docker image
>
> ```bash
> docker pull fnsys/dockhand:v1.0.59
> ```
>
> Also available as `fnsys/dockhand:latest`
>
> [View on Docker Hub](https://hub.docker.com/r/fnsys/dockhand)

## 1.0.58

- Upgrading from upstream version 1.0.57-1 -> 1.0.58

> Upstream v1.0.58: https://github.com/Finsys/dockhand/releases/tag/v1.0.58
>
> ## What's new in v1.0.58
>
> - ✨ DISABLE_FRAME_PROTECTION allows embedding Dockhand in a trusted iframe (#1867)
> - ✨ Korean interface translation (PR#1910, @hw0603)
> - 🐛 self-update starts correctly on podman with cgroup v2 (#1860)
> - 🐛 reject an ssh git url paired with a username/password credential with a clear message (#1862)
> - 🐛 renaming an environment no longer leaves its stacks showing an empty compose file (#1879)
> - 🐛 no false 403 when opened by an address other than ORIGIN (#1878)
> - 🐛 repository stats no longer time out behind a reverse proxy (#1874)
> - 🐛 the disk usage panel no longer starts a new scan on every page load on slow storage (#1891, PR#1893, @elric667)
> - 🐛 image ships docker-compose 5.7.0 and an updated restic, fixing CVE-2026-116591 (#1884)
> - 🐛 stack deploys no longer write .env file contents to the log (#1890, PR#1894, @elric667)
> - 🐛 scheduled updates honour the dockhand.skip.cooldown label instead of failing at the pull (#1895)
> - 🐛 containerd image store: images no longer show as unused after a rebuild (#1896)
> - 🐛 the git stack webhook secret field shows when a secret is already set (#1898)
> - 🐛 the logs panel shows the container it is switched to while streaming is paused (#1889)
> - 🐛 a webhook arriving during a running git sync no longer sends a false git sync failed notification (PR#1899, @Totopo27)
> - 🐛 a running backup no longer writes tens of MB/s to the database (#1914)
> - 🐛 the stack editor no longer shows variables from a SOPS-encrypted env file as missing (#1913)
> - 🐛 hawser edge compose operations honour COMPOSE_TIMEOUT (#1915)
> - 🐛 stacks under a DATA_DIR inside /root are no longer refused as "Compose path is not allowed" (#1912)
>
> ## Docker image
>
> ```bash
> docker pull fnsys/dockhand:v1.0.58
> ```
>
> Also available as `fnsys/dockhand:latest`
>
> [View on Docker Hub](https://hub.docker.com/r/fnsys/dockhand)

## 1.0.57

- First release: Dockhand 1.0.57 using the PostgreSQL app for its database.

## 1.0.57-1

- Forward SIGTERM to the Dockhand entrypoint and exit 0 when it stops. Node exits 143 on SIGTERM, which the Supervisor reports as an error after every stop.
