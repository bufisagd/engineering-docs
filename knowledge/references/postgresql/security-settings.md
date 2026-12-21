---
description: TLS modes and settings, logging settings, openssl commands, and pgcrypto functions for PostgreSQL 18.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security, configuration]
last_reviewed:
---

# Security settings

**Scope:** TLS, passwords, logging, and `pgcrypto` in PostgreSQL 18. **[18]** marks what is new or changed in version 18. For `pg_hba.conf`, roles, and privileges, see [Privileges and authentication](privileges-and-authentication.md).

> **Status: draft.** The TLS modes, the settings, and the functions were tested on PostgreSQL 18.7 with OpenSSL 3.0.

## TLS on the client: `sslmode`

| Mode | Encrypted | Checks the certificate | Checks the host name |
|---|---|---|---|
| `disable` | No | No | No |
| `allow` | Only if the server insists | No | No |
| `prefer` (default) | If possible, **else silently not** | No | No |
| `require` | Yes | Only if a root certificate file exists | No |
| `verify-ca` | Yes | Yes | No |
| `verify-full` | Yes | Yes | Yes |

| Parameter | Meaning |
|---|---|
| `sslrootcert` | The CA that you trust. Default: `~/.postgresql/root.crt`. `system` uses the CAs of the operating system. |
| `sslcert`, `sslkey` | Client certificate and key, for the method `cert` |
| `channel_binding=require` | Refuses a server that can't prove that it is the end of this TLS connection. Needs SCRAM. |

## TLS on the server

All of these need only a reload.

| Setting | Meaning | Default |
|---|---|---|
| `ssl` | Turns TLS on | `off` |
| `ssl_cert_file`, `ssl_key_file` | Certificate and key. The path starts in the data directory. | `server.crt`, `server.key` |
| `ssl_ca_file` | CA that checks **client** certificates | Empty |
| `ssl_min_protocol_version` | Oldest allowed version | `TLSv1.2` |

The key must belong to `postgres` with permission `600`, or to `root` with `640` and the group `postgres`.

`pg_stat_ssl` shows for each session whether it is encrypted, and with which version.

## Passwords

| Setting | Meaning | Default |
|---|---|---|
| `password_encryption` | How new passwords are stored | `scram-sha-256` |
| `md5_password_warnings` **[18]** | Warns when an MD5 password is set | `on` |
| `authentication_timeout` | Time to finish the login | `1min` |

## Logging

| Setting | Useful value | Meaning | Default |
|---|---|---|---|
| `log_connections` **[18]** | `'authentication,authorization'` | Logs who logged in, and with which rule. Also `receipt`, `setup_durations`, `all`. | Empty |
| `log_disconnections` | `on` | Logs the end and the length of a session | `off` |
| `log_statement` | `ddl` | Logs schema and role changes. `mod` adds data changes. | `none` |
| `log_line_prefix` | `'%m [%p] %q%u@%d %h '` | Adds time, process, role, database, and client | `'%m [%p] '` |

`log_connections` and `log_disconnections` act on new sessions.

> **Warning:** `log_statement` also logs `ALTER ROLE ... PASSWORD '...'` with the password. Set passwords with `\password` in `psql`, which sends only the hash.

## `openssl` commands

| Task | Command |
|---|---|
| Show a certificate | `openssl x509 -in server.crt -noout -subject -issuer -enddate -ext subjectAltName` |
| Check it against a CA | `openssl verify -CAfile ca.crt server.crt` |
| Does the key belong to it? | Compare `openssl x509 -in server.crt -noout -pubkey` with `openssl pkey -in server.key -pubout` |
| What does the server present? | `openssl s_client -starttls postgres -connect <host>:5432 </dev/null` |
| Ends within 30 days? | `openssl x509 -in server.crt -noout -checkend 2592000`. Exit code `1` means yes. |

## `pgcrypto` functions

`CREATE EXTENSION pgcrypto;` needs the package `postgresql18-contrib`.

| Function | Use |
|---|---|
| `crypt(password, gen_salt('bf', 12))` | Hash a password to store it |
| `stored = crypt(password, stored)` | Check a password |
| `pgp_sym_encrypt(text, key, 'cipher-algo=aes256')` | Encrypt. Returns `bytea`, different each time. |
| `pgp_sym_decrypt(data, key)` | Decrypt. A wrong key gives `Wrong key or corrupt data`. |
| `pgp_pub_encrypt`, `pgp_pub_decrypt` | The same with a key pair, so that the writer can't read |
| `digest(text, 'sha256')`, `hmac(text, key, 'sha256')` | Checksum, checksum with a key |

## Sources

- [SSL support in clients](https://www.postgresql.org/docs/18/libpq-ssl.html), [Connection settings](https://www.postgresql.org/docs/18/runtime-config-connection.html)
- [Error reporting and logging](https://www.postgresql.org/docs/18/runtime-config-logging.html)
- [pgcrypto](https://www.postgresql.org/docs/18/pgcrypto.html)
