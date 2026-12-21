---
description: Set up private services access in a Google Cloud VPC, so that managed services such as Cloud SQL get internal IP addresses in your network.
owner: Claude
status: draft
level: intermediate
topics: [gcp, configuration]
last_reviewed:
---

# Connect managed services privately

Managed services such as Cloud SQL and Memorystore run in networks that Google owns. To give them an internal address that your VMs can reach, you connect your network to Google's. In this tutorial you set up **private services access**, which the database engineer path uses for Cloud SQL.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- An allocated range, `google-managed-services-learn-vpc`, of `10.100.0.0/16` in `learn-vpc`
- A private connection from `learn-vpc` to Google's service producer network

Allow about 20 minutes.

## Prerequisites

- [Add Cloud NAT](add-cloud-nat.md)

The range and the connection are free. You pay only for the services you create in them later.

## Step 1: Understand the two options

| Option | How it works | Good for |
|---|---|---|
| **Private services access** | You reserve a range in your network. Google peers its network with yours and puts service instances in that range. | Cloud SQL, AlloyDB, Memorystore, and others. One setup per network. |
| **Private Service Connect** (PSC) | You create an endpoint, an internal IP in your own subnet, that forwards to one service. No peering. | Reaching a service from many networks, or when ranges are hard to plan |

This tutorial sets up private services access, because it is the most common way to give Cloud SQL a private IP. The database engineer path also shows PSC.

## Step 2: Reserve a range

Pick a range that doesn't overlap any subnet you have or plan. Google recommends a `/16`, and needs at least a `/24`:

```bash
gcloud config configurations activate learn-dev
gcloud services enable servicenetworking.googleapis.com

gcloud compute addresses create google-managed-services-learn-vpc \
  --global \
  --purpose=VPC_PEERING \
  --addresses=10.100.0.0 \
  --prefix-length=16 \
  --network=learn-vpc \
  --description="Range for Google managed services"
```

This only reserves the range in your network. Nothing uses it yet.

## Step 3: Create the connection

```bash
gcloud services vpc-peerings connect \
  --service=servicenetworking.googleapis.com \
  --ranges=google-managed-services-learn-vpc \
  --network=learn-vpc
```

The command can take a minute or two.

## Step 4: Look at the result

```bash
gcloud services vpc-peerings list --network=learn-vpc
gcloud compute networks peerings list --network=learn-vpc
```

You see a peering called `servicenetworking-googleapis-com` in state `ACTIVE`. When you create a Cloud SQL instance with a private IP in `learn-vpc`, it gets an address from `10.100.0.0/16`, and your VM can reach it through this peering.

## Step 5: Remember what peering doesn't do

VPC peering is **not transitive**. If network A peers with B, and B peers with C, A can't reach C through B. So:

- A network you peer with `learn-vpc` later can't reach Cloud SQL through it.
- Firewall rules still apply. Your VMs need egress allowed (it is by default) to reach the service.

## What you learned

- Managed services get private addresses through private services access or Private Service Connect.
- Private services access needs a reserved range that doesn't overlap your other ranges, and one connection per network.
- Peering is not transitive.

## Exercise

Read the Private Service Connect overview, and write down one reason to choose it over private services access for Cloud SQL.

## Next steps

- Next tutorial: [Create a private DNS zone](create-a-private-dns-zone.md)
- All tutorials for this stage: [Stage 3: Networking](README.md#stage-3-networking)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-3-networking), stage 3

## Sources

- [Private services access](https://docs.cloud.google.com/vpc/docs/private-services-access)
- [Configure private services access](https://docs.cloud.google.com/vpc/docs/configure-private-services-access)
- [Private Service Connect](https://docs.cloud.google.com/vpc/docs/private-service-connect)
