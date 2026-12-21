---
description: Create a custom-mode VPC network with one regional subnet in Google Cloud, and compare it with the default network.
owner: Claude
status: draft
level: intermediate
topics: [gcp, configuration]
last_reviewed:
---

# Create a custom VPC

A **VPC** (Virtual Private Cloud) network is the private network your VMs and many managed services live in. In this tutorial you create your own network with one subnet, instead of using the one Google creates for you.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A custom VPC network called `learn-vpc` in the dev project
- One subnet, `learn-subnet`, in `europe-west1`, with the range `10.10.0.0/24`

Allow about 25 minutes.

## Prerequisites

- The [stage 1 and stage 2 tutorials](README.md#stage-2-identity-and-access)

A VPC network and its subnets are free. You pay for what runs in them and for traffic that leaves them.

## Step 1: Understand how a VPC is built

- A **network** is global. One network spans every region.
- A **subnet** is regional. It has an IP range, and every VM in it gets an address from that range.
- **Routes** tell traffic where to go. Each network gets a route between all of its subnets, and a default route to the internet.
- **Firewall rules** decide what traffic is allowed. That is the next tutorial.

Ranges in one network, and in networks you connect later, must not overlap. Plan them before you create them. This stage uses `10.10.0.0/24` for dev and `10.20.0.0/24` for prod.

## Step 2: Look at the default network

```bash
gcloud config configurations activate learn-dev
gcloud services enable compute.googleapis.com

gcloud compute networks list
gcloud compute networks subnets list --network=default --format="table(name,region,ipCidrRange)"
gcloud compute firewall-rules list --filter="network:default"
```

If your project has a `default` network, it is in **auto mode**: it has one subnet in every region, and firewall rules that allow SSH, RDP and ICMP from anywhere. It is handy for a quick test, but too open for real work. Organizations often block it with the policy `compute.skipDefaultNetworkCreation`.

## Step 3: Create a custom-mode network

```bash
gcloud compute networks create learn-vpc \
  --subnet-mode=custom \
  --bgp-routing-mode=regional
```

`--subnet-mode=custom` means the network has no subnets until you create them.

## Step 4: Create a subnet

```bash
gcloud compute networks subnets create learn-subnet \
  --network=learn-vpc \
  --region=europe-west1 \
  --range=10.10.0.0/24
```

A `/24` range has 256 addresses. Google keeps four of them in every subnet, so 252 are left for VMs.

## Step 5: Look at the routes and firewall rules

```bash
gcloud compute routes list --filter="network:learn-vpc"
gcloud compute firewall-rules list --filter="network:learn-vpc"
```

You see a subnet route for `10.10.0.0/24`, and a default route `0.0.0.0/0` to the internet gateway. You see **no** firewall rules.

A network with no rules still has two **implied** rules that never show in the list: all outbound traffic is allowed, and all inbound traffic is denied. So right now nothing can reach a VM in `learn-vpc`.

## Step 6: Remove the default network (optional)

If you don't use the default network in the dev project, delete its firewall rules and then the network:

```bash
gcloud compute firewall-rules list --filter="network:default" --format="value(name)" \
  | xargs -r gcloud compute firewall-rules delete --quiet
gcloud compute networks delete default --quiet
```

This removes open rules you don't need. Skip this step if something already uses the default network.

## What you learned

- A VPC network is global, and its subnets are regional.
- Custom mode lets you choose every subnet and range. Auto mode creates one in every region.
- A new network denies all inbound traffic until you add firewall rules.

## Exercise

Add a second subnet, `learn-subnet-ew4`, in `europe-west4` with the range `10.10.1.0/24`. Check the routes again: what new route appeared? Then delete the subnet.

## Next steps

- Next tutorial: [Write firewall rules](write-firewall-rules.md)
- All tutorials for this stage: [Stage 3: Networking](README.md#stage-3-networking)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-3-networking), stage 3

## Sources

- [VPC networks](https://docs.cloud.google.com/vpc/docs/vpc)
- [Create and manage VPC networks](https://docs.cloud.google.com/vpc/docs/create-modify-vpc-networks)
- [Subnets](https://docs.cloud.google.com/vpc/docs/subnets)
- [Routes](https://docs.cloud.google.com/vpc/docs/routes)
