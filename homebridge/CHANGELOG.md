# Changelog

## 2026-12-31

- Upgrading from upstream version 2026-12-22 -> 2026-12-31

> Upstream 2026-12-31: https://github.com/homebridge/docker-homebridge/releases/tag/2026-12-31
>
> ## Homebridge Docker Image
>
> This Ubuntu Linux-based Docker image allows you to run [Homebridge](https://github.com/homebridge/homebridge), developed by [Nfarina](https://github.com/nfarina), on your home network. Homebridge emulates the iOS HomeKit API, allowing you to integrate smart home devices with Apple Home.
>
> The image supports multiple CPU architectures. Docker automatically pulls a compatible image for your system when one is available.
>
> **Ubuntu 26.04 rollout and 32-bit ARM:** During fall 2026, every Homebridge Docker image except `synology` moves to Ubuntu 26.04, one release stream at a time. Node.js no longer publishes 32-bit builds, so images based on Ubuntu 26.04 no longer include the `arm32v7` (32-bit ARM) architecture. If you run Homebridge in Docker on a 32-bit ARM device, move to a 64-bit (`arm64v8`) OS to keep receiving updates. Images already published stay available under their dated tags.
>
> **The stable image no longer supports 32-bit ARM.** Release [`2026-12-22`](https://github.com/homebridge/docker-homebridge/releases/tag/2026-12-22) was the last `latest` / `ubuntu` image to include `arm32v7`. You can stay on it with `homebridge/homebridge:2026-12-22`, but that tag gets no further updates.
>
> | Image Tag | Architectures | Release Type |
> | :--- | :--- | :--- |
> | `latest`, `ubuntu` | `amd64`, `arm64v8` | Stable |
> | `synology` | `amd64`, `arm32v7`, `arm64v8` | Stable |
> | `beta` | `amd64`, `arm64v8` | Beta |
> | `alpha` | `amd64`, `arm64v8` | Alpha |
> | `legacy` | `amd64`, `arm32v7`*, `arm64v8` | Legacy |
>
> \* `arm32v7` is dropped when that release stream moves to Ubuntu 26.04. `synology` stays on Ubuntu 22.04 and is not part of this rollout.
>
> ### Release Types
>
> - **Stable** (`latest`, `ubuntu`): Stable releases using the latest stable versions of Homebridge and its plugins.
> - **Legacy** (`legacy`): Stable releases using Homebridge 1.x and compatible plugin versions.
> - **Beta** (`beta`): Pre-release versions of Homebridge and the Homebridge UI for testing upcoming features.
> - **Alpha** (`alpha`): Early pre-release versions of Homebridge and the Homebridge UI for development and early testing.
>
> ## Current Package Manifest:
>
> ### Docker.manifest
>
> Homebridge Docker Package Manifest
>
>  Release Version: 2026-12-31
>
>  | Package | Version |
>  |:-------:|:-------:|
>  |Ubuntu|ubuntu:26.04|
>  |ffmpeg for homebridge|v2.2.3|
>  |Homebridge APT Package|v2.0.31|
>  |NodeJS|26.15.1|
>  |Homebridge UI|5.31.0|
>  |Homebridge|2.6.0|
>
>
> ## Package Version Changes
>
> * **ffmpeg-for-homebridge**: Updated from 2.2.2 to 2.2.3
>
> ## Changes Since Previous Release (2026-12-22):
>
> ### Changes in Docker.manifest
> ```diff
> - |Ubuntu|ubuntu:24.04|
> + |Ubuntu|ubuntu:26.04|
> - |ffmpeg for homebridge|v2.2.2|
> + |ffmpeg for homebridge|v2.2.3|
> ```
>
> ### Docker Homebridge Changes
>
> * feat: move the stable image to Ubuntu 26.04 (#1183) (`d742d5f`)

## 2026-12-22

- Upgrading from upstream version 2026-12-11 -> 2026-12-22

> Upstream 2026-12-22: https://github.com/homebridge/docker-homebridge/releases/tag/2026-12-22
>
> ## Homebridge Docker Image
>
> This Ubuntu Linux-based Docker image allows you to run [Homebridge](https://github.com/homebridge/homebridge), developed by [Nfarina](https://github.com/nfarina), on your home network. Homebridge emulates the iOS HomeKit API, allowing you to integrate smart home devices with Apple Home.
>
> The image supports multiple CPU architectures. Docker automatically pulls a compatible image for your system when one is available.
>
> **Ubuntu 26.04 rollout and 32-bit ARM:** During fall 2026, every Homebridge Docker image except `synology` moves to Ubuntu 26.04, one release stream at a time. Node.js no longer publishes 32-bit builds, so images based on Ubuntu 26.04 no longer include the `arm32v7` (32-bit ARM) architecture. If you run Homebridge in Docker on a 32-bit ARM device, move to a 64-bit (`arm64v8`) OS to keep receiving updates. Images already published stay available under their dated tags (for example `2026-10-23`).
>
> | Image Tag | Architectures | Release Type |
> | :--- | :--- | :--- |
> | `latest`, `ubuntu` | `amd64`, `arm32v7`*, `arm64v8` | Stable |
> | `synology` | `amd64`, `arm32v7`, `arm64v8` | Stable |
> | `beta` | `amd64`, `arm64v8` | Beta |
> | `alpha` | `amd64`, `arm64v8` | Alpha |
> | `legacy` | `amd64`, `arm32v7`*, `arm64v8` | Legacy |
>
> \* `arm32v7` is dropped when that release stream moves to Ubuntu 26.04. `synology` stays on Ubuntu 22.04 and is not part of this rollout.
>
> ### Release Types
>
> - **Stable** (`latest`, `ubuntu`): Stable releases using the latest stable versions of Homebridge and its plugins.
> - **Legacy** (`legacy`): Stable releases using Homebridge 1.x and compatible plugin versions.
> - **Beta** (`beta`): Pre-release versions of Homebridge and the Homebridge UI for testing upcoming features.
> - **Alpha** (`alpha`): Early pre-release versions of Homebridge and the Homebridge UI for development and early testing.
>
> ## Current Package Manifest:
>
> ### Docker.manifest
>
> Homebridge Docker Package Manifest
>
>  Release Version: 2026-12-22
>
>  | Package | Version |
>  |:-------:|:-------:|
>  |Ubuntu|ubuntu:24.04|
>  |ffmpeg for homebridge|v2.2.2|
>  |Homebridge APT Package|v2.0.31|
>  |NodeJS|26.15.1|
>  |Homebridge UI|5.31.0|
>  |Homebridge|2.6.0|
>
>
> ## Package Version Changes
>
> * **@homebridge/homebridge-apt-pkg**: Updated from 2.0.30 to 2.0.31
>
> ## Changes Since Previous Release (2026-12-19):
>
> ### Changes in Docker.manifest
> ```diff
> - |Homebridge APT Package|v2.0.30|
> + |Homebridge APT Package|v2.0.31|
> - |Homebridge UI|5.30.2|
> + |Homebridge UI|5.31.0|
> - |Homebridge|2.5.1|
> + |Homebridge|2.6.0|
> ```
>
> ### Docker Homebridge Changes
>
> * No changes to the image scripts since the last stable release
>
> 1 older upstream releases omitted.

## 2026-12-11

- Upgrading from upstream version 2026-12-03 -> 2026-12-11

> Upstream 2026-12-11: https://github.com/homebridge/docker-homebridge/releases/tag/2026-12-11
>
> ## Homebridge Docker Image
>
> This Ubuntu Linux-based Docker image allows you to run [Homebridge](https://github.com/homebridge/homebridge), developed by [Nfarina](https://github.com/nfarina), on your home network. Homebridge emulates the iOS HomeKit API, allowing you to integrate smart home devices with Apple Home.
>
> The image supports multiple CPU architectures. Docker automatically pulls a compatible image for your system when one is available.
>
> **Ubuntu 26.04 rollout and 32-bit ARM:** During fall 2026, every Homebridge Docker image except `synology` moves to Ubuntu 26.04, one release stream at a time. Node.js no longer publishes 32-bit builds, so images based on Ubuntu 26.04 no longer include the `arm32v7` (32-bit ARM) architecture. If you run Homebridge in Docker on a 32-bit ARM device, move to a 64-bit (`arm64v8`) OS to keep receiving updates. Images already published stay available under their dated tags (for example `2026-10-23`).
>
> | Image Tag | Architectures | Release Type |
> | :--- | :--- | :--- |
> | `latest`, `ubuntu` | `amd64`, `arm32v7`*, `arm64v8` | Stable |
> | `synology` | `amd64`, `arm32v7`, `arm64v8` | Stable |
> | `beta` | `amd64`, `arm64v8` | Beta |
> | `alpha` | `amd64`, `arm64v8` | Alpha |
> | `legacy` | `amd64`, `arm32v7`*, `arm64v8` | Legacy |
>
> \* `arm32v7` is dropped when that release stream moves to Ubuntu 26.04. `synology` stays on Ubuntu 22.04 and is not part of this rollout.
>
> ### Release Types
>
> - **Stable** (`latest`, `ubuntu`): Stable releases using the latest stable versions of Homebridge and its plugins.
> - **Legacy** (`legacy`): Stable releases using Homebridge 1.x and compatible plugin versions.
> - **Beta** (`beta`): Pre-release versions of Homebridge and the Homebridge UI for testing upcoming features.
> - **Alpha** (`alpha`): Early pre-release versions of Homebridge and the Homebridge UI for development and early testing.
>
> ## Current Package Manifest:
>
> ### Docker.manifest
>
> Homebridge Docker Package Manifest
>
>  Release Version: 2026-12-11
>
>  | Package | Version |
>  |:-------:|:-------:|
>  |Ubuntu|ubuntu:24.04|
>  |ffmpeg for homebridge|v2.2.2|
>  |Homebridge APT Package|v2.0.29|
>  |NodeJS|26.15.0|
>  |Homebridge UI|5.30.2|
>  |Homebridge|2.5.1|
>
>
> ## Package Version Changes
>
> * **@homebridge/homebridge-apt-pkg**: Updated from 2.0.28 to 2.0.29
>
> ## Changes Since Previous Release (2026-12-03):
>
> ### Changes in Docker.manifest
> ```diff
> - |Homebridge APT Package|v2.0.28|
> + |Homebridge APT Package|v2.0.29|
> - |NodeJS|26.14.0|
> + |NodeJS|26.15.0|
> ```
>
> ### Docker Homebridge Changes
>
> * No changes to the image scripts since the last stable release

## 2026-12-03

- Upgrading from upstream version 2026-11-15 -> 2026-12-03

> Upstream 2026-12-03: https://github.com/homebridge/docker-homebridge/releases/tag/2026-12-03
>
> ## Homebridge Docker Image
>
> This Ubuntu Linux-based Docker image allows you to run [Homebridge](https://github.com/homebridge/homebridge), developed by [Nfarina](https://github.com/nfarina), on your home network. Homebridge emulates the iOS HomeKit API, allowing you to integrate smart home devices with Apple Home.
>
> The image supports multiple CPU architectures. Docker automatically pulls a compatible image for your system when one is available.
>
> **Ubuntu 26.04 rollout and 32-bit ARM:** During fall 2026, every Homebridge Docker image except `synology` moves to Ubuntu 26.04, one release stream at a time. Node.js no longer publishes 32-bit builds, so images based on Ubuntu 26.04 no longer include the `arm32v7` (32-bit ARM) architecture. If you run Homebridge in Docker on a 32-bit ARM device, move to a 64-bit (`arm64v8`) OS to keep receiving updates. Images already published stay available under their dated tags (for example `2026-10-23`).
>
> | Image Tag | Architectures | Release Type |
> | :--- | :--- | :--- |
> | `latest`, `ubuntu` | `amd64`, `arm32v7`*, `arm64v8` | Stable |
> | `synology` | `amd64`, `arm32v7`, `arm64v8` | Stable |
> | `beta` | `amd64`, `arm64v8` | Beta |
> | `alpha` | `amd64`, `arm64v8` | Alpha |
> | `legacy` | `amd64`, `arm32v7`*, `arm64v8` | Legacy |
>
> \* `arm32v7` is dropped when that release stream moves to Ubuntu 26.04. `synology` stays on Ubuntu 22.04 and is not part of this rollout.
>
> ### Release Types
>
> - **Stable** (`latest`, `ubuntu`): Stable releases using the latest stable versions of Homebridge and its plugins.
> - **Legacy** (`legacy`): Stable releases using Homebridge 1.x and compatible plugin versions.
> - **Beta** (`beta`): Pre-release versions of Homebridge and the Homebridge UI for testing upcoming features.
> - **Alpha** (`alpha`): Early pre-release versions of Homebridge and the Homebridge UI for development and early testing.
>
> ## Current Package Manifest:
>
> ### Docker.manifest
>
> Homebridge Docker Package Manifest
>
>  Release Version: 2026-12-03
>
>  | Package | Version |
>  |:-------:|:-------:|
>  |Ubuntu|ubuntu:24.04|
>  |ffmpeg for homebridge|v2.2.2|
>  |Homebridge APT Package|v2.0.28|
>  |NodeJS|26.14.0|
>  |Homebridge UI|5.30.2|
>  |Homebridge|2.5.1|
>
>
> ## Package Version Changes
>
> * **@homebridge/homebridge-apt-pkg**: Updated from 2.0.27 to 2.0.28
>
> ## Changes Since Previous Release (2026-11-30):
>
> ### Changes in Docker.manifest
> ```diff
> - |Homebridge APT Package|v2.0.27|
> + |Homebridge APT Package|v2.0.28|
> - |NodeJS|26.13.1|
> + |NodeJS|26.14.0|
> ```
>
> ### Docker Homebridge Changes
>
> * perf(image): remove vim and logrotate from the image (`dbf00ce`)
> * fix(non-root): give the homebridge user the same uid and gid in every image (`1a98970`)
> * perf(non-root): change file owners only where they are wrong, not on every start (`4857abb`)
> * fix(non-root): give Homebridge the network rights it has on an apt install (`e4af265`)
> * fix(non-root): use an existing group for PGID instead of refusing it (`26d6819`)
> * chore(lint): clear the shellcheck and hadolint notes and add test/lint.sh (`d923f98`)
> * fix(setup): check DSM_HOSTNAME before use and make the volume folder before writing into it (`82ca5b1`)
> * refactor(s6): use dependencies.d folders, wait for avahi and follow the log with tail -F (`f527ec4`)
> * chore: remove unused lines, a Dependabot rule that can not work and trim the build context (`7a90697`)
> * fix(build): stop adding a second source-docker.sh block to source.sh (`84e3c24`)
> * fix: make sudo hb-service start, stop and restart work in the container through s6 (`d07ef75`)
> * fix: put system folders before node_modules/.bin on the PATH of the root start scripts (`3311c93`)
> * perf(image): install only the named packages and drop the desktop tool avahi-discover (`6d34133`)
> * fix(setup): report jq, npm and startup script errors and never install homebridge@latest (`df5a7b3`)
> * fix(setup): keep the user's own .npmrc lines and drop two old npm settings (`0701971`)
> * fix(setup): remove the old UI entry from package.json with one checked jq write (`6588cd1`)
> * fix: remove tzupdate and set the time zone by replacing the /etc/localtime link (`4780110`)
> * fix(build): check s6-overlay by checksum and install homebridge from the signed apt repo (`3ef9136`)
> * feat: stop the container when start-up fails and add a HEALTHCHECK to the image (`dc345f9`)
> * fix: tell two images built on the same day apart and refuse an unasked second build (`0d4f7f0`)
> * fix(setup): stop with a clear error when data is found at /var/lib/homebridge (`630d7ce`)
> * fix(setup): keep a newer Homebridge in the volume unless the release stream changed (`78f822d`)
> * fix(setup): repair a broken package.json from a backup and the installed plugins (`e7c1931`)
> * feat: optionally run the homebridge service as a non-root user (#1123) (`056f98e`)
>
> 1 older upstream releases omitted.

## 2026-11-15

- Upgrading from upstream version 2026-11-10 -> 2026-11-15

> Upstream 2026-11-15: https://github.com/homebridge/docker-homebridge/releases/tag/2026-11-15
>
> ## Homebridge Docker Image
>
> This Ubuntu Linux-based Docker image allows you to run [Homebridge](https://github.com/homebridge/homebridge), developed by [Nfarina](https://github.com/nfarina), on your home network. Homebridge emulates the iOS HomeKit API, allowing you to integrate smart home devices with Apple Home.
>
> The image supports multiple CPU architectures. Docker automatically pulls a compatible image for your system when one is available.
>
> **Ubuntu 26.04 rollout and 32-bit ARM:** During fall 2026, every Homebridge Docker image except `synology` moves to Ubuntu 26.04, one release stream at a time. Node.js no longer publishes 32-bit builds, so images based on Ubuntu 26.04 no longer include the `arm32v7` (32-bit ARM) architecture. If you run Homebridge in Docker on a 32-bit ARM device, move to a 64-bit (`arm64v8`) OS to keep receiving updates. Images already published stay available under their dated tags (for example `2026-10-23`).
>
> | Image Tag | Architectures | Release Type |
> | :--- | :--- | :--- |
> | `latest`, `ubuntu` | `amd64`, `arm32v7`*, `arm64v8` | Stable |
> | `synology` | `amd64`, `arm32v7`, `arm64v8` | Stable |
> | `beta` | `amd64`, `arm32v7`*, `arm64v8` | Beta |
> | `alpha` | `amd64`, `arm64v8` | Alpha |
> | `legacy` | `amd64`, `arm32v7`*, `arm64v8` | Legacy |
>
> \* `arm32v7` is dropped when that release stream moves to Ubuntu 26.04. `synology` stays on Ubuntu 22.04 and is not part of this rollout.
>
> ### Release Types
>
> - **Stable** (`latest`, `ubuntu`): Stable releases using the latest stable versions of Homebridge and its plugins.
> - **Legacy** (`legacy`): Stable releases using Homebridge 1.x and compatible plugin versions.
> - **Beta** (`beta`): Pre-release versions of Homebridge and the Homebridge UI for testing upcoming features.
> - **Alpha** (`alpha`): Early pre-release versions of Homebridge and the Homebridge UI for development and early testing.
>
> ## Current Package Manifest:
>
> ### Docker.manifest
>
> Homebridge Docker Package Manifest
>
>  Release Version: 2026-11-15
>
>  | Package | Version |
>  |:-------:|:-------:|
>  |Ubuntu|ubuntu:24.04|
>  |ffmpeg for homebridge|v2.2.2|
>  |Homebridge APT Package|v2.0.26|
>  |NodeJS|26.13.1|
>  |Homebridge UI|5.30.1|
>  |Homebridge|2.5.0|
>
>
> ## Docker Build Instruction Changes
>
> * **@homebridge/homebridge-apt-pkg**: Updated from 2.0.25 to 2.0.26
>
> ## Changes Since Previous Release (2026-11-13):
>
> ### Changes in Docker.manifest
> ```diff
> - |Homebridge APT Package|v2.0.25|
> + |Homebridge APT Package|v2.0.26|
> - |Homebridge UI|5.30.0|
> + |Homebridge UI|5.30.1|
> ```
>
> ### Docker Homebridge Changes
> ### Code Changes
>
> * STABLE: Update stable dependencies in . (`569c5f0`)
> * ALPHA: Update alpha dependencies in alpha (`e3b969b`)
> * SYNOLOGY: Update synology dependencies in synology (`c420ba0`)
> * LEGACY: Update legacy dependencies in legacy (`71da829`)
> * ALPHA: Update alpha dependencies in alpha (`8b77b36`)
> * BETA: Update beta dependencies in beta (`2f26a5d`)
>
> 1 older upstream releases omitted.

## 2026-11-10

- Upgrading from upstream version 2026-11-02-5 -> 2026-11-10

> Upstream 2026-11-10: https://github.com/homebridge/docker-homebridge/releases/tag/2026-11-10
>
> ## Homebridge Docker Image
>
> This Ubuntu Linux-based Docker image allows you to run [Homebridge](https://github.com/homebridge/homebridge), developed by [Nfarina](https://github.com/nfarina), on your home network. Homebridge emulates the iOS HomeKit API, allowing you to integrate smart home devices with Apple Home.
>
> The image supports multiple CPU architectures. Docker automatically pulls a compatible image for your system when one is available.
>
> **Ubuntu 26.04 rollout and 32-bit ARM:** During fall 2026, every Homebridge Docker image except `synology` moves to Ubuntu 26.04, one release stream at a time. Node.js no longer publishes 32-bit builds, so images based on Ubuntu 26.04 no longer include the `arm32v7` (32-bit ARM) architecture. If you run Homebridge in Docker on a 32-bit ARM device, move to a 64-bit (`arm64v8`) OS to keep receiving updates. Images already published stay available under their dated tags (for example `2026-10-23`).
>
> | Image Tag | Architectures | Release Type |
> | :--- | :--- | :--- |
> | `latest`, `ubuntu` | `amd64`, `arm32v7`*, `arm64v8` | Stable |
> | `synology` | `amd64`, `arm32v7`, `arm64v8` | Stable |
> | `beta` | `amd64`, `arm32v7`*, `arm64v8` | Beta |
> | `alpha` | `amd64`, `arm64v8` | Alpha |
> | `legacy` | `amd64`, `arm32v7`*, `arm64v8` | Legacy |
>
> \* `arm32v7` is dropped when that release stream moves to Ubuntu 26.04. `synology` stays on Ubuntu 22.04 and is not part of this rollout.
>
> ### Release Types
>
> - **Stable** (`latest`, `ubuntu`): Stable releases using the latest stable versions of Homebridge and its plugins.
> - **Legacy** (`legacy`): Stable releases using Homebridge 1.x and compatible plugin versions.
> - **Beta** (`beta`): Pre-release versions of Homebridge and the Homebridge UI for testing upcoming features.
> - **Alpha** (`alpha`): Early pre-release versions of Homebridge and the Homebridge UI for development and early testing.
>
> ## Current Package Manifest:
>
> ### Docker.manifest
>
> Homebridge Docker Package Manifest
>
>  Release Version: 2026-11-10
>
>  | Package | Version |
>  |:-------:|:-------:|
>  |Ubuntu|ubuntu:24.04|
>  |ffmpeg for homebridge|v2.2.2|
>  |Homebridge APT Package|v2.0.24|
>  |NodeJS|26.13.0|
>  |Homebridge UI|5.30.0|
>  |Homebridge|2.5.0|
>
>
> ## Docker Build Instruction Changes
>
> * **@homebridge/homebridge-apt-pkg**: Updated from 2.0.23 to 2.0.24
>
> ## Changes Since Previous Release (2026-11-02):
>
> ### Changes in Docker.manifest
> ```diff
> - |Homebridge APT Package|v2.0.23|
> + |Homebridge APT Package|v2.0.24|
> - |NodeJS|24.22.2|
> + |NodeJS|26.13.0|
> ```
>
> ### Docker Homebridge Changes
> ### Code Changes
>
> * Update stable dependencies in . (#1167) (`37ff4d2`)
> * Update alpha dependencies in alpha (#1166) (`bb70670`)
> * Update alpha dependencies in alpha (#1165) (`7fefa6c`)
> * Update beta dependencies in beta (#1163) (`9879e22`)
> * Update package.json (`c78cf18`)
> * Update alpha dependencies in alpha (#1162) (`686093b`)
> * Update legacy dependencies in legacy (#1161) (`6d9c443`)
> * Update alpha dependencies in alpha (#1160) (`2c6ba6f`)
> * Update beta dependencies in beta (#1159) (`d6164b7`)
> * Update synology dependencies in synology (#1158) (`b1b0af3`)
> * Update legacy dependencies in legacy (#1157) (`7345ef2`)
> * Update alpha dependencies in alpha (#1156) (`d9c6498`)
> * Update beta dependencies in beta (#1155) (`2d261e0`)

## 2026-11-02-5

- Guard the layout-migration `rm -rf` with `${STORE:?}` so it can never expand to `/`. No behaviour change.

## 2026-11-02-4

- `webui` uses `[PROTO:https]` with an `https` bool (default false) so Open Web UI is http unless TLS is enabled.

## 2026-11-02-3

- Persist like upstream Docker: Supervisor `data` mounts at `/homebridge`
  (`map.path`). Drops the `/data/homebridge` bind-mount and `SYS_ADMIN`
  (fixes state reset when the bind did not stick across HA restarts).
- Migrates nested `homebridge/homebridge/` from the -1/-2 layout on start.

## 2026-11-02-2

- Mount `/ssl` and add **HTTPS certificate/key file** options so Config UI
  TLS can be set from `/ssl/...` before first boot (written into
  `config.json`).
- Fix mDNS: default `enable_avahi` to off and set `host_dbus: true`. With
  host networking, in-container Avahi collides with the host
  (“another mdns processor on the same host”); HAP should use host Avahi
  over D-Bus instead.

## 2026-11-02-1

- Fix start crash: upstream `VOLUME /homebridge` cannot be `rm`/`symlink`’d
  (`Device or resource busy`). Persist on HA at `/data/homebridge` and
  bind-mount that over upstream’s path (`SYS_ADMIN`; turn Protection mode
  off if Supervisor prompts).

## 2026-11-02

- First Home Assistant app release wrapping official
  [`homebridge/homebridge:2026-11-02`](https://github.com/homebridge/docker-homebridge).
- Host networking, `/data` → `/homebridge`, `exec /init`. Options: `tz`,
  `enable_avahi`, `env_vars`. Upstream tracked via dated stable tags.

> Upstream 2026-11-02: https://github.com/homebridge/docker-homebridge/releases
