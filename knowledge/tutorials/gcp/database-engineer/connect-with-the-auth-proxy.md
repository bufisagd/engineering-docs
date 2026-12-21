---
description: Install the Cloud SQL Auth Proxy on a VM, connect to a private-IP Cloud SQL for PostgreSQL instance through it, and run it as a service.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, security]
last_reviewed:
---

# Connect with the Auth Proxy

A private IP keeps strangers out, but anyone on your network who has the password can still connect. The **Cloud SQL Auth Proxy** adds a second check: the caller's IAM identity. It also encrypts the connection for you. In this tutorial you run it on the client VM.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- The Auth Proxy, version 2.28.3, on `pg-client`
- A `psql` session through the proxy on `127.0.0.1:5432`
- The proxy running as a `systemd` service

Allow about 25 minutes.

## Prerequisites

- [Give Cloud SQL a private IP](give-cloud-sql-a-private-ip.md)

The proxy is free.

## Step 1: Understand how the proxy works

1. Your program connects to the proxy on `127.0.0.1`, with no TLS settings.
2. The proxy gets a short-lived certificate for the instance from the Cloud SQL Admin API, as the VM's service account. That needs `roles/cloudsql.client`.
3. The proxy opens a TLS connection to the instance and passes your traffic through it.

You never manage IP allowlists or certificates. Remove `roles/cloudsql.client` and the proxy can't connect, whatever the password.

For applications, Google also offers **language connectors** (for Java, Python, Go, and Node.js) that do the same inside the program, without a separate process.

## Step 2: Install the proxy

```bash
gcloud config configurations activate learn-dev
gcloud sql instances describe learn-pg --format="value(connectionName)"
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
```

Note the connection name, which looks like `jdoe-learn-dev-4821:europe-west1:learn-pg`. On the VM:

```bash
curl -o cloud-sql-proxy \
  https://storage.googleapis.com/cloud-sql-connectors/cloud-sql-proxy/v2.28.3/cloud-sql-proxy.linux.amd64
chmod +x cloud-sql-proxy
sudo mv cloud-sql-proxy /usr/local/bin/
cloud-sql-proxy --version
```

Check the release notes for a newer version before you use it in production.

## Step 3: Start the proxy and connect

```bash
cloud-sql-proxy --private-ip jdoe-learn-dev-4821:europe-west1:learn-pg &
psql "host=127.0.0.1 port=5432 user=postgres dbname=appdb"
```

Replace the connection name with yours. `--private-ip` makes the proxy use the private address. Enter the `postgres` password.

```sql
SELECT ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid();
```

`ssl` is `t`: the connection from the proxy to the instance is encrypted, although `psql` didn't ask for it.

Type `\q`, then stop the proxy with `kill %1`.

## Step 4: See the IAM check

On your own computer, remove the role from the VM's service account:

```bash
export DEV_PROJECT=$(gcloud config get-value project)
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:pg-client@$DEV_PROJECT.iam.gserviceaccount.com --role=roles/cloudsql.client
```

Start the proxy on the VM again and try to connect. The proxy logs a `403` error from the Admin API. IAM changes can take a minute or two to apply. Grant the role back:

```bash
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:pg-client@$DEV_PROJECT.iam.gserviceaccount.com --role=roles/cloudsql.client
```

## Step 5: Run the proxy as a service

On the VM, create `/etc/systemd/system/cloud-sql-proxy.service`:

```bash
sudo tee /etc/systemd/system/cloud-sql-proxy.service > /dev/null <<'UNIT'
[Unit]
Description=Cloud SQL Auth Proxy
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/cloud-sql-proxy --private-ip --port=5432 jdoe-learn-dev-4821:europe-west1:learn-pg
Restart=always
DynamicUser=yes

[Install]
WantedBy=multi-user.target
UNIT

sudo systemctl daemon-reload
sudo systemctl enable --now cloud-sql-proxy
sudo systemctl status cloud-sql-proxy --no-pager
```

Replace the connection name. The proxy now starts with the VM and restarts if it stops.

## What you learned

- The proxy adds an IAM check and TLS to every connection, with no allowlists or certificates to manage.
- The caller needs `roles/cloudsql.client`.
- Language connectors do the same inside an application.

## Exercise

Start a second proxy on port 6432 with `--port=6432`, and connect through both at once. Then find both connections in `pg_stat_activity`. What `client_addr` does the instance see?

## Next steps

- Next tutorial: [Log in with IAM](log-in-with-iam.md)
- All tutorials for this stage: [Stage 2: Access and security](README.md#stage-2-access-and-security)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-2-access-and-security), stage 2

## Sources

- [About the Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/postgres/sql-proxy)
- [Connect using the Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/postgres/connect-auth-proxy)
- [Cloud SQL Language Connectors](https://docs.cloud.google.com/sql/docs/postgres/language-connectors)
- [Auth Proxy releases](https://github.com/GoogleCloudPlatform/cloud-sql-proxy/releases)
