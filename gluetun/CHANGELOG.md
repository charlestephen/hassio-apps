# Changelog

## 3.41.4

- Upgrading from upstream version 3.41.3 -> 3.41.4

> Upstream v3.41.4: https://github.com/passteque/gluetun/releases/tag/v3.41.4
>
> ## Fixes
>
> :tipping_hand_person: most fixes were ported from the `master` branch (`:latest` image) by AI agents to this `v3.41` branch, with some "LGTM" (looks good to me) human review. Tests are passing and I did run the container fine, but there might be issues coming up due to the migration of the (many) fixes on a 1 year old code base.
>
> - WireGuard:
>   - keep unreachable routes in the routing table and remove IP rules only after deleting the link, to prevent leaks when VPN goes down
>   - respect the user allowed IPs
>   - allow setting both IPv4 and IPv6 interface addresses even when IPv6 is not supported
> - OpenVPN: read `port` set after `remote` in custom config files
> - VPN: no restart when a stopped VPN fails its startup check
> - Settings: passwords, tokens and file paths are now read with case sensitivity
> - Healthcheck: differentiate between an ICMP port open and a `sendto` permission error, so a missing `CAP_NET_RAW` is no longer reported as every port being open
> - Firewall:
>   - serialize iptables rule changes between processes, so concurrent rule changes (VPN up/down, port forwarding) can no longer interleave and corrupt each other
>   - ignore unsupported user rules when deleting a rule, so deleting one rule no longer fails because another user rule cannot be parsed
> - DNS:
>   - use the internal DNS server system wide from program start, so resolution never leaks to the container engine local DNS before the VPN is up
>   - do not use the container's own addresses as local resolvers for local names
>   - preserve the upstream response code correctly (#3552)
>   - `.home` and `.lan` removed from hardcoded local TLDs (future proofing when these become public TLDs)
>   - Unreachable DoT addresses do not block all DoT server addresses
>   - Forward not-blocked records of a partially blocked response
>   - `BLOCK_SURVEILLANCE` (and its old alias `BLOCK_NSA`) is obsolete and now ignored, its DNS block lists are no longer maintained
>   - only log downloading block lists when a list is actually enabled
>   - Absent block lists (404 code) no longer fail the blocklist build
>   - IP literals are not considered as local hostnames
>   - Local DNS middleware deduplicates concurrent identical requests
> - HTTP proxy:
>   - accept passwords containing a colon
>   - respond with `407` to wrong credentials
>   - remove the server `ReadTimeout` to prevent large upload timeouts
>   - forward bytes buffered by the HTTP server before `Hijack`
>   - stop the proxy loop properly on shutdown
> - VPN Port forwarding (common code):
>   - no more crash when stopping the VPN after PUT-ing ports via the control server
>   - firewall rules set for internal ports are cleaned up correctly
>   - a crashing keep-port forwarded and a concurrent Stop no longer wait on one another forever, which made the service unstoppable and took the whole program down with it
>   - the keep-port forwarded releases the service before handing over its crash report, so a crash is cleaned up exactly once — no spurious stopping log, and no second `down` command
> - Updater loop no longer hangs
> - IPv6 firewall allows input NDP packets so neighbor discovery works
> - Public IP:
>   - banned fetchers are skipped without skipping the following ones
>   - a failed fetch is retried with a doubling delay (10s up to 5 minutes) instead of waiting for the next VPN restart to try again
> - System:
>   - return the existing Alpine username and write a valid passwd line
>   - TLS certificates updated
> - `internal/command`:
>   - call `Wait` after pipe reads are complete, so no output line is lost (affects subcommands like `*UP_COMMAND` and openvpn)
>   - no more infinite loop when splitting a word starting with a backslash
> - `./cmd/gluetun/main.go`:
>   - a crashing loop now stops all the services and exits non-zero instead of limping along
>   - fix directory and file modes
> - Version check: handle HTTP status codes when getting git commits
> - Provider specific fixes
>   - NordVPN:
>     - switch to `tls-crypt` and the new OpenVPN endpoint ports (tcp 80 / udp 1194 defaults)
>     - remove the legacy compression framing
>     - do not select dedicated IP servers by default
>     - match `SERVER_REGIONS` case insensitively
>     - updater:
>       - infer the region of servers with no region group
>       - use the region of the country for all servers
>       - save servers without region
>   - Private Internet Access:
>     - remove `PRIVATE_INTERNET_ACCESS_OPENVPN_ENCRYPTION_PRESET`, since only the `strong` preset still works
>     - VPN server port forwarding
>       - marshal the signed payload with PIA's 9-digit precision fixing signature mismatching
>       - accept regional hostname certificates on the port forwarding API
>       - refresh stale port forwarding data when the bind is rejected
>       - find the API IP through the real tunnel gateway
>       - Set the server hostname for the API TLS verification, for the custom provider (aka PIA Wireguard)
>   - Privado: updater now sets TCP as supported for all servers
>   - PrivateVPN: updater now scrapes the provider website instead of reading an outdated zip file
>   - ProtonVPN:
>     - Updater: overall fixed.
>       - fetch IPv6 addresses for servers
>     - VPN server port forwarding
>       - NATPMP requests now share a single UDP connection, fixing `operation code is unexpected: expected 0x82 and got 0x81` errors caused by the operating system reusing ephemeral source ports
>       - NATPMP connection refused is retried like timeouts
>       - NATPMP requests are now bound to the VPN network interface, so they reach the VPN gateway even when the host has several network interfaces
>   - PureVPN: update and data fixed
>   - SlickVPN keeps only the 11 servers still offered
>   - TorGuard: updater circumvents Cloudflare human verification for now
>   - VPN Secure: updater handles the redesigned locations page
>
> ### Needed features
>
> These are features introduced as they were needed for one or more fixes above.
>
> - ProtonVPN updater:
>   - log in with an external email account
>   - Human verification support - when the API asks for human verification, the URL is printed in the log and can be completed in a browser
>   - TOTP support (`UPDATER_PROTONVPN_TOTP_SECRET`)
> - Go upgraded to 1.27
>
> :bulb: v3.42.0 should land real soon now that this is released - just gotta write the (long) release notes and update the wiki!

## 3.41.3

- First Home Assistant app release wrapping upstream Gluetun `v3.41.3`
  (`qmcgaw/gluetun`).
- Thin image: official entrypoint preserved; HA options → env →
  `exec /gluetun-entrypoint`.
- `/dev/net/tun` + `NET_ADMIN`; HTTP proxy / Shadowsocks / control ports
  published.
- track-upstream via `upstream_repo` + Docker Hub image gate
  (`qmcgaw/gluetun`).
- Gluetun dashboard icon; expanded DOCS (verify curls, WireGuard, persistence).

> Upstream v3.41.3: https://github.com/qdm12/gluetun/releases/tag/v3.41.3
