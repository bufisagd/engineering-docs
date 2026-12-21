---
description: Create a private Cloud DNS zone in Google Cloud, add a record for a VM, and resolve it from inside the VPC only.
owner: Claude
status: draft
level: intermediate
topics: [gcp, configuration]
last_reviewed:
---

# Create a private DNS zone

IP addresses change; names shouldn't. In this tutorial you create a **private DNS zone** that only your network can see, and give your VM a short name in it.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A private zone, `learn-internal`, for the domain `learn.internal.`, visible only to `learn-vpc`
- A record, `vm.learn.internal`, that points to `learn-vm`

Allow about 20 minutes.

## Prerequisites

- [Connect managed services privately](connect-managed-services-privately.md)

Cloud DNS has no free tier. A zone costs about 0.20 US dollars a month, plus a tiny charge per query.

## Step 1: Look at the names you already have

Compute Engine gives every VM an internal name. Log in and look it up:

```bash
gcloud compute ssh learn-vm --zone=europe-west1-b --tunnel-through-iap
hostname -f
getent hosts $(hostname -f)
exit
```

The name looks like `learn-vm.europe-west1-b.c.PROJECT_ID.internal`. It works, but it is long and tied to the zone. A private zone lets you choose your own names.

## Step 2: Create the zone

```bash
gcloud services enable dns.googleapis.com

gcloud dns managed-zones create learn-internal \
  --dns-name=learn.internal. \
  --visibility=private \
  --networks=learn-vpc \
  --description="Private names for the learning network"
```

- The trailing dot in `learn.internal.` is part of a DNS name. Keep it.
- `--visibility=private --networks=learn-vpc` means only VMs in `learn-vpc` can resolve names in this zone.
- Use a domain you own, or one that is never used on the internet, such as `.internal`.

## Step 3: Add a record for the VM

```bash
VM_IP=$(gcloud compute instances describe learn-vm --zone=europe-west1-b \
  --format="value(networkInterfaces[0].networkIP)")

gcloud dns record-sets create vm.learn.internal. \
  --zone=learn-internal \
  --type=A \
  --ttl=300 \
  --rrdatas=$VM_IP

gcloud dns record-sets list --zone=learn-internal
```

`--ttl=300` lets resolvers cache the answer for five minutes.

## Step 4: Resolve it from inside and outside

From the VM:

```bash
gcloud compute ssh learn-vm --zone=europe-west1-b --tunnel-through-iap
getent hosts vm.learn.internal
exit
```

You get the VM's internal address. From your own computer:

```bash
nslookup vm.learn.internal
```

The name is not found. Only the network the zone is attached to can see it.

## Step 5: Use a name for a service

When you create a Cloud SQL instance later, give it a name in this zone instead of using its IP address in your settings. For example, a `CNAME` or `A` record called `db.learn.internal`. If you move the database, you change one record, not every application.

## What you learned

- Private zones are visible only to the networks you attach them to.
- Records give stable names to addresses that may change.
- VMs also get an automatic internal name, which is long and tied to the zone.

## Exercise

Change the TTL of `vm.learn.internal` to 60 seconds with `gcloud dns record-sets update`. Then add a `CNAME` record `files.learn.internal.` that points to `vm.learn.internal.`, and resolve it from the VM.

## Next steps

- Next tutorial: [Connect networks across projects](connect-networks-across-projects.md)
- All tutorials for this stage: [Stage 3: Networking](README.md#stage-3-networking)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-3-networking), stage 3

## Sources

- [Cloud DNS overview](https://docs.cloud.google.com/dns/docs/overview)
- [Create, modify, and delete zones](https://docs.cloud.google.com/dns/docs/zones)
- [Add, modify, and delete records](https://docs.cloud.google.com/dns/docs/records)
- [Cloud DNS pricing](https://cloud.google.com/dns/pricing)
