# Changelog

## 1.8.36

- Upgrading from upstream version 1.8.34 -> 1.8.36

> Upstream v1.8.36: https://github.com/kereis/traefik-certs-dumper/releases/tag/v1.8.36
>
> <!-- Release notes generated using configuration in .github/release.yml at release/1.8.36 -->
>
> ## What's Changed
> ### Dependencies ⬆️⬇️
> * chore: Bump alpine from 3.24.4 to 3.25.0 in /alpine by @dependabot[bot] in https://github.com/kereis/traefik-certs-dumper/pull/391
>
>
> **Full Changelog**: https://github.com/kereis/traefik-certs-dumper/compare/v1.8.35...v1.8.36
>
> Upstream v1.8.35: https://github.com/kereis/traefik-certs-dumper/releases/tag/v1.8.35
>
> <!-- Release notes generated using configuration in .github/release.yml at release/1.8.35 -->
>
> ## What's Changed
> ### Dependencies ⬆️⬇️
> * chore: Bump actions/create-github-app-token from 3.3.0 to 3.4.0 by @dependabot[bot] in https://github.com/kereis/traefik-certs-dumper/pull/388
> * chore: Bump docker from 29.10.0 to 29.10.1 in /docker by @dependabot[bot] in https://github.com/kereis/traefik-certs-dumper/pull/389
>
>
> **Full Changelog**: https://github.com/kereis/traefik-certs-dumper/compare/v1.8.34...v1.8.35

## 1.8.34

- Upgrading from upstream version 1.8.32-3 -> 1.8.34

> Upstream v1.8.34: https://github.com/kereis/traefik-certs-dumper/releases/tag/v1.8.34
>
> <!-- Release notes generated using configuration in .github/release.yml at release/1.8.34 -->
>
> ## What's Changed
> ### Dependencies ⬆️⬇️
> * chore: Bump docker from 29.9.3 to 29.10.0 in /docker by @dependabot[bot] in https://github.com/kereis/traefik-certs-dumper/pull/386
>
>
> **Full Changelog**: https://github.com/kereis/traefik-certs-dumper/compare/v1.8.33...v1.8.34

## 1.8.32

- First release: traefik-certs-dumper 1.8.32, writing certificates to the ssl folder.

## 1.8.32-1

- Fix the app not starting under the Supervisor: the Owner user ID and group ID options no longer have a null default, which the Supervisor rejects as a missing option.

## 1.8.32-2

- Run the image's own `/usr/bin/dump`, patched in place for the output folder, so its Docker healthcheck finds the process. The container was reported unhealthy before.

## 1.8.32-3

- Forward SIGTERM to the dump script and exit 0 when it stops. It ignored SIGTERM as PID 1, so a stop took 10 seconds and ended in an error.
