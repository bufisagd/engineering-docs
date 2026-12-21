---
description: Require TLS for all connections to Cloud SQL for PostgreSQL with the SSL mode setting, verify the server certificate from psql, and learn when customer-managed encryption keys apply.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, security]
last_reviewed:
---

# Require encrypted connections

By default, Cloud SQL accepts both encrypted and unencrypted connections. Inside your VPC that may feel safe, but a security review will ask you to refuse plain text. In this tutorial you require TLS, check the server's identity, and learn where your own encryption keys fit.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `learn-pg` refusing unencrypted connections
- A `psql` connection that verifies the server certificate
- An understanding of client certificates and CMEK for Cloud SQL

Allow about 25 minutes.

## Prerequisites

- [Log in with IAM](log-in-with-iam.md)

No extra cost.

## Step 1: Test the current setting

```bash
gcloud config configurations activate learn-dev
gcloud sql instances describe learn-pg --format="value(settings.ipConfiguration.sslMode)"
PG_IP=$(gcloud sql instances describe learn-pg --format="value(ipAddresses[0].ipAddress)")
echo $PG_IP
```

The mode is probably `ALLOW_UNENCRYPTED_AND_ENCRYPTED`. On the VM, connect directly, not through the proxy, with TLS turned off:

```bash
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
psql "host=10.100.0.3 user=postgres dbname=appdb sslmode=disable" -c "SELECT ssl FROM pg_stat_ssl WHERE pid = pg_backend_pid();"
```

Replace the IP. It connects, and `ssl` is `f`: the password and data crossed the network in plain text.

## Step 2: Require encryption

The three SSL modes are:

| Mode | Accepts |
|---|---|
| `ALLOW_UNENCRYPTED_AND_ENCRYPTED` | Everything |
| `ENCRYPTED_ONLY` | Only TLS connections |
| `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` | Only TLS connections with a client certificate signed by the instance |

```bash
gcloud sql instances patch learn-pg --ssl-mode=ENCRYPTED_ONLY
```

## Step 3: Test again

On the VM:

```bash
psql "host=10.100.0.3 user=postgres dbname=appdb sslmode=disable" -c "SELECT 1;"
psql "host=10.100.0.3 user=postgres dbname=appdb sslmode=require" -c "SELECT 1;"
psql "host=127.0.0.1 user=pg-client@jdoe-learn-dev-4821.iam dbname=appdb" -c "SELECT 1;"
```

- The first is refused.
- The second works: it is encrypted.
- The third works: the proxy always uses TLS to the instance, and it counts as a trusted client, even in the strictest mode.

## Step 4: Verify the server

`sslmode=require` encrypts, but doesn't check **who** answers. A machine pretending to be the database would get your password. Download the instance's server CA certificate and verify it. On your computer:

```bash
gcloud sql instances describe learn-pg --format="value(serverCaCert.cert)" > server-ca.pem
gcloud compute scp server-ca.pem pg-client:~ --zone=europe-west1-b --tunnel-through-iap
```

On the VM:

```bash
psql "host=10.100.0.3 user=postgres dbname=appdb sslmode=verify-ca sslrootcert=server-ca.pem" -c "SELECT 1;"
```

It connects only if the server's certificate was signed by that CA. With the proxy, this check happens for you.

## Step 5: Know client certificates

With `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`, every direct connection needs a client certificate you create with `gcloud sql ssl client-certs create`. You must distribute and rotate those files. The proxy and the language connectors handle certificates automatically, which is why they are the usual answer.

## Step 6: Know CMEK for Cloud SQL

Data on the instance's disk and in its backups is encrypted at rest by default. To use your own Cloud KMS key, as you did for a bucket in the foundations tutorial [Encrypt with your own key](../foundations/encrypt-with-your-own-key.md):

- Pass `--disk-encryption-key` when you **create** an instance. It can't be added to an existing instance.
- Grant the Cloud SQL service agent access to the key first.
- Disabling the key stops the instance.

To move an existing database to CMEK, you create a new instance with the key and migrate the data.

## What you learned

- `ENCRYPTED_ONLY` refuses plain-text connections. The proxy always passes.
- `sslmode=verify-ca` checks that you are talking to the right server.
- CMEK for Cloud SQL is chosen at creation time only.

## Exercise

Set the mode to `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`. Check that `sslmode=require` now fails and the proxy still works. Then create a client certificate, connect with it using `sslcert` and `sslkey`, and set the mode back to `ENCRYPTED_ONLY`.

## Next steps

- Next tutorial: [Audit with pgAudit](audit-with-pgaudit.md)
- All tutorials for this stage: [Stage 2: Access and security](README.md#stage-2-access-and-security)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-2-access-and-security), stage 2

## Sources

- [Configure SSL/TLS certificates](https://docs.cloud.google.com/sql/docs/postgres/configure-ssl-instance)
- [About SSL/TLS certificates](https://docs.cloud.google.com/sql/docs/postgres/authorize-ssl)
- [Customer-managed encryption keys (CMEK)](https://docs.cloud.google.com/sql/docs/postgres/cmek)
- [PostgreSQL: SSL support in libpq](https://www.postgresql.org/docs/current/libpq-ssl.html)
