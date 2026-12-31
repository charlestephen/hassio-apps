# Changelog

## 3.6.0

- Upgrading from upstream version 3.1.0 -> 3.6.0

> Upstream v3.6.0: https://github.com/pocket-id/pocket-id/releases/tag/v3.6.0
>
> ### Features
>
> - add ability to move to a new domain without losing passkeys ([\#2084](https://github.com/pocket-id/pocket-id/pull/2084) by @stonith404)
> - add support for token exchange (RFC 8693) ([814315d](https://github.com/pocket-id/pocket-id/commit/814315de3750e417c1429872d446c23608409404) by @stonith404)
> - add squircle corners option ([\#2070](https://github.com/pocket-id/pocket-id/pull/2070) by @cnbrown04)
> - add link previews ([f553c6b](https://github.com/pocket-id/pocket-id/commit/f553c6b08468c1859fb1fc8e679df55111991fc8) by @stonith404)
> - add square logo for home screens and link previews ([92da679](https://github.com/pocket-id/pocket-id/commit/92da679e76cd88542ca03f083e022e29a5a753c9) by @stonith404)
>
> ### Bug Fixes
>
> - failed page loads could crash the server ([9980e83](https://github.com/pocket-id/pocket-id/commit/9980e8375bd12975f3d979a46fc1bfcdfecc89c7) by @stonith404)
> - unpack each frontend asset only once ([1ed9fe8](https://github.com/pocket-id/pocket-id/commit/1ed9fe857e2472e1bf9e0e88382a44cb84285d5d) by @stonith404)
> - refuse form submissions from signed-out browsers too ([a440332](https://github.com/pocket-id/pocket-id/commit/a44033264121692856a1446ab9c5f1c73c501bca) by @stonith404)
> - refuse huge RSA keys in federated client assertions ([4b2a439](https://github.com/pocket-id/pocket-id/commit/4b2a4392ca19ec607bac8dcf2f854eedafe3a11b) by @stonith404)
> - logout with an outdated ID token didn't end the grant ([9caac2f](https://github.com/pocket-id/pocket-id/commit/9caac2f1052f1982f6836be188953415c4fcc157) by @stonith404)
> - name metadata document clients by their host on the sign-out page ([0e59d40](https://github.com/pocket-id/pocket-id/commit/0e59d40c667555aca29dcfb32f44eca66890a4b9) by @stonith404)
> - adding many groups to a client could block all writes ([b39727f](https://github.com/pocket-id/pocket-id/commit/b39727ff5c333e5e145bfd943466f0c9faa80e7c) by @stonith404)
> - a consent revoked during sign-in was granted again without asking ([f30c59a](https://github.com/pocket-id/pocket-id/commit/f30c59a726ea4d139a6d9105c3d930eab49f41d6) by @stonith404)
> - bound the stored size of every authorization request ([fc86950](https://github.com/pocket-id/pocket-id/commit/fc86950f369e36cab5e7bfe5ae339252ec52b798) by @stonith404)
> - refuse a grant when its session ended while the request was held open ([90c52b3](https://github.com/pocket-id/pocket-id/commit/90c52b328adcea4ed10430ec8f07112199578413) by @stonith404)
> - a deselected scope was granted again on the next sign-in ([e64a9d3](https://github.com/pocket-id/pocket-id/commit/e64a9d3120b27f43c9d68e36d60b48e548e93780) by @stonith404)
> - announce a session only once when a client's access is revoked ([6635b47](https://github.com/pocket-id/pocket-id/commit/6635b4708dac4b0fdb152483529fd7a6ef24ec27) by @stonith404)
> - limit the number of sessions per user ([0061245](https://github.com/pocket-id/pocket-id/commit/006124540929799fd68bb4f5120cb61a5aa4945c) by @stonith404)
> - delete login codes before ending the sessions when signing out everywhere ([ca6ed02](https://github.com/pocket-id/pocket-id/commit/ca6ed02c2a76631b36a851e591d2e4f00476c0e2) by @stonith404)
> - leave chosen text out of sign-in emails to unconfirmed addresses ([f15fdb4](https://github.com/pocket-id/pocket-id/commit/f15fdb45c657158786317e05653d0cac0970cda6) by @stonith404)
> - leave chosen text out of API key expiry emails to unconfirmed addresses ([1bc7599](https://github.com/pocket-id/pocket-id/commit/1bc75992c13ec6318c250e0cbd0ef767e5eb405d) by @stonith404)
> - config:write could choose the groups and claims of new accounts ([8ca88ae](https://github.com/pocket-id/pocket-id/commit/8ca88ae311a74e84c29b56156e28c8b18baba3d0) by @stonith404)
> - limit the number of custom claims per user and group ([fc0e7ac](https://github.com/pocket-id/pocket-id/commit/fc0e7acdc59aa30435666e635f75be5c7520d054) by @stonith404)
> - refuse overlong resource IDs from SCIM providers ([ac62b7b](https://github.com/pocket-id/pocket-id/commit/ac62b7b0e7a3bf0a39fe5f3f6b1c27f6c2acef58) by @stonith404)
> - pressing Enter quickly could confirm a page that just came to the front ([74bc668](https://github.com/pocket-id/pocket-id/commit/74bc66866b629687fa0d7ecaed92fc9526efeb04) by @stonith404)
> - guard the sign-out pages against double clickjacking ([0a08367](https://github.com/pocket-id/pocket-id/commit/0a083679014c6ac93d430b6b84d550c2621cb676) by @stonith404)
> - drop unpacked frontend assets from memory after ten minutes ([2e42873](https://github.com/pocket-id/pocket-id/commit/2e4287365b1d7a87f0230c439928d0785aa6a24a) by @stonith404)
> - API keys and app tokens could turn on emailed login codes ([248a153](https://github.com/pocket-id/pocket-id/commit/248a153abda9426ecc75d2db6306b96307af1f7b) by @stonith404)
> - client secrets of authorization requests were stored without a size limit ([a1cc49e](https://github.com/pocket-id/pocket-id/commit/a1cc49e23509ede657a9d0ab5df1666e178d298c) by @stonith404)
> - an email link could verify a lookalike address on Postgres ([0846d76](https://github.com/pocket-id/pocket-id/commit/0846d76837bfcd0e810ab437608e9bc2391aa16b) by @stonith404)
> - refuse grants of clients the user no longer authorizes ([b9bc7e1](https://github.com/pocket-id/pocket-id/commit/b9bc7e1a7c2946699a82f63b652cadd4e4d019d6) by @stonith404)
> - limit the total size of custom claims per user and group ([d4f2882](https://github.com/pocket-id/pocket-id/commit/d4f2882086bb31102d476c8df2333b0ee0bcca5f) by @stonith404)
> - refuse JPEG images that take seconds to decode ([34688b3](https://github.com/pocket-id/pocket-id/commit/34688b31f3ffc0f68b8de5310d900479d4014028) by @stonith404)
> - canceled requests skipped the rate limit of another replica ([c984011](https://github.com/pocket-id/pocket-id/commit/c984011788f7fcf0c9a89233dc461aa2b9034373) by @stonith404)
> - API keys and app tokens could turn off sign-in notifications ([9277fa1](https://github.com/pocket-id/pocket-id/commit/9277fa178a55748175cb4b6b789c3253cfb76300) by @stonith404)
> - check max_age again when an interaction is resumed ([631c9d5](https://github.com/pocket-id/pocket-id/commit/631c9d5d08d3ecaa47962897c12f4060e0034342) by @stonith404)
> - warn that key rotation can't stop replicas with a standalone Francis runtime ([7cdeb55](https://github.com/pocket-id/pocket-id/commit/7cdeb554068cb087d688aac7e51b3e3c0fa168de) by @stonith404)
> - remove every metadata chunk from PNG images ([8c864d4](https://github.com/pocket-id/pocket-id/commit/8c864d4f7d0b193f06e46945f506f77514b18ef1) by @stonith404)
> - leave the query out of traces ([143466b](https://github.com/pocket-id/pocket-id/commit/143466b6b7c51114ace11ece9c8fb660e9ea52b2) by @stonith404)
> - stop waiting for clients that don't read their response ([b9a55fd](https://github.com/pocket-id/pocket-id/commit/b9a55fd78924f4cc2e34befd5dcbe5207d7e86c5) by @stonith404)
> - name metadata document clients by their host in the tab title of the sign-in page ([8016b4d](https://github.com/pocket-id/pocket-id/commit/8016b4dce7319206c6730e100b0ab62ecb7b9241) by @stonith404)
> - label metadata document clients wherever admins pick or list clients ([00fc51d](https://github.com/pocket-id/pocket-id/commit/00fc51dcc3667ad06bdafdef603ab1370bc50984) by @stonith404)
> - offer all supported image formats in the background and logo pickers ([bcf5675](https://github.com/pocket-id/pocket-id/commit/bcf5675e12392bf80024861a649a54e9146b33d1) by @stonith404)
> - clean up the device code from the verification link ([\#2086](https://github.com/pocket-id/pocket-id/pull/2086) by @tcoenraad)
> - make QR codes easier to scan ([fadfb95](https://github.com/pocket-id/pocket-id/commit/fadfb95460bf79f8d537e7cccfcbfe5349bbaae3) by @stonith404)
> - passkey registration with security keys fails in Firefox on Windows ([8c9b20d](https://github.com/pocket-id/pocket-id/commit/8c9b20d1b00269610c87fd4727a25d79d420ed43) by @stonith404)
>
> ### Documentation
>
> - clean up contribution section in README ([8f79287](https://github.com/pocket-id/pocket-id/commit/8f7928784f3f50e5130803fc8f71813861241fa4) by @stonith404)
>
> ### Other
>
> - replace deprecated Svelte `{@const}` tags with `{const}` ([\#2079](https://github.com/pocket-id/pocket-id/pull/2079) by @kmendell)
> - raise the minimum Svelte and SvelteKit versions ([d57ebd5](https://github.com/pocket-id/pocket-id/commit/d57ebd52a92e84f43b32f44de634d3862abcfce2) by @stonith404)
> - replace deprecated Svelte and SvelteKit syntax ([a0b2af9](https://github.com/pocket-id/pocket-id/commit/a0b2af9c0c6ccd85c736c39c55bdc661d6a6572a) by @stonith404)
> - modernize Go code with go fix ([dfa0452](https://github.com/pocket-id/pocket-id/commit/dfa0452c7405072188c05b2a8bbacec5117a5e5a) by @stonith404)
> - refuse translations with links that the English text doesn't have ([a0f03ce](https://github.com/pocket-id/pocket-id/commit/a0f03ce6b6a69514e45cd3ab8bf2f7a820cfce95) by @stonith404)
> - fix session limit test on Windows ([daaaf7a](https://github.com/pocket-id/pocket-id/commit/daaaf7a1ec6c7ed8d1de9282b4532367b0402934) by @stonith404)
> - shorten the metadata document label to CIMD ([b3e943b](https://github.com/pocket-id/pocket-id/commit/b3e943b49f02bd509a7fd869d14fd947d258a8ad) by @stonith404)
> - update dependencies ([c886890](https://github.com/pocket-id/pocket-id/commit/c886890794f17337bcf85fd96a6d372bf24fd926) by @stonith404)
>
> **Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v3.5.0...v3.6.0
>
> Upstream v3.2.0: https://github.com/pocket-id/pocket-id/releases/tag/v3.2.0
>
> > [!WARNING]  
> > Coming from v2? v3 has some breaking changes, please follow the [migration guide](https://pocket-id.org/docs/setup/upgrade-to-v3).
>
> ### Features
>
> - end the session after a sign-in without staying signed in ([7f4243e](https://github.com/pocket-id/pocket-id/commit/7f4243ea6a1bda181994afc51878f0112418332c) by @stonith404)
> - add a switch to sync SCIM users without groups ([439dd9d](https://github.com/pocket-id/pocket-id/commit/439dd9dcd9b8eb866c2a383b150dc8d192f9da23) by @stonith404)
> - show up to 12 apps as tiles on My apps ([8635a64](https://github.com/pocket-id/pocket-id/commit/8635a64ca8f9599661c83f8d08283b0736aa3988) by @stonith404)
>
> ### Bug Fixes
>
> - show the update banner only for a newer release ([1021118](https://github.com/pocket-id/pocket-id/commit/10211186e9b22e9a1ef112e3f2bc43371ce48b20) by @stonith404)
> - send SCIM emails with the work type ([011d983](https://github.com/pocket-id/pocket-id/commit/011d983b5ba105c4ac0ea3624760c9c82a8ad93d) by @stonith404)
> - reject API access a client can't hold instead of dropping it ([7126aef](https://github.com/pocket-id/pocket-id/commit/7126aef69e6d4c75c05af5e10feaa5b583d5ad3f) by @stonith404)
> - passkey registration fails in Firefox on Windows ([aa7a8ad](https://github.com/pocket-id/pocket-id/commit/aa7a8adf8b743de642030686a15563489639aca3) by @stonith404)
> - hide the passkey warning from users who get login codes by email ([fc4337d](https://github.com/pocket-id/pocket-id/commit/fc4337d4fd98d4567fb848a7fea223244ab76bae) by @stonith404)
>
> ### Other
>
> - keep translations of changed source strings in Crowdin ([43b08a6](https://github.com/pocket-id/pocket-id/commit/43b08a694b3ae1a1194b1afc34eedad1203c4566) by @stonith404)
> - start the Crowdin translation sync job after uploading sources ([18c3e43](https://github.com/pocket-id/pocket-id/commit/18c3e4374e94068aa4c5d19a6037823e68ea3f44) by @stonith404)
> - log successful email sends at debug level ([20e15ec](https://github.com/pocket-id/pocket-id/commit/20e15ecce6d205e7afe3d0f311809ddc2459799c) by @stonith404)
> - add Slovenian language files ([f35a1fb](https://github.com/pocket-id/pocket-id/commit/f35a1fb8a07b376d61d15e512c4adba2a870ce67) by @stonith404)
> - add Croatian language files ([6b6dcb9](https://github.com/pocket-id/pocket-id/commit/6b6dcb91417aaff8f47f74ef9f5a254c698aa1eb) by @stonith404)
> - reset the SCIM test server between e2e tests ([bdd6fa1](https://github.com/pocket-id/pocket-id/commit/bdd6fa1567de686f7d962609d20e1416c71661dd) by @stonith404)
>
> **Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v3.1.0...v3.2.0
>
> 3 older upstream releases omitted.

## 3.1.0

- Upgrading from upstream version 3.0.0 -> 3.1.0

> Upstream v3.1.0: https://github.com/pocket-id/pocket-id/releases/tag/v3.1.0
>
> > [!WARNING]  
> > Coming from v2? v3 has some breaking changes, please follow the [migration guide](https://pocket-id.org/docs/setup/upgrade-to-v3).
>
> ### Features
>
> - let people dismiss the backup passkey reminder and environment notices ([96497d2](https://github.com/pocket-id/pocket-id/commit/96497d20472480043f99ae945414a0362cab35ee) by @stonith404)
> - fold several banners into one line that opens into the list ([77378d3](https://github.com/pocket-id/pocket-id/commit/77378d314ad93f4d4eace1230dbd5fcfe93c7f4c) by @stonith404)
> - set application images from a URL ([06e9693](https://github.com/pocket-id/pocket-id/commit/06e96937a0f5fb3910d0e175fc8dbe3092825963) by @stonith404)
> - make the pinned apps and launch URL hints on My apps dismissible ([c2e871e](https://github.com/pocket-id/pocket-id/commit/c2e871efa7e3d3c885162fd41e7b7f5a50e9fc67) by @stonith404)
> - add a client_groups scope and claim source for the groups a client allows ([69a3775](https://github.com/pocket-id/pocket-id/commit/69a37756a4886fedc7f349bf5aa3950aaae5a601) by @stonith404)
> - set application images and the title font from files with environment variables ([e871973](https://github.com/pocket-id/pocket-id/commit/e871973cc82888d5181b6b66ec7353e3e57670d0) by @stonith404)
> - add passkey-endpoints JSON ([\#1950](https://github.com/pocket-id/pocket-id/pull/1950) by @michaelbeaumont)
>
> ### Bug Fixes
>
> - explain that an unpacked upgrade tool must be the original .gz file ([5f5beca](https://github.com/pocket-id/pocket-id/commit/5f5becaa5b4ce6e3c5af5724fa5ace0d9728109a) by @stonith404)
> - scale small tile corners with the corner radius setting ([bf2237d](https://github.com/pocket-id/pocket-id/commit/bf2237df525990c8d2a43da03721cbcd22aba38e) by @stonith404)
> - give upgrade tool errors a hint that matches the failure ([9ed63af](https://github.com/pocket-id/pocket-id/commit/9ed63af60dbd0fa645aa3c0cf88f4a9ddc94e3df) by @stonith404)
> - show clients that only have a dark logo on My apps ([3885cd8](https://github.com/pocket-id/pocket-id/commit/3885cd8180ec50ab9c0658f997bf1491e31301f3) by @stonith404)
> - fall back to display name or username in the My apps greeting ([\#1986](https://github.com/pocket-id/pocket-id/pull/1986) by @n624-dev)
> - remove trailing ellipses from button and action labels ([\#1995](https://github.com/pocket-id/pocket-id/pull/1995) by @kmendell)
> - passkey registration fails in Firefox on macOS ([7bd9810](https://github.com/pocket-id/pocket-id/commit/7bd98107f29547ed8ce1b05ee6a17f5b8658f6f1) by @stonith404)
> - focus the primary action on every sign-in step ([5aa9a9d](https://github.com/pocket-id/pocket-id/commit/5aa9a9de50e0dd505f0cf14365d769f78fc70563) by @stonith404)
> - accept punycode and internationalized email addresses ([7940224](https://github.com/pocket-id/pocket-id/commit/79402249c6963c76ca557993179355eca66128c1) by @stonith404)
> - show Active in the users table status column for active users ([b490610](https://github.com/pocket-id/pocket-id/commit/b490610d27d1519ff33466ac422908a0e48e94ed) by @stonith404)
> - shrink a long application name to fit instead of truncating it ([9bb90b3](https://github.com/pocket-id/pocket-id/commit/9bb90b31c1176333d4c4ed3ac9fab86adc4f69a1) by @stonith404)
> - keep custom range date inputs inside the date filter popover on iOS ([\#1981](https://github.com/pocket-id/pocket-id/pull/1981) by @MartinReisinger)
> - hide the MCP server menu item when API keys and CIMD are disabled ([34b8ba1](https://github.com/pocket-id/pocket-id/commit/34b8ba17fb72efc43a81449dc4c2001f9eb2c5b3) by @stonith404)
>
> ### Documentation
>
> - update Screenshots in README ([6614cd7](https://github.com/pocket-id/pocket-id/commit/6614cd7f0fb8db307b5da7d2714b05b10c4df29e) by @stonith404)
>
> ### Other
>
> - publish the UI package from a GitHub-hosted runner ([6c2b9a1](https://github.com/pocket-id/pocket-id/commit/6c2b9a1b3a8decba7a0a3493a208421c0dc23b2a) by @stonith404)
> - bump voidzero-dev/vite-plus from 1.8.0 to 1.10.0 in /docker in the all-dependencies group across 1 directory ([\#1975](https://github.com/pocket-id/pocket-id/pull/1975) by @dependabot\[bot\])
> - bump the all-dependencies group in /backend with 8 updates ([\#1974](https://github.com/pocket-id/pocket-id/pull/1974) by @dependabot\[bot\])
> - bump the all-dependencies group with 3 updates ([\#1973](https://github.com/pocket-id/pocket-id/pull/1973) by @dependabot\[bot\])
> - bump the all-dependencies group with 17 updates ([\#1976](https://github.com/pocket-id/pocket-id/pull/1976) by @dependabot\[bot\])
> - upgrade francis to 0.4.0 ([\#1993](https://github.com/pocket-id/pocket-id/pull/1993) by @ItalyPaleAle)
>
> **Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v3.0.0...v3.1.0

## 3.0.0

- Upgrading from upstream version 2.19.3-1 -> 3.0.0

> Upstream v3.0.0: https://github.com/pocket-id/pocket-id/releases/tag/v3.0.0
>
> Pocket ID v3 is here, and it's a big one. Almost every screen got redesigned, and Pocket ID learned a bunch of things it couldn't do before.
>
> For the full tour, read the blog post: **[What's new in Pocket ID v3](https://pocket-id.org/blog/pocket-id-v3)**.
>
> This is a major release, so some things work differently now. Please read the breaking changes below before you upgrade – or better yet, follow the **[upgrade guide](https://pocket-id.org/docs/setup/upgrade-to-v3)**, which shows only the changes that affect your setup.
>
> ## ⚠️ Before you upgrade
>
> This is a major release, and some things work differently now. The **[upgrade guide](https://pocket-id.org/docs/setup/upgrade-to-v3)** asks a few questions about your setup and shows only the changes that affect you, so please read it before you upgrade.
>
> The short version:
>
> - **`latest` is v3 now.** If you pull `latest`, or an auto-updater follows it, your next update is this upgrade – backup or not. Pin Pocket ID to a major version like `v2` or `v3`.
> - **Take a backup.** There's no way back from v3 to v2 except restoring it.
> - **Check the guide** if you run Pocket ID in Docker, use SQLite, set app settings as environment variables, send emails, have plain `http://` callback URLs, call the Pocket ID API or use custom claims.
>
> ## ✨ Highlights
>
> The [blog post](https://pocket-id.org/blog/pocket-id-v3) has the screenshots. Here's the short version.
>
> - **A whole new look.** The sign-in page, **My apps**, your account and even the emails were redrawn. Pick one of four layouts – Sidebar, Top bar, Backdrop or Classic, the look of Pocket ID 2 – then set your colors, title font, text size and corners. Pinned apps now come with you to every browser.
> - **See where you're signed in.** **Activity → Devices** lists every browser you're signed in on, and you can sign any of them out. Admins get **Sign out everywhere** for a lost or stolen phone. Signing out now reaches your apps too, and in browsers that support device-bound sessions, a stolen session cookie stops working within about ten minutes.
> - **Only what you need.** A fresh install shows the basics. Eight extras, from LDAP sync to API keys, stay hidden until you turn them on under **Administration → Configuration → Features**.
> - **Pocket ID's own API works with OAuth.** An app can sign you in and call the Pocket ID API for you, no API key needed. The UI components are on npm as [`@pocket-id/ui`](https://www.npmjs.com/package/@pocket-id/ui), so your own dashboard can look just like Pocket ID.
> - **A built-in MCP server.** Connect your AI assistant and ask it to add Alex to the Family group. See the [MCP server guide](https://pocket-id.org/docs/guides/mcp).
> - **Pocket ID as code.** There's now an official [Terraform provider](https://pocket-id.org/docs/guides/terraform), started by [@Trozz](https://github.com/Trozz).
> - **High availability.** Run several replicas on Postgres with `HA_ENABLED`, and install it with the new official Helm chart. See [High availability](https://pocket-id.org/docs/advanced/high-availability).
>
> ## 🧩 A few more things
>
> - Arabic, with a right-to-left layout to match.
> - Emails go out in the language of the person who gets them.
> - Admins can send signup links by email.
> - Admins can disable a client, turn off the device code flow for a single client, and add notes to clients and groups.
> - Clients and APIs can choose the algorithm that signs their tokens.
> - Custom scopes let an app ask for extra claims by name, and claim mappings decide which claims apps get, and in which token.
> - API keys can be scoped, and rotated with a grace period.
> - Changes to who has admin access ask for a passkey first.
> - The audit log records more events, lets you choose its columns, and can be forwarded to a SIEM.
> - A command palette.
> - Docker images for `linux/arm/v7`.
> - "OIDC clients" are now just "Clients".
>
> ## 🔒 Security
>
> v3 also comes with a lot of security fixes and hardening. A few of them:
>
> - Login codes and signup tokens are stored as hashes, and secret settings are encrypted in the database.
> - Saved SMTP and LDAP passwords and the SCIM token are never returned by the API, and tokens stay out of request logs and traces.
> - Emailed login codes stop working once the email address changes.
> - Access tokens of disabled or group-removed users are rejected at userinfo and introspection.
> - Uploaded SVGs can't run scripts when opened directly.
> - Pocket ID sends `Strict-Transport-Security` when `APP_URL` uses HTTPS.
> - IPv6 clients are rate limited by their /64.
>
> <details>
> <summary>Full changelog</summary>
>
> ### Features
>
> - add v3 design tokens, fonts and color themes ([0161f16](https://github.com/pocket-id/pocket-id/commit/0161f160f98fcc50a93671ad24e5ce65cac3bce3) by @stonith404)
> - add optional features with an enabledFeatures setting ([b5af74d](https://github.com/pocket-id/pocket-id/commit/b5af74d9150e67bdd53b713e5457ce6a204dd2c2) by @stonith404)
> - add v3 app shell with sidebar, rail and phone navigation ([d9758e2](https://github.com/pocket-id/pocket-id/commit/d9758e21af4f9c0637a6dc56f8f75ed5f34f05a3) by @stonith404)
> - restyle ui primitives for v3 ([56c1776](https://github.com/pocket-id/pocket-id/commit/56c17765133245ba3ab7f1cfa7055570da4b6b70) by @stonith404)
> - add v3 compositions for pages, settings, tables and identity ([b38a08f](https://github.com/pocket-id/pocket-id/commit/b38a08fd64163e55e033509138c7859134447dd8) by @stonith404)
> - rebuild screens with the v3 design ([33019a8](https://github.com/pocket-id/pocket-id/commit/33019a8fefc590c6e505b1e85a302d3dd52fed0b) by @stonith404)
> - use plain-language validation messages ([c2e6311](https://github.com/pocket-id/pocket-id/commit/c2e6311b2da2478039db8fb2a313845152032cab) by @stonith404)
> - show menus as bottom sheets on phones ([b6b0512](https://github.com/pocket-id/pocket-id/commit/b6b0512c49acfa482f8f506ab68b0fa099100279) by @stonith404)
> - add the command palette ([384049a](https://github.com/pocket-id/pocket-id/commit/384049a93d0f8108d92a3ed9aa5cdd2183607fd8) by @stonith404)
> - apply disable animations before the first paint ([29769fd](https://github.com/pocket-id/pocket-id/commit/29769fd16005ccf857e60f2a62b6f5f6d05e1928) by @stonith404)
> - animate sidebar icons on hover ([fb24cd1](https://github.com/pocket-id/pocket-id/commit/fb24cd1b94001d239c1ac2c3ea8a973a4c1c3194) by @stonith404)
> - filter audit logs by date and flag sign-ins from new browsers ([b8a40fb](https://github.com/pocket-id/pocket-id/commit/b8a40fb1f7e4bec407420f83e82888df444b0846) by @stonith404)
> - return access_denied to the app when sign-in is cancelled ([c6cc288](https://github.com/pocket-id/pocket-id/commit/c6cc288665bb88c666045b0e38598060f277629b) by @stonith404)
> - rework empty states for apps, users and passkeys ([3c8e52d](https://github.com/pocket-id/pocket-id/commit/3c8e52dd78c07f04e5cf499df00230058b6994c6) by @stonith404)
> - add ability to create custom claim mapping policy ([a4bbcd8](https://github.com/pocket-id/pocket-id/commit/a4bbcd879c5b76edcb79c287d619ce2512bbb8a9) by @ghoudmon)
> - add transition after add passkey or welcome screen ([ac6c262](https://github.com/pocket-id/pocket-id/commit/ac6c262b224daba77f0dd056d4262e9e6ad9c0fb) by @stonith404)
> - add ability to scope API keys ([b324671](https://github.com/pocket-id/pocket-id/commit/b3246719707ca10d55adad238e3a923464ae6151) by @stonith404)
> - add API key rotation with a grace period ([53fbb03](https://github.com/pocket-id/pocket-id/commit/53fbb036ac369c4d39542255f00bc1d1239befee) by @stonith404)
> - redesign email templates for v3 ([327eec3](https://github.com/pocket-id/pocket-id/commit/327eec3bb61db22d74b2c19f7ede904b3cc24f01) by @stonith404)
> - add Pocket ID as a built-in API resource ([61f9cf2](https://github.com/pocket-id/pocket-id/commit/61f9cf2a3db795cc40756db8cbd7c0c9283494ec) by @stonith404)
> - support client credentials tokens on the Pocket ID API ([c3073b7](https://github.com/pocket-id/pocket-id/commit/c3073b71acd7be655231f4115d39f15031d84b62) by @stonith404)
> - add stateful sessions that users can review and revoke ([697ecaf](https://github.com/pocket-id/pocket-id/commit/697ecaf10fc8f081e97be333080abe1405110b86) by @stonith404)
> - replace the Funnel fonts with Young Serif and DM Sans ([e7ec373](https://github.com/pocket-id/pocket-id/commit/e7ec373c3ce97f20a36594f2cb269e4e567b7fb9) by @stonith404)
> - add more room to the profile page ([9413f80](https://github.com/pocket-id/pocket-id/commit/9413f80fc26f8622773d88f5a4c098a253af3ef0) by @stonith404)
> - show a text shimmer instead of a spinner on loading buttons ([aba696d](https://github.com/pocket-id/pocket-id/commit/aba696db6e509199aa00eb8d6d73fa9ffad4fcd9) by @stonith404)
> - redesign My apps page ([ee51e78](https://github.com/pocket-id/pocket-id/commit/ee51e78acd4b9dfe95861e65bbc33913df482ebc) by @stonith404)
> - add layout and design customization options ([18be079](https://github.com/pocket-id/pocket-id/commit/18be079cc62673a3b44f8c58c5e4837d1c82ad77) by @stonith404)
> - store the appearance for everyone ([3049f8a](https://github.com/pocket-id/pocket-id/commit/3049f8a0e5af0a7bda39f857aa3be46b3a14726c) by @stonith404)
> - redesign sign in with another device as a countdown ring ([0faf59d](https://github.com/pocket-id/pocket-id/commit/0faf59d81a46e4fbb3893413ad0da72519afea8a) by @stonith404)
> - remove the disable animations setting in favor of prefers-reduced-motion ([4346198](https://github.com/pocket-id/pocket-id/commit/43461988411304b999bf91c449108cd946da8b3d) by @stonith404)
> - redesign qr code pages ([418bb10](https://github.com/pocket-id/pocket-id/commit/418bb106de40013916e4795c381ff4f23ca272ce) by @stonith404)
> - final touches on auth page redesign ([6ee1677](https://github.com/pocket-id/pocket-id/commit/6ee167743313dd08468995d6044c18c834d2946f) by @stonith404)
> - clarify feature selection on the welcome step ([8ff4ea7](https://github.com/pocket-id/pocket-id/commit/8ff4ea72b600e2e05fc6e6961d6445dcde9f45c7) by @stonith404)
> - allow environment variables to override single app config settings ([0540aba](https://github.com/pocket-id/pocket-id/commit/0540aba907b5fc33841a4fb0456a88155e302d1b) by @stonith404)
> - encrypt secret app config values in the database ([3284b05](https://github.com/pocket-id/pocket-id/commit/3284b052b9e04471ddc55af4f83335f3b8bb9157) by @stonith404)
> - sign in again in a dialog when the session ends ([2aa1db6](https://github.com/pocket-id/pocket-id/commit/2aa1db694318bf725139b75fb418a40ad5d35609) by @stonith404)
> - add keep me signed in option ([c14eda8](https://github.com/pocket-id/pocket-id/commit/c14eda8a53ac343412737d50bbd006433c6218f1) by @stonith404)
> …

## 2.19.3-1

- PostgreSQL is now the default database, wired the same way as this
  repository's Authentik app: new `db_host`/`db_port`/`db_name`/`db_user`/
  `db_password` options build the connection, and setting `db_admin_password`
  (the PostgreSQL app's superuser password) auto-creates the role and
  database on start via `psql` (added `postgresql18-client`, matching this
  repo's own PostgreSQL app version). Fixes database ownership/schema grants
  the same way Authentik's wrapper does, for PostgreSQL 15+'s stricter
  `public` schema ownership rules.
- `db_connection_string` is now documented and positioned as the override it
  already was: set it directly for SQLite (a file path, e.g.
  `data/pocket-id.db`) or a hand-built connection string, and it bypasses
  the PostgreSQL options above entirely — unchanged behavior, just now the
  non-default path instead of the only path.

## 2.19.3

- Upgrading from upstream version 2.19.2-4 -> 2.19.3

> Upstream v2.19.3: https://github.com/pocket-id/pocket-id/releases/tag/v2.19.3
>
> > [!NOTE]  
> > This is only a patch release. Get ready for Pocket ID v3 with a completely redesigned UI. You can share your feedback about the new UI in [this discussion](https://github.com/pocket-id/pocket-id/discussions/1888).
> > 
> > If you are using automated updates make sure that you don't use the `latest` image tag, pin it to a major version instead e.g `v2`. This prevents you from potentially updating to a version that has breaking changes.
>
>
> ### Bug Fixes
>
> - require a JSON body to approve a device authorization ([d6a0563](https://github.com/pocket-id/pocket-id/commit/d6a056355a3238b0d0c624d4788e8118dafed7f6) by @stonith404)
>
> ### Other
>
> - update vulnerable dependencies ([3a82995](https://github.com/pocket-id/pocket-id/commit/3a829955067567e6dbb30befa56f3070c977a0f7) by @stonith404)
>
> **Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.19.2...v2.19.3

## 2.19.2-4

- Require **App URL**: the wrapper exits with a clear error if it is empty
  (or not `http(s)://…`). Empty previously left issuer as
  `http://localhost:1411`, which made OIDC / passkey login look frozen when
  the UI was opened on any other host.

## 2.19.2-3

- Fix OIDC PAR `invalid_request` / `MatchRedirectURIWithClientRedirectURIs`
  guidance: document exact Callback URL registration, Homarr **Base URL**, and
  strip a trailing slash from **App URL**.
- Add **Internal App URL** (`INTERNAL_APP_URL`) for split-DNS token/PAR
  discovery.
- When **PUID**/**PGID** are `0`, exec `/app/pocket-id` directly to avoid
  upstream `addgroup: gid '0' in use`.
- Export `SMTP_*` only when SMTP fields are actually set (ignore default
  `smtp_tls: none` alone).

## 2.19.2-2

- Document Homarr and pgAdmin as OIDC clients (Homarr needs
  `client_secret_post`).

## 2.19.2-1

- Add SMTP options (`smtp_host` / `port` / `from` / `user` / `password` /
  `tls` / `skip_cert_verify`) and **Disable UI configuration**. Pocket ID only
  applies `SMTP_*` from the environment when `UI_CONFIG_DISABLED` is set; the
  wrapper turns that on automatically if any SMTP field is filled.

## 2.19.2

- First Home Assistant app release wrapping [Pocket ID](https://github.com/pocket-id/pocket-id)
  `v2.19.2`. Thin wrapper: options → env, `/data` persistence, `exec` upstream
  entrypoint. Upstream tracked via `upstream_repo` + Docker Hub image gate.

> Upstream v2.19.2: https://github.com/pocket-id/pocket-id/releases/tag/v2.19.2
