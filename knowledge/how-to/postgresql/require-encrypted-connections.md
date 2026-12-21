---
description: Move the clients of a PostgreSQL 18 server to TLS without an outage, refuse plain connections, and renew the certificate.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security]
last_reviewed:
---

# Require encrypted connections

**Use case:** clients connect over the network without encryption, and that must end without an outage.

**Outcome:** every network connection uses TLS, clients check the server, and someone is told before the certificate ends.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7. The steps for RHEL paths have not yet been run on RHEL. Validate on a test system before production use.

If TLS is new to you, first do [Encrypt connections with TLS](../../tutorials/postgresql/encrypt-connections-with-tls.md) on a practice server.

## Scope and prerequisites

- A certificate and a key from **your organization's CA**, not one that you signed yourself. `subjectAltName` must contain every name that clients use, including the name of a failover address.
- `sudo` on the server, a superuser connection, and a contact for each application

## 1. Install the certificate

Check it first. The first command must say `OK`, and the second must print nothing:

```bash
openssl verify -CAfile ca.crt server.crt
diff <(openssl x509 -in server.crt -noout -pubkey) <(openssl pkey -in server.key -pubout)
```

Install both files, and turn on TLS:

```bash
sudo install -o postgres -g postgres -m 600 server.key /var/lib/pgsql/18/data/server.key
sudo install -o postgres -g postgres -m 644 server.crt /var/lib/pgsql/18/data/server.crt
sudo -iu postgres psql -c "ALTER SYSTEM SET ssl = on" -c "SELECT pg_reload_conf()"
sudo -iu postgres psql -c "SHOW ssl"
```

If the CA gave you an intermediate certificate, add it to the end of `server.crt`. If `ssl` stays `off`, the reason is in the server log.

Nothing breaks here. Clients with the default settings begin to encrypt when they connect again, and others go on as before.

## 2. Find the clients that don't encrypt

```sql
SELECT a.usename, a.application_name, a.client_addr, count(*)
FROM pg_stat_activity AS a
JOIN pg_stat_ssl AS s ON s.pid = a.pid
WHERE a.client_addr IS NOT NULL AND NOT s.ssl
GROUP BY 1, 2, 3
ORDER BY 4 DESC;
```

This shows only the sessions of this moment. Repeat it for some days, also at night and at the end of the month, or set `log_connections` to `authorization`: encrypted logins are logged with `SSL enabled`.

Old connections stay unencrypted until the application restarts or its pool renews them.

## 3. Move the clients

Give the owners the CA certificate, and ask them to set:

```text
sslmode=verify-full sslrootcert=/path/to/ca.crt
```

The names of these options differ in some drivers. `require` is only a first step, because it doesn't check who answers.

## 4. Refuse plain connections

When step 2 shows no more clients, change `host` to `hostssl` in `pg_hba.conf`, one rule at a time. Check and reload as in [Allow a client to connect](allow-a-client-to-connect.md#4-check-then-reload).

This applies to new connections only. Don't forget the rules for replication: the standby needs `sslmode` in its `primary_conninfo`.

## 5. Validate

```bash
psql "host=db.example.com user=app_user dbname=shop sslmode=disable" -c "SELECT 1"
psql "host=db.example.com user=app_user dbname=shop sslmode=verify-full sslrootcert=ca.crt" -c "SELECT 1"
```

The first must fail with `no encryption`, and the second must work. Step 2 must return no rows.

## 6. Prepare the renewal

An expired certificate stops every client that checks it, all at the same second. Let your monitoring run this each day, and alert on an exit code other than `0`:

```bash
openssl x509 -in /var/lib/pgsql/18/data/server.crt -noout -checkend 2592000
```

It fails 30 days before the end. To renew, repeat step 1. A reload is enough, and existing sessions stay connected.

## Risks and recovery notes

- To go back, change `hostssl` to `host` and reload. Leave `ssl` on.
- If the key was stolen, renewing isn't enough. The CA must also revoke the old certificate.
- Encryption costs a little time when a connection opens. A pooler makes this unimportant.

## Related

- [TLS modes and settings](../../references/postgresql/security-settings.md#tls-on-the-client-sslmode)
- [Why encrypted isn't yet verified](../../explanations/postgresql/security-layers.md#tls-encrypted-isnt-yet-verified)
- [Official documentation: SSL](https://www.postgresql.org/docs/18/ssl-tcp.html)
