---
description: Which layers protect a PostgreSQL 18 server, which threat each one stops, and what encryption does and does not do.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security, architecture]
last_reviewed:
---

# How a PostgreSQL server is protected

No single measure makes a database safe. Security is a row of layers, so that one mistake isn't enough for an attacker. This page explains what each layer stops. That tells you which ones you need, and which ones only look good.

> **Status: draft.** The behavior was checked on PostgreSQL 18.7. Not yet reviewed by a second person.

**Read first:** [Roles and access](roles-and-access.md)

## The layers

```mermaid
flowchart LR
    N[Network and firewall] --> T[TLS] --> H[pg_hba.conf and password] --> P[Privileges] --> D[(Data)]
    L[Logging and updates] -.watch and repair.- H
```

| Layer | Stops | Doesn't stop |
|---|---|---|
| Firewall, private network | Strangers who search for open databases | Someone who is already inside |
| TLS | Listening on the network, and a false server | A stolen password |
| `pg_hba.conf` | The wrong role, from the wrong place | A stolen password, used from the right place |
| Strong passwords (SCRAM) | Guessing, and reading passwords from a stolen hash | A password in a shared file |
| Privileges | Damage by a role that was taken over | A superuser |
| Logging | Nothing. But you learn what happened. | |
| Updates | Known holes | Wrong configuration |

## Least privilege

Ask of every role: **what happens if this password is stolen tomorrow?** For a role that reads one schema, the answer is bad. For a superuser, it is the end: a superuser can read files and run programs on the server.

So applications never connect as superuser, and people use their own names instead of a shared account. Otherwise the log says `postgres` for everything, and nobody can say who it was.

## TLS: encrypted isn't yet verified

TLS (often still called SSL) does two separate things. It **encrypts**, so that nobody can read along. And it can **prove** that the server is the right one, with a certificate.

By default, `psql` and most drivers use `sslmode=prefer`. This encrypts if possible, falls back to plain text without a word, and checks no certificate. An attacker in the middle can simply present their own server. Only `verify-full` checks both the certificate and the name.

The server can refuse unencrypted connections with `hostssl`. But only the **client** can check the server. You need both.

## Where encryption helps

| Method | Protects against | The key is |
|---|---|---|
| TLS | Listening on the network | On the server, and in the session |
| Encrypted disk (LUKS, cloud) | A stolen disk or server | In memory while it runs |
| Encrypted backup files | A lost or stolen backup | Wherever you keep it. Not next to the backup. |
| Column encryption in the database (`pgcrypto`) | Someone who sees the table or a dump, but not the queries | Sent to the server with each query |
| Encryption in the application | Even the DBA | Only in the application |

Look at the last column first. **Encryption moves the problem to the key.** With `pgcrypto`, the key and the clear text pass through the server, so a superuser can catch them, and they can end up in the log. An encrypted column also can't be searched or sorted in a useful way.

PostgreSQL itself has no encryption of its data files. Use the disk for that.

## Passwords are never stored

PostgreSQL stores a **hash**, from which the password can't be calculated back. The current method, SCRAM, is slow to guess and never sends the password itself. The older `md5` is weak: whoever has the hash can log in without knowing the password. It is deprecated since version 18.

For passwords of your own users in your own tables, the same is true: hash them, never encrypt them.

## Common misunderstandings

- **"It is in the internal network, so it needs no password."** Most attacks continue from a machine that is already inside.
- **"A different port hides the database."** A scan finds it in seconds.
- **"The disk is encrypted, so the data is safe."** For anyone with a login, it is readable as always.
- **"We passed the audit."** Rules and roles grow. Check again regularly.

## Related

- Check your server: [Harden a server](../../how-to/postgresql/harden-a-server.md)
- Try it: [Stage 4 tutorials](../../tutorials/postgresql/README.md#stage-4-security)
- Look it up: [Security settings](../../references/postgresql/security-settings.md)

## Sources

- [Encryption options](https://www.postgresql.org/docs/18/encryption-options.html)
- [Secure TCP/IP connections with SSL](https://www.postgresql.org/docs/18/ssl-tcp.html), [SSL support in clients](https://www.postgresql.org/docs/18/libpq-ssl.html)
- [Password authentication](https://www.postgresql.org/docs/18/auth-password.html)
