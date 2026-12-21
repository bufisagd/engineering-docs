---
description: Create a private Compute Engine VM that runs as an attached service account, with no key file, and writes a file to a Cloud Storage bucket every hour.
owner: Claude
status: draft
level: beginner
topics: [gcp, configuration]
last_reviewed:
---

# Create a VM

Database engineers and data engineers often need a VM to connect from, or to run a small task. In this tutorial you create one the safe way: no public IP, and an attached service account instead of a key file.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A VM, `file-vm`, in `learn-subnet`, with no public IP, running as `file-writer`
- A file written to `gs://$DEV_PROJECT-uploads` every hour by a cron job on the VM

Allow about 30 minutes.

## Prerequisites

- The [stage 3 tutorials](README.md#stage-3-networking)
- [Create a service account](create-a-service-account.md)

An `e2-small` VM in `europe-west1` costs about 0.02 US dollars an hour while it runs, plus about 0.10 US dollars a month for a 10 GB disk. Stop it when you don't need it.

## Step 1: Learn the parts of a VM

| Part | What it is | Example |
|---|---|---|
| **Machine type** | CPUs and memory | `e2-small` (2 shared vCPUs, 2 GB) |
| **Boot disk** | The disk the operating system runs from | 10 GB balanced persistent disk |
| **Image** | The operating system on the boot disk | `debian-13` from `debian-cloud` |
| **Network interface** | The subnet and addresses | `learn-subnet`, internal IP only |
| **Service account** | The identity programs on the VM use | `file-writer` |

List a few machine types and images:

```bash
gcloud config configurations activate learn-dev
gcloud compute machine-types list --zones=europe-west1-b --filter="name~^e2-" \
  --format="table(name,guestCpus,memoryMb)"
gcloud compute images list --filter="family~^debian" --format="table(name,family)"
```

## Step 2: Create the VM

```bash
export DEV_PROJECT=$(gcloud config get-value project)
export SA=file-writer@$DEV_PROJECT.iam.gserviceaccount.com

gcloud compute instances create file-vm \
  --zone=europe-west1-b \
  --machine-type=e2-small \
  --subnet=learn-subnet \
  --no-address \
  --tags=ssh-iap \
  --image-family=debian-13 \
  --image-project=debian-cloud \
  --boot-disk-size=10GB \
  --boot-disk-type=pd-balanced \
  --shielded-secure-boot \
  --service-account=$SA \
  --scopes=cloud-platform
```

- `--service-account` attaches `file-writer`. Programs on the VM get short-lived tokens for it from the **metadata server**. No key file exists.
- `--scopes=cloud-platform` lets IAM alone decide what the service account can do. Scopes are an older control; leave them at `cloud-platform` and use IAM roles.

To attach a service account, you need the Service Account User role on it. You have it as Owner.

## Step 3: Check the identity from inside the VM

```bash
gcloud compute ssh file-vm --zone=europe-west1-b --tunnel-through-iap
gcloud auth list
curl -s -H "Metadata-Flavor: Google" \
  http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email ; echo
```

Both show `file-writer@...`. The Debian image already has `gcloud` installed.

## Step 4: Write a file to the bucket

Still on the VM:

```bash
BUCKET=gs://$(gcloud config get-value project)-uploads
echo "hello from $(hostname) at $(date -u)" | gcloud storage cp - $BUCKET/vm/test.txt
gcloud storage ls $BUCKET/vm/
```

The copy works. The `ls` fails with a permission error: `file-writer` may create objects, not list them. That is what you set up in stage 2.

Try the private bucket:

```bash
echo "should fail" | gcloud storage cp - gs://$(gcloud config get-value project)-private/test.txt
```

Access is denied.

## Step 5: Write a file every hour

Add a cron job on the VM:

```bash
sudo tee /etc/cron.d/write-file > /dev/null <<'CRON'
0 * * * * root echo "hello from $(hostname) at $(date -u)" | gcloud storage cp - gs://$(gcloud config get-value project 2>/dev/null)-uploads/vm/$(date -u +\%Y\%m\%dT\%H\%M).txt
CRON
exit
```

In a cron file, `%` must be written as `\%`. Each file gets a new name, because `file-writer` can't overwrite.

After the next full hour, check from your own computer:

```bash
gcloud storage ls gs://$DEV_PROJECT-uploads/vm/
```

## Step 6: Stop and start the VM

```bash
gcloud compute instances stop file-vm --zone=europe-west1-b
gcloud compute instances start file-vm --zone=europe-west1-b
```

A stopped VM costs nothing for CPU and memory. You still pay for its disk.

## What you learned

- A VM is a machine type, a boot disk, an image, a network interface, and a service account.
- An attached service account gives programs short-lived credentials, with no key file.
- The role on the bucket limits what the VM can do, wherever the code runs.

## Exercise

Change the machine type of `file-vm` to `e2-micro`. You must stop the VM first; use `gcloud compute instances set-machine-type`. Start it again and check that the cron job still runs.

## Next steps

- Next tutorial: [Store files in Cloud Storage](store-files-in-cloud-storage.md)
- All tutorials for this stage: [Stage 4: Compute and storage basics](README.md#stage-4-compute-and-storage-basics)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-4-compute-and-storage-basics), stage 4

## Sources

- [Create a VM instance from a public image](https://docs.cloud.google.com/compute/docs/instances/create-start-instance)
- [Machine families](https://docs.cloud.google.com/compute/docs/machine-resource)
- [Service accounts for Compute Engine](https://docs.cloud.google.com/compute/docs/access/service-accounts)
- [About VM metadata](https://docs.cloud.google.com/compute/docs/metadata/overview)
