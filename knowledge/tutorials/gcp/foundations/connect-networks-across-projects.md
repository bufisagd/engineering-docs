---
description: Connect VPC networks in two Google Cloud projects with VPC Network Peering, and learn when an organization should use Shared VPC instead.
owner: Claude
status: draft
level: intermediate
topics: [gcp, architecture]
last_reviewed:
---

# Connect networks across projects

Each project so far has its own network. Sometimes networks in different projects must talk to each other. In this tutorial you connect the dev and prod networks with **VPC Network Peering**, and learn about **Shared VPC**, which most organizations use instead.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A network, `learn-prod-vpc`, in the prod project, with the range `10.20.0.0/24`
- A peering between `learn-vpc` and `learn-prod-vpc`, which you then remove
- The stage cleaned up, with the dev network kept for stage 4

Allow about 30 minutes.

## Prerequisites

- [Create a private DNS zone](create-a-private-dns-zone.md)

Peering is free. Traffic across a peering in the same zone is free, and traffic between zones or regions costs the same as inside one network.

## Step 1: Create the prod network

```bash
export DEV_PROJECT=jdoe-learn-dev-4821
export PROD_PROJECT=jdoe-learn-prod-4821

gcloud config configurations activate learn-prod
gcloud services enable compute.googleapis.com

gcloud compute networks create learn-prod-vpc --subnet-mode=custom
gcloud compute networks subnets create learn-prod-subnet \
  --network=learn-prod-vpc --region=europe-west1 --range=10.20.0.0/24
```

Replace the project IDs with your own. The prod range doesn't overlap the dev range `10.10.0.0/24` or the services range `10.100.0.0/16`. Peering fails if ranges overlap.

## Step 2: Create the peering from both sides

A peering only becomes active when **both** networks create it. First from dev:

```bash
gcloud compute networks peerings create dev-to-prod \
  --project=$DEV_PROJECT \
  --network=learn-vpc \
  --peer-project=$PROD_PROJECT \
  --peer-network=learn-prod-vpc
```

Its state is `INACTIVE`. Now from prod:

```bash
gcloud compute networks peerings create prod-to-dev \
  --project=$PROD_PROJECT \
  --network=learn-prod-vpc \
  --peer-project=$DEV_PROJECT \
  --peer-network=learn-vpc
```

The owners of both projects must agree. That is a useful control: no one can join your network without you.

## Step 3: Check the routes

```bash
gcloud compute networks peerings list --project=$DEV_PROJECT --network=learn-vpc

gcloud compute networks peerings list-routes dev-to-prod \
  --project=$DEV_PROJECT --network=learn-vpc \
  --region=europe-west1 --direction=INCOMING
```

Both peerings are `ACTIVE`, and dev now has a route to `10.20.0.0/24`.

Each network keeps its own firewall rules. `learn-prod-vpc` has none, so it still denies all inbound traffic, even from dev. To allow traffic, add a rule in prod with `--source-ranges=10.10.0.0/24`.

## Step 4: Know the limits

- **Not transitive.** Prod can't reach the Cloud SQL range in dev through the peering, because dev reaches it through another peering.
- **No overlapping ranges**, now or later. Plan addresses across all your projects.
- **Two owners.** Each side manages its own network, rules, and routes.

## Step 5: Learn about Shared VPC

With an organization, the usual design is **Shared VPC**:

- One **host project** owns the network, subnets, and firewall rules. A network team manages it.
- **Service projects** create VMs and services in the host's subnets. Their teams don't manage the network.
- You grant `roles/compute.networkUser` on a subnet to let a team use it.

The commands look like this. They need an organization and the Shared VPC Admin role, so you can't run them with a personal Gmail account:

```bash
gcloud compute shared-vpc enable HOST_PROJECT_ID
gcloud compute shared-vpc associated-projects add SERVICE_PROJECT_ID \
  --host-project=HOST_PROJECT_ID
```

| | VPC Network Peering | Shared VPC |
|---|---|---|
| Who owns the network | Each project | The host project |
| Needs an organization | No | Yes |
| Typical use | Connect networks owned by different teams or companies | One central network for many projects |

## Step 6: Clean up the stage

Remove the peering and the prod network:

```bash
gcloud compute networks peerings delete dev-to-prod --project=$DEV_PROJECT --network=learn-vpc
gcloud compute networks peerings delete prod-to-dev --project=$PROD_PROJECT --network=learn-prod-vpc
gcloud compute networks subnets delete learn-prod-subnet --project=$PROD_PROJECT --region=europe-west1 --quiet
gcloud compute networks delete learn-prod-vpc --project=$PROD_PROJECT --quiet
```

Delete the test VM, which stage 4 replaces with a better one:

```bash
gcloud config configurations activate learn-dev
gcloud dns record-sets delete vm.learn.internal. --zone=learn-internal --type=A
gcloud compute instances delete learn-vm --zone=europe-west1-b --quiet
```

Keep `learn-vpc`, its subnet and firewall rules, `learn-router` and `learn-nat`, the services range and connection, and the `learn-internal` zone.

## What you learned

- Peering connects two networks, and both owners must agree.
- Peering is not transitive, and ranges must never overlap.
- Shared VPC gives many projects one centrally managed network, and needs an organization.

## Exercise

Draw the network you built in this stage: the dev network and subnet, the firewall rules, IAP, Cloud NAT, the services range, and the DNS zone. Mark which way traffic can flow on each arrow.

## Next steps

- Next stage: [Stage 4: Compute and storage basics](README.md#stage-4-compute-and-storage-basics)
- All tutorials for this stage: [Stage 3: Networking](README.md#stage-3-networking)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-3-networking), stage 3

## Sources

- [VPC Network Peering](https://docs.cloud.google.com/vpc/docs/vpc-peering)
- [Use VPC Network Peering](https://docs.cloud.google.com/vpc/docs/using-vpc-peering)
- [Shared VPC](https://docs.cloud.google.com/vpc/docs/shared-vpc)
- [Provision Shared VPC](https://docs.cloud.google.com/vpc/docs/provisioning-shared-vpc)
