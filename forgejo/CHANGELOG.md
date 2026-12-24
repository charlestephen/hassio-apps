# Changelog

## 17.0.5

- Upgrading from upstream version 17.0.4 -> 17.0.5

> Upstream v17.0.5: https://codeberg.org/forgejo/forgejo/releases/tag/v17.0.5
>
> See https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.5.md

## 17.0.4

- Upgrading from upstream version 17.0.3 -> 17.0.4

> Upstream v17.0.4: https://codeberg.org/forgejo/forgejo/releases/tag/v17.0.4
>
> See https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.4.md

## 17.0.3

- Upgrading from upstream version 17.0.2 -> 17.0.3

> Upstream v17.0.3: https://codeberg.org/forgejo/forgejo/releases/tag/v17.0.3
>
> See https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.3.md

## 17.0.2

- Upgrading from upstream version 17.0.1-6 -> 17.0.2

> Upstream v17.0.2: https://codeberg.org/forgejo/forgejo/releases/tag/v17.0.2
>
> See https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.2.md

## 17.0.1-6

- New `DB_HOST`/`DB_PORT`/`DB_NAME`/`DB_USER`/`DB_PASSWD` options so `DB_TYPE: postgres` can actually be
  configured (previously only the `sqlite3`/`mysql`/`postgres` choice existed, with no way to point it
  anywhere). Defaults to this repository's `postgres` app.
- New `DB_ADMIN_USER`/`DB_ADMIN_PASSWORD` options: when set, the app creates (or updates) the role and
  database on the PostgreSQL app automatically on every start, same pattern as the Authentik app.
- New `USE_PGBOUNCER` option to send Forgejo's own connections through the PgBouncer app once provisioned.
- `DB_TYPE` still defaults to `sqlite3`, so existing installs are unaffected.

## 17.0.1-5

- Security: the app no longer ships a fixed default `SECRET_KEY`. When the option is empty, a random key
  is generated on first start and kept in `/data/secret_key`. Existing installations keep the key they
  have, and a startup warning is logged if it is the old published default; see `DOCS.md` for rotating it.

## 17.0.1-4

- Skip legacy migration when `/addon_configs/<slug>` is the same inode as `/config`.

## 17.0.1-3

- Refresh idempotent legacy migration helpers (comment trim).

## 17.0.1-2

- Fix start failure when `/config` already has files: make legacy
  `addon_configs` migration idempotent (no failing copy/rm under `set -e`).

## 17.0.1-1

- Prefer Supervisor `app_config` map (replaces deprecated `addon_config`).
- One-shot migrate: copy legacy `addon_configs/…_forgejo` into `/config`, then remove that host directory.

## 17.0.1

- Upgrading from upstream version 17.0.0 -> 17.0.1

> Upstream v17.0.1: https://codeberg.org/forgejo/forgejo/releases/tag/v17.0.1
>
> See https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.1.md

## 17.0.0

- Upgrading from upstream version 16.0.6 -> 17.0.0

> Upstream v17.0.0: https://codeberg.org/forgejo/forgejo/releases/tag/v17.0.0
>
> See https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.0.md

## 16.0.6

- Upgrading from upstream version 16.0.5 -> 16.0.6

> Upstream v16.0.6: https://codeberg.org/forgejo/forgejo/releases/tag/v16.0.6
>
> See https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/16.0.6.md

## 16.0.5

- Upgrade Forgejo 16.0.4 -> 16.0.5.

> Upstream v16.0.5: https://codeberg.org/forgejo/forgejo/releases/tag/v16.0.5
>
> See https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/16.0.5.md

## 16.0.4

- Upgrade Forgejo 15.0.4 -> 16.0.4.

## 15.0.4-1

- CI/registry: image now builds via **GitHub Actions** and publishes to
  **GHCR** (`ghcr.io/charlestephen/hassio-addons-forgejo-{arch}`), replacing
  the Forgejo self-hosted runner / private registry pipeline. The image is
  now public, so no registry credentials are needed to install this app.

- Docs: renamed "add-on" → "app" throughout (branding only, no
  functional change).

## 15.0.3.a

- **Expand config UI** — expose 20 new Forgejo options in the HA Configuration
  tab, grouped by category:
  - *Server*: `APP_NAME`, `DOMAIN`, `ROOT_URL`, `HTTP_PORT`
  - *Repository defaults*: `DEFAULT_BRANCH`, `DEFAULT_PRIVATE`,
    `ENABLE_PUSH_CREATE_USER`, `ENABLE_PUSH_CREATE_ORG`
  - *Access control*: `REQUIRE_SIGNIN_VIEW`, `SHOW_REGISTRATION_BUTTON`,
    `DEFAULT_USER_VISIBILITY`
  - *Mailer / SMTP*: `MAILER_ENABLED`, `MAILER_FROM`, `MAILER_SMTP_ADDR`,
    `MAILER_SMTP_PORT`, `MAILER_USER`, `MAILER_PASSWD`, `MAILER_PROTOCOL`
  - *Logging*: `LOG_LEVEL`
  - *Database*: `DB_TYPE`

  All new options carry backward-compatible defaults and are fully optional —
  existing installs continue to boot without any config changes.

- **Fix app.ini template substitution** — the entrypoint now runs `envsubst`
  to render `/etc/templates/app.ini` into `/config/app.ini` on every startup.
  Previously, variables such as `DOMAIN`, `ROOT_URL`, and `REQUIRE_SIGNIN_VIEW`
  appeared in the template but were never substituted (they were undefined at
  render time). Added `gettext` to the `apk add` step to provide `envsubst`.

- **Add `[mailer]` section to `app.ini` template** — SMTP email notifications
  (registration confirmation, password reset, PR/issue activity) now work when
  `MAILER_ENABLED` is set to `true`.

- **Harden entrypoint** (`/usr/bin/entrypoint`):
  - `set -e` so any error aborts startup immediately.
  - `jq -r` for clean, unquoted values from `options.json`.
  - `:=` safe defaults for every variable so older configs (without new keys)
    still boot correctly without manual migration.
  - Pre-create all required subdirectories under `/share/forgejo` and
    `/config` before the `chown` sweep, preventing permission errors on first
    boot with an empty volume.

- **Set `homeassistant: "2026.6.0"`** minimum HA version in `config.yaml`.

- **Update DOCS.md** with a full configuration reference table for every
  exposed option.

- No Forgejo binary change — image version remains 15.0.3.

## 15.0.3

- Update Forgejo from `15.0.2` to `15.0.3`. This upstream point release fixes
  several regressions introduced in 15.0.x: a deadlock when mirroring large
  repositories, an incorrect HTTP 500 on certain pull-request comment edits, and
  a missing index that caused slow pagination on the explore/repos endpoint. No
  app configuration changes. Existing data in `/data` and `/share/forgejo` is
  fully compatible — no migration needed.

## 15.0.2.b

- Grant the AppArmor profile read access to `/init`, the entrypoint and the
  s6 scripts (`ix` → `rix`) so the init system can run under AppArmor enforcement.

## 15.0.2.a

- Refresh the AppArmor profile (`apparmor.txt`) so Forgejo runs confined under
  Home Assistant — covers s6/bashio, `/data` (SQLite), `/config`,
  `/share/forgejo`, SSH and web networking (added `network unix stream`). Set
  `apparmor: false` in the app config to fall back to the default profile if
  needed.

## 15.0.2

- Update Forgejo from 14 to 15.0.2.
- Fix repository storage: the entrypoint now creates and chowns `/share/forgejo`
  (previously `/share/gitea`), which caused Forgejo to crash on first start with
  `mkdir /share/forgejo: permission denied`.
- Publish the image to the private Forgejo registry
  (`ghcr.io/charlestephen/hassio-addons-forgejo-{arch}`).

## 14.0.4

- Add icon.png and logo.png for Home Assistant UI
- Fix init: set to true for proper s6-overlay startup
- Fix /init permission denied error by ensuring execute permission after COPY
- Fix Dockerfile: add missing s6 permission block after COPY rootfs
- Fix config.yaml: correct TZ indentation under options mapping
- Fix AppArmor profile name from gitea to forgejo

## 14.0.3

- Update Forgejo from v11 to v14
- Initial release under new repository structure
