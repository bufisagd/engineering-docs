---
description: Add a Cloud Router and Cloud NAT gateway so that Google Cloud VMs without public IPs can reach the internet for updates, while staying unreachable from it.
owner: Claude
status: draft
level: intermediate
topics: [gcp, configuration]
last_reviewed:
---

# Add Cloud NAT

A private VM still needs the internet now and then, for example to install packages. **Cloud NAT** (network address translation) lets it start connections out, while nothing on the internet can start a connection in.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A Cloud Router, `learn-router`, and a NAT gateway, `learn-nat`, in `europe-west1`
- The private VM able to install a package from the internet
- NAT logs that show its connections

Allow about 20 minutes.

## Prerequisites

- [Turn on Private Google Access](turn-on-private-google-access.md)

Cloud NAT is charged per VM that uses it, per hour, plus each gigabyte it processes. For one VM and a package install, it costs a few cents. With no VMs using it, the gateway costs almost nothing.

## Step 1: Create a Cloud Router

Cloud NAT is not a VM or an appliance. It is a setting on a **Cloud Router** in one region:

```bash
gcloud compute routers create learn-router \
  --network=learn-vpc \
  --region=europe-west1
```

## Step 2: Create the NAT gateway

```bash
gcloud compute routers nats create learn-nat \
  --router=learn-router \
  --region=europe-west1 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips \
  --enable-logging
```

- `--nat-all-subnet-ip-ranges` covers every subnet in the region. Use `--nat-custom-subnet-ip-ranges` to pick subnets.
- `--auto-allocate-nat-external-ips` lets Google choose the public addresses. If a partner must allow your traffic by IP, reserve static addresses and use `--nat-external-ip-pool` instead.

## Step 3: Install a package on the VM

```bash
gcloud compute ssh learn-vm --zone=europe-west1-b --tunnel-through-iap
sudo apt-get update && sudo apt-get install -y postgresql-client
psql --version
curl -s https://ifconfig.me ; echo
exit
```

The install works. `ifconfig.me` shows the public address your traffic leaves from: the NAT address, not the VM's.

## Step 4: Check that the VM is still private

```bash
gcloud compute instances describe learn-vm --zone=europe-west1-b \
  --format="value(networkInterfaces[0].accessConfigs)"
```

Still empty. NAT only translates connections the VM starts. A connection from the internet to the NAT address has nowhere to go.

## Step 5: Read the NAT logs

```bash
gcloud logging read 'resource.type="nat_gateway"' --limit=5 \
  --format="value(jsonPayload.connection.src_ip,jsonPayload.connection.dest_ip,jsonPayload.connection.dest_port)"
```

Each line shows a connection from the VM's internal address to a server on the internet. Logs can take a few minutes to appear.

## What you learned

- Cloud NAT is a regional setting on a Cloud Router, not a machine you run.
- It allows connections out, never in.
- Private Google Access covers Google APIs. Cloud NAT covers the rest of the internet.

## Exercise

Change the gateway so it covers only `learn-subnet`, with `gcloud compute routers nats update` and `--nat-custom-subnet-ip-ranges=learn-subnet`. Check that the VM can still install packages.

## Next steps

- Next tutorial: [Connect managed services privately](connect-managed-services-privately.md)
- All tutorials for this stage: [Stage 3: Networking](README.md#stage-3-networking)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-3-networking), stage 3

## Sources

- [Cloud NAT overview](https://docs.cloud.google.com/nat/docs/overview)
- [Set up and manage Cloud NAT](https://docs.cloud.google.com/nat/docs/set-up-manage-network-address-translation)
- [Cloud NAT logging](https://docs.cloud.google.com/nat/docs/monitoring)
- [Cloud NAT pricing](https://cloud.google.com/vpc/network-pricing#nat-pricing)
