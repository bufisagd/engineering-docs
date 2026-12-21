---
description: Move a Cloud SQL for PostgreSQL instance to a private IP address in your VPC, remove its public IP, and connect to it from a VM in the same network.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, security]
last_reviewed:
---

# Give Cloud SQL a private IP

Your instance has a public IP address. Even with no networks allowed, it is a target on the internet. In this tutorial you give it a **private IP** in `learn-vpc`, remove the public one, and connect from a VM in the same network.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `learn-pg` with a private IP from the range `10.100.0.0/16`, and no public IP
- A VM, `pg-client`, running as its own service account, with `psql` installed
- A DNS name, `db.learn.internal`, for the instance

Allow about 35 minutes.

## Prerequisites

- The [stage 1 tutorials](README.md#stage-1-your-first-managed-database)
- [Connect managed services privately](../foundations/connect-managed-services-privately.md), which created the private services range and connection

The `e2-small` VM costs about 0.02 US dollars an hour while it runs. Stop it when you don't use it.

## Step 1: Compare the ways to connect

| Way | How it works | Use it when |
|---|---|---|
| Public IP with authorized networks | The instance accepts connections from IP ranges you list | Almost never; ranges change and the instance is on the internet |
| Public IP with the Auth Proxy | The proxy connects over the internet, authorized by IAM | Laptops and services outside Google Cloud |
| **Private IP** (private services access) | The instance gets an address in your VPC, through peering | VMs, GKE, and Cloud Run in your network |
| Private Service Connect | An endpoint in your own subnet | Many networks, or no peering wanted |

This stage uses a private IP, and the Auth Proxy on top of it in the next tutorial.

## Step 2: Add a private IP

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud sql instances patch learn-pg \
  --network=projects/$DEV_PROJECT/global/networks/learn-vpc \
  --no-assign-ip
```

- `--network` connects the instance to `learn-vpc` through the private services connection you made in the foundations path.
- `--no-assign-ip` removes the public IP.

Adding a private IP to an existing instance **restarts** it. Plan this for a quiet time in production.

```bash
gcloud sql instances describe learn-pg --format="yaml(ipAddresses)"
```

You see one address of type `PRIVATE`, from `10.100.0.0/16`.

`gcloud sql connect` from your laptop no longer works: there is no public IP to reach.

## Step 3: Create a client VM

Create a service account for the VM, and give it the role to connect to Cloud SQL:

```bash
gcloud iam service-accounts create pg-client --display-name="Database client VM"
export PG_SA=pg-client@$DEV_PROJECT.iam.gserviceaccount.com

gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$PG_SA --role=roles/cloudsql.client

gcloud compute instances create pg-client \
  --zone=europe-west1-b \
  --machine-type=e2-small \
  --subnet=learn-subnet \
  --no-address \
  --tags=ssh-iap \
  --image-family=debian-13 \
  --image-project=debian-cloud \
  --shielded-secure-boot \
  --service-account=$PG_SA \
  --scopes=cloud-platform
```

`roles/cloudsql.client` lets the service account use the Auth Proxy and the connectors. A plain `psql` connection to the private IP doesn't need it; the next tutorial does.

## Step 4: Connect from the VM

```bash
PG_IP=$(gcloud sql instances describe learn-pg --format="value(ipAddresses[0].ipAddress)")
echo $PG_IP
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
```

On the VM:

```bash
sudo apt-get update && sudo apt-get install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh -y
sudo apt-get install -y postgresql-client-18
psql "host=10.100.0.3 user=postgres dbname=appdb sslmode=require"
```

The first three commands add the PostgreSQL project's own package repository and install the version 18 client. Debian's own client is older, and `pg_dump` refuses to dump a server newer than itself. You use `pg_dump` in stage 3.

Replace `10.100.0.3` with the address you printed. Get the password from Secret Manager on your own computer, as in stage 1. At the prompt:

```sql
SELECT inet_server_addr(), inet_client_addr();
```

The server address is the instance's private IP, and the client is the VM's address in `10.10.0.0/24`. Traffic never left your network.

## Step 5: Give the instance a name

Add a DNS record in the private zone from the foundations path, so applications don't depend on the IP:

```bash
gcloud dns record-sets create db.learn.internal. \
  --zone=learn-internal --type=A --ttl=300 --rrdatas=$PG_IP
```

On the VM, `psql "host=db.learn.internal user=postgres dbname=appdb sslmode=require"` now works too.

## What you learned

- A private IP puts the instance in your VPC through private services access. Adding one restarts the instance.
- With no public IP, the instance can only be reached from your network.
- A private DNS name hides the IP from applications.

## Exercise

Try to connect from a VM in another network, such as the prod network from the foundations path, if you still have it. Explain why it fails, using what you learned about peering being non-transitive.

## Next steps

- Next tutorial: [Connect with the Auth Proxy](connect-with-the-auth-proxy.md)
- All tutorials for this stage: [Stage 2: Access and security](README.md#stage-2-access-and-security)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-2-access-and-security), stage 2

## Sources

- [Choose how to connect to Cloud SQL](https://docs.cloud.google.com/sql/docs/postgres/connection-options)
- [About private IP](https://docs.cloud.google.com/sql/docs/postgres/private-ip)
- [Configure private IP](https://docs.cloud.google.com/sql/docs/postgres/configure-private-ip)
