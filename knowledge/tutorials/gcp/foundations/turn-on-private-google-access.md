---
description: Turn on Private Google Access for a Google Cloud subnet so that VMs without public IPs can reach Google APIs such as Cloud Storage.
owner: Claude
status: draft
level: intermediate
topics: [gcp, configuration]
last_reviewed:
---

# Turn on Private Google Access

Your private VM can't reach the internet, so it can't reach Google APIs such as Cloud Storage either. **Private Google Access** fixes that for Google APIs only, without opening the internet.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Private Google Access turned on for `learn-subnet`
- The private VM able to list a Cloud Storage bucket, while it still can't reach other websites

Allow about 15 minutes.

## Prerequisites

- [Log in to a private VM through IAP](log-in-through-iap.md)
- The bucket `gs://$DEV_PROJECT-uploads` from the stage 2 tutorial [Create a service account](create-a-service-account.md)

Private Google Access is free.

## Step 1: See the problem

The VM runs as the Compute Engine default service account. Log in and try to list your bucket:

```bash
gcloud compute ssh learn-vm --zone=europe-west1-b --tunnel-through-iap
gcloud storage ls
```

The command hangs and fails: the VM can't reach `storage.googleapis.com`. Press Ctrl+C and type `exit`.

## Step 2: Turn it on for the subnet

Private Google Access is a setting on the subnet:

```bash
gcloud compute networks subnets update learn-subnet \
  --region=europe-west1 \
  --enable-private-ip-google-access

gcloud compute networks subnets describe learn-subnet --region=europe-west1 \
  --format="value(privateIpGoogleAccess)"
```

The second command prints `True`.

## Step 3: Try again

```bash
gcloud compute ssh learn-vm --zone=europe-west1-b --tunnel-through-iap
gcloud storage ls
curl -sS --max-time 10 https://deb.debian.org/ ; echo "exit code: $?"
exit
```

`gcloud storage ls` now lists your buckets. `curl` to a website outside Google still fails.

If `gcloud storage ls` says access is denied, the network works but the VM's service account lacks a role. That is an IAM question, not a network one. Stage 4 gives the VM its own service account.

## Step 4: Understand how it works

The VM still sends traffic to the public address of `storage.googleapis.com`, through the default route. With Private Google Access on, Google's network accepts that traffic from internal addresses and keeps it inside Google.

For stricter setups, you can point Google API names at special ranges in private DNS:

| Name | Range | Use |
|---|---|---|
| `private.googleapis.com` | `199.36.153.8/30` | Most Google APIs |
| `restricted.googleapis.com` | `199.36.153.4/30` | Only APIs that VPC Service Controls supports |

You don't need these for this stage. Stage 6 mentions them with VPC Service Controls.

## What you learned

- Private Google Access is a subnet setting.
- It lets VMs with internal addresses only reach Google APIs, and nothing else.
- Network access and IAM access are separate: a VM needs both.

## Exercise

Turn Private Google Access off with `--no-enable-private-ip-google-access`, and check that `gcloud storage ls` fails again on the VM. Then turn it back on.

## Next steps

- Next tutorial: [Add Cloud NAT](add-cloud-nat.md)
- All tutorials for this stage: [Stage 3: Networking](README.md#stage-3-networking)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-3-networking), stage 3

## Sources

- [Private Google Access](https://docs.cloud.google.com/vpc/docs/private-google-access)
- [Configure Private Google Access](https://docs.cloud.google.com/vpc/docs/configure-private-google-access)
