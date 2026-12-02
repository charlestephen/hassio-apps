# Changelog

## 5.10.2

- Upgrading from upstream version 5.9.5 -> 5.10.2

> Upstream v5.10.2: https://github.com/unpoller/unpoller/releases/tag/v5.10.2
>
> ## Changelog
> * b962d9cc7ce57b2ec14d2da035e8b252c31af607 fix(promunifi): export UDM WiFi radio and VAP metrics without stat.ap
> * ace3f4d601a53118e957471a6758a6f474125868 Merge pull request #1153 from unpoller/renovate/pin-dependencies
> * 166094772e131b3f926d5f6e426aab6b9a89a9af chore(deps): pin dependencies
>
> Upstream v5.10.1: https://github.com/unpoller/unpoller/releases/tag/v5.10.1
>
> ## Changelog
> * 50ff6454afa46babc15ee88d331c96f19c1e1298 ci: pin GitHub Actions to their latest release SHAs
> * 8d30293539f7aed06de7e4d78569a385e2ae2dad build: update Go to 1.27.4 and refresh modules
> * d4189aa7b51aacc7cdba2c75f867862d86761985 ci: fix Renovate action inputs and use Ruby 4.0 for packagecloud
> * 4f57a8d0636e30e24d7c604bcaf0ae530fd99ed1 ci: replace Dependabot with Renovate
>
> Upstream v5.10.0: https://github.com/unpoller/unpoller/releases/tag/v5.10.0
>
> ## Changelog
> * 7550a6f18d33eb088bc4971e4e94d8b809e34a06 feat(promunifi): TLS, client certificates and basic auth via exporter-toolkit web config
>
> Upstream v5.9.6: https://github.com/unpoller/unpoller/releases/tag/v5.9.6
>
> ## Changelog
> * efb5e52aefb26f913cfc17f96d5d9c7ba4772ac2 build(deps): bump the all group with 5 updates

## 5.9.5

- Upgrading from upstream version 5.9.4-2 -> 5.9.5

> Upstream v5.9.5: https://github.com/unpoller/unpoller/releases/tag/v5.9.5
>
> ## Changelog
> * 27f37138504d51b92a6582a8bdeb811faff05874 fix(promunifi): export PDU outlet relay_state and cycle_enabled
> * 3d340d88a960f83bbf5c1424ab086882a22eaab5 build(deps): bump the all group with 3 updates
> * e18dfb6424c45b1dd217098c8fce078a6ede52f3 build(deps): bump docker/login-action

## 5.9.4

- First release: UnPoller v5.9.4.

## 5.9.4-1

- Add timezone data, so the timezone Home Assistant passes in is applied instead of logging "unknown time zone".

## 5.9.4-2

- Forward SIGTERM to UnPoller and exit 0 when it stops. UnPoller exits 143 on SIGTERM, which the Supervisor reports as an error after every stop.
