---
description: Create a practice certificate authority with openssl, turn on TLS in PostgreSQL 18, and refuse unencrypted connections.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, security, rhel]
last_reviewed:
---

# Encrypt connections with TLS

In this tutorial you become your own certificate authority (CA), give your server a certificate, and make sure that nobody can connect without encryption.

> **Status: draft.** The `openssl` commands, the settings, and all connection results were tested in December 2026 on PostgreSQL 18.7 on Ubuntu. Not yet run on RHEL. Use a disposable machine, not a production server.

Allow about 40 minutes.

## What you will have at the end

- A server that encrypts every network connection
- A client that recognizes the right server, and refuses a wrong one

## Prerequisites

- The server and the `shop` database from [stage 1](README.md#stage-1-linux-and-installation)
- `openssl`. RHEL and Rocky Linux include it.

## Step 1: See the starting point

```bash
psql -h localhost -U shop_user -d shop -c "SELECT ssl, version FROM pg_stat_ssl WHERE pid = pg_backend_pid()"
```

`ssl` is `f`. Your query and the result travel as plain text.

## Step 2: Create a CA

A CA is a key that signs the certificates of others. Whoever trusts the CA, trusts them all.

```bash
mkdir -p ~/tls && cd ~/tls && umask 077
openssl req -x509 -newkey rsa:3072 -nodes -days 3650 \
  -keyout ca.key -out ca.crt -subj "/CN=Practice CA"
```

`ca.key` is the secret, and `ca.crt` is for everyone.

## Step 3: Create the server certificate

First a key and a request, then the signature of the CA:

```bash
openssl req -newkey rsa:3072 -nodes -keyout server.key -out server.csr -subj "/CN=localhost"
printf 'subjectAltName=DNS:localhost,IP:127.0.0.1\n' > server.ext
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 365 -extfile server.ext -out server.crt
openssl verify -CAfile ca.crt server.crt
```

The last line prints `server.crt: OK`. `subjectAltName` lists the names under which clients reach the server. Later, a client compares its host name with this list.

## Step 4: Turn on TLS

```bash
sudo install -o postgres -g postgres -m 600 server.key /var/lib/pgsql/18/data/server.key
sudo install -o postgres -g postgres -m 644 server.crt /var/lib/pgsql/18/data/server.crt
sudo -iu postgres psql -c "ALTER SYSTEM SET ssl = on" -c "SELECT pg_reload_conf()"
sudo -iu postgres psql -c "SHOW ssl"
```

It shows `on`, and no restart was needed. If it shows `off`, read the server log. The usual reason is `private key file "server.key" has group or world access`.

Repeat the query from step 1. Now you see `t` and `TLSv1.3`.

## Step 5: Verify the server

The connection is encrypted, but the client didn't check who is on the other side. Ask for that:

```bash
psql "host=localhost user=shop_user dbname=shop sslmode=verify-full sslrootcert=$HOME/tls/ca.crt" -c "SELECT 'verified' AS result"
```

Now use a name that isn't in the certificate. `hostaddr` sends you to the same server anyway:

```bash
psql "host=other.example hostaddr=127.0.0.1 user=shop_user dbname=shop sslmode=verify-full sslrootcert=$HOME/tls/ca.crt" -c "SELECT 1"
```

```text
server certificate for "localhost" (and 1 other name) does not match host name "other.example"
```

This is how a client recognizes a false server.

## Step 6: Refuse plain connections

So far, a client can still turn off the encryption:

```bash
psql "host=localhost user=shop_user dbname=shop sslmode=disable" -c "SELECT 'not encrypted' AS result"
```

Change that in `pg_hba.conf`. Replace the type `host` with `hostssl` in all lines:

```bash
sudo cp -p /var/lib/pgsql/18/data/pg_hba.conf /var/lib/pgsql/18/data/pg_hba.conf.before-tls
sudo sed -i -E 's/^host([[:space:]])/hostssl\1/' /var/lib/pgsql/18/data/pg_hba.conf
sudo -iu postgres psql -c "SELECT type, database, user_name, address, error FROM pg_hba_file_rules"
sudo -iu postgres psql -c "SELECT pg_reload_conf()"
```

Run the command with `sslmode=disable` again:

```text
FATAL:  no pg_hba.conf entry for host "127.0.0.1", user "shop_user", database "shop", no encryption
```

`no encryption` at the end tells you the reason. With `sslmode=require` it works.

## Step 7: Decide what to keep

You can keep TLS for the next stages. Just remember that the certificate ends after 365 days.

To go back, restore the file and turn TLS off:

```bash
sudo cp -p /var/lib/pgsql/18/data/pg_hba.conf.before-tls /var/lib/pgsql/18/data/pg_hba.conf
sudo -iu postgres psql -c "ALTER SYSTEM RESET ssl" -c "SELECT pg_reload_conf()"
```

## What you learned

- A certificate proves a name. The CA makes it believable.
- `hostssl` on the server forces encryption. `verify-full` on the client checks the server. You need both.
- TLS needs only a reload.

## Exercise

Create a second CA with another name, and try to connect with its `ca.crt` and `sslmode=verify-ca`. What does the error say? Then try `sslmode=require` with the same file, and explain the result with the [table of modes](../../references/postgresql/security-settings.md#tls-on-the-client-sslmode).

## Next steps

- Next tutorial: [Connect through an SSH tunnel](connect-through-an-ssh-tunnel.md)
- Understand it: [How a PostgreSQL server is protected](../../explanations/postgresql/security-layers.md)
- Do it on a real server: [Require encrypted connections](../../how-to/postgresql/require-encrypted-connections.md)
- All tutorials for this stage: [Stage 4: Security](README.md#stage-4-security)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-4-security), stage 4

## Sources

- [Secure TCP/IP connections with SSL](https://www.postgresql.org/docs/18/ssl-tcp.html)
- [SSL support in clients](https://www.postgresql.org/docs/18/libpq-ssl.html)
