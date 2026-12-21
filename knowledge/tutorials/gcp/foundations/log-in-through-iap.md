---
description: Create a Google Cloud VM with no public IP address and log in to it over SSH through Identity-Aware Proxy TCP forwarding.
owner: Claude
status: draft
level: intermediate
topics: [gcp, security]
last_reviewed:
---

# Log in to a private VM through IAP

A VM without a public IP address can't be attacked from the internet, but you still need to log in to it. In this tutorial you reach it over SSH through **IAP** (Identity-Aware Proxy), with no VPN and no bastion host.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A small VM, `learn-vm`, with no public IP address
- An SSH session to it through IAP
- The second account from stage 2 able to log in too, through one IAM role

Allow about 25 minutes.

## Prerequisites

- [Write firewall rules](write-firewall-rules.md)

An `e2-micro` VM in `europe-west1` costs about 0.01 US dollars an hour. IAP TCP forwarding is free. The VM is used until the end of this stage.

## Step 1: Create a VM with no public IP

```bash
gcloud compute instances create learn-vm \
  --zone=europe-west1-b \
  --machine-type=e2-micro \
  --subnet=learn-subnet \
  --no-address \
  --tags=ssh-iap \
  --image-family=debian-13 \
  --image-project=debian-cloud \
  --shielded-secure-boot
```

- `--no-address` gives the VM an internal IP only.
- `--tags=ssh-iap` makes the SSH rule from the last tutorial apply to it.

Check its addresses:

```bash
gcloud compute instances describe learn-vm --zone=europe-west1-b \
  --format="value(networkInterfaces[0].networkIP,networkInterfaces[0].accessConfigs)"
```

You see an address from `10.10.0.0/24`, and no external address.

## Step 2: Turn on IAP and log in

```bash
gcloud services enable iap.googleapis.com
gcloud compute ssh learn-vm --zone=europe-west1-b --tunnel-through-iap
```

The first time, `gcloud` creates an SSH key on your computer and adds it to the project. Then you get a shell on the VM. Type `exit` to leave.

You could log in because you are the project Owner, which includes the IAP permission.

## Step 3: Understand what happened

1. `gcloud` opened an HTTPS connection to IAP, with your Google login.
2. IAP checked that you have the permission `iap.tunnelInstances.accessViaIAP` on the VM.
3. IAP connected to the VM's port 22 from `35.235.240.0/20`, which your firewall rule allows.
4. Your SSH session ran inside that tunnel.

There are two checks: the IAM role and the firewall rule. Remove either one and the login fails.

## Step 4: Let a second person log in

Grant the second account the **IAP-secured Tunnel User** role, and the role to log in to VMs:

```bash
export DEV_PROJECT=$(gcloud config get-value project)
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/iap.tunnelResourceAccessor
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/compute.instanceAdmin.v1
```

Replace `tester@gmail.com` with your second account. From a terminal logged in as that account, run the same `gcloud compute ssh` command. It works.

`compute.instanceAdmin.v1` is broad: it is used here because it lets the tester add an SSH key. In real work, use **OS Login** with the role `roles/compute.osLogin` instead.

Remove both roles when you are done:

```bash
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/iap.tunnelResourceAccessor
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/compute.instanceAdmin.v1
```

## Step 5: Try the VM from the internet

The VM has no public address, so there is nothing to connect to. Log in again and try to reach the internet from it:

```bash
gcloud compute ssh learn-vm --zone=europe-west1-b --tunnel-through-iap
curl -sS --max-time 10 https://deb.debian.org/ ; echo "exit code: $?"
```

The `curl` command times out. The VM can't reach the internet either, because it has no public address and no NAT. Tutorial 5 fixes that.

## What you learned

- A VM with `--no-address` has no way in from the internet.
- IAP lets you log in after checking your Google identity and IAM role.
- Access needs both the IAM role and a firewall rule from the IAP range.

## Exercise

Delete the firewall rule `learn-allow-ssh-from-iap` and try to log in. Note the error. Then create the rule again with the command from the last tutorial.

## Next steps

- Next tutorial: [Turn on Private Google Access](turn-on-private-google-access.md)
- All tutorials for this stage: [Stage 3: Networking](README.md#stage-3-networking)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-3-networking), stage 3

## Sources

- [Use IAP for TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)
- [gcloud compute ssh](https://docs.cloud.google.com/sdk/gcloud/reference/compute/ssh)
- [About OS Login](https://docs.cloud.google.com/compute/docs/oslogin)
