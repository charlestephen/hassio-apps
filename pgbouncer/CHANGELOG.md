# Changelog

## 1.26.2

- Upgrading from upstream version 1.26.1-2 -> 1.26.2

> Upstream pgbouncer_1_26_2: https://github.com/pgbouncer/pgbouncer/releases/tag/pgbouncer_1_26_2
>
> **2026-12-15  -  PgBouncer 1.26.2  -  "Ten for the price of one"**
>
> - Security
>     * Fix CVE-2026-145678: When `auth_query` returned a NULL password for a user, PgBouncer 1.6.0 through 1.26.1 stored the string `md5` as that user's password and then accepted `md5` as a valid password for that user. With the default `auth_query`, this happens for roles whose password has expired (`VALID UNTIL` in the past), and with any `auth_query` for roles that have no password. An unauthenticated attacker who knew the name of such a role could log in as that role using the password `md5`. This affects `plain`, `md5` and `scram-sha-256` authentication, and defeats the fix for CVE-2025-2291.
>     * Fix CVE-2026-145679: With `auth_type = hba` and an HBA file that contains `ldap` rules for non-replication connections, PgBouncer 1.25.0 through 1.26.1 checked the wrong HBA rule for replication connections. An unauthenticated client could use this to log in as any user that has no entry in `auth_file`.
>     * Fix CVE-2026-145680: With `auth_type = scram-sha-256`, PgBouncer before 1.26.2 accepted a SCRAM login with an empty password for users whose stored password is empty. This includes users listed in `auth_file` without a password, users that were removed from `auth_file` followed by a reload, and, when `auth_user` is set, users that have a password-less entry (such as the built-in `pgbouncer` user) for which `auth_query` returns no row. Such users now always fail SCRAM authentication, the same way as with a wrong password.
>     * Fix CVE-2026-145681: An out-of-memory error while handling a `Parse` message could cause PgBouncer 1.21.0 through 1.26.1 to free prepared statement data twice, when prepared statement support (`max_prepared_statements`) is enabled. In this situation, the server connection could also be returned to the pool instead of being closed, even though its prepared statement state no longer matched what PgBouncer expected.
>     * Fix CVE-2026-145682: When `auth_query` is used, PgBouncer before 1.26.2 resumed the login of a client before unlinking it from the `auth_user` server connection that ran the query. A client that had already sent the rest of its login could then finish logging in while still holding that connection, and its queries would run with the privileges of `auth_user` in the target database (or `auth_dbname`). This affects `plain`, `trust`, `cert` and `peer` authentication. The `md5`, `scram-sha-256` and `pam` authentication methods are not affected.
>     * Fix CVE-2026-145683: In transaction and statement pooling mode, PgBouncer before 1.26.2 could release a server connection back to the pool while its client was still in the middle of forwarding a packet to it, for example a large `CopyData` message. The rest of that packet was then sent to whichever server connection next reused the same slot, including one in another pool that was authenticated as a different user. A client with a single valid login could use this to execute SQL as another user, in another database. The default session pooling mode is not affected.
>     * Fix CVE-2026-145684: When a database was killed, using `KILL` or by removing it from the configuration and reloading, PgBouncer before 1.26.2 could leave a waiting client behind that still pointed to the freed pool. This led to a use-after-free and a possible crash.
>     * Fix CVE-2026-145685: The fix for CVE-2026-6665 in 1.25.2 was incomplete. A malicious backend that sends a SCRAM server-first-message with a long nonce could still cause a stack buffer overflow of up to 45 bytes in PgBouncer before 1.26.2. Such nonces are now rejected with an error.
>     * Fix CVE-2026-145686: An unauthenticated client could make PgBouncer before 1.26.2 unresponsive for all clients, or crash it, by sending an over-long clear-text password. This affects clear-text password authentication (`auth_type = plain` or a `password` rule in the HBA file) for users whose stored password is a SCRAM secret. The crash also requires `max_packet_size` to be raised above its default. Passwords longer than the maximum supported password length are now rejected before any password check. This also affects LDAP and PAM authentication, which previously truncated such passwords.
>     * Fix CVE-2026-145687: With `log_connections` enabled (the default), an unauthenticated client could make PgBouncer 1.23.0 through 1.26.1 read freed memory, and possibly crash, by sending a large StartupMessage with a too-long user name.
> - Fixes
>     * Fix crash when a database is killed, using `KILL` or by removing it from the configuration and reloading, while one of its clients is still logging in. ([#1640])
>     * Fix build with OpenSSL 4.0.
>
> [#1640]: https://github.com/pgbouncer/pgbouncer/pull/1640
>
> **Full Changelog**: https://github.com/pgbouncer/pgbouncer/compare/pgbouncer_1_26_1...pgbouncer_1_26_2

## 1.26.1-2

- Ignore the `extra_float_digits` startup parameter by default. Clients built on sqlx or JDBC, such as the Authentik server, send it on every connection and were refused with "unsupported startup parameter".

## 1.26.1-1

- New **Enable TLS** option accepts TLS from clients using a certificate from Home Assistant's `/ssl` folder, with a TLS mode of allow, prefer or require.
- Documented how logins are checked and that legacy MD5 passwords cannot be used.

## 1.26.1

- First release: PgBouncer 1.26.1 built from the upstream source. Finds the PostgreSQL app on its own and checks logins against the server's password hashes.
