---
description: Write Google Cloud VPC firewall rules that allow only the traffic you need, targeted by network tag, with logging turned on.
owner: Claude
status: draft
level: intermediate
topics: [gcp, security]
last_reviewed:
---

# Write firewall rules

Your new network blocks all inbound traffic. In this tutorial you open only what you need: SSH from Google's IAP service, and traffic between your own VMs.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A rule that allows SSH only from the IAP range, to VMs with the tag `ssh-iap`
- A rule that allows traffic between VMs inside the subnet
- A low-priority rule that denies and logs everything else

Allow about 25 minutes.

## Prerequisites

- [Create a custom VPC](create-a-custom-vpc.md)

Firewall rules are free. Firewall logging creates log entries, which are free within the Cloud Logging free allotment.

## Step 1: Understand how rules are matched

Each VPC firewall rule has:

- A **direction**: ingress (inbound) or egress (outbound)
- An **action**: allow or deny
- A **priority** from 0 to 65535. A lower number wins.
- **Sources** or destinations, such as IP ranges
- **Targets**: which VMs the rule applies to. All VMs, VMs with a **network tag**, or VMs that run as a **service account**.
- **Protocols and ports**

Firewall rules are **stateful**: if a connection is allowed in, its replies are allowed out.

Google Cloud also has **firewall policies**, which an organization or folder can apply to many networks at once. They are checked before the network's own rules. This stage uses network rules.

## Step 2: Allow SSH from IAP only

IAP (Identity-Aware Proxy) connects to your VMs from the range `35.235.240.0/20`. Allow SSH from that range only, and only to VMs that carry a tag:

```bash
gcloud compute firewall-rules create learn-allow-ssh-from-iap \
  --network=learn-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=35.235.240.0/20 \
  --target-tags=ssh-iap \
  --priority=1000 \
  --enable-logging
```

No one on the internet can use this rule. They must go through IAP, which checks their Google identity and IAM role first. You do that in the next tutorial.

## Step 3: Allow traffic inside the subnet

```bash
gcloud compute firewall-rules create learn-allow-internal \
  --network=learn-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp,udp,icmp \
  --source-ranges=10.10.0.0/24 \
  --priority=1000
```

In real work, open only the ports your applications use, such as `tcp:5432` for PostgreSQL.

## Step 4: Deny and log the rest

The implied rule already denies inbound traffic, but it doesn't log. Add an explicit deny with a low priority, so you can see what is being blocked:

```bash
gcloud compute firewall-rules create learn-deny-all-ingress \
  --network=learn-vpc \
  --direction=INGRESS \
  --action=DENY \
  --rules=all \
  --source-ranges=0.0.0.0/0 \
  --priority=65000 \
  --enable-logging
```

The allow rules have priority 1000, so they are checked first.

## Step 5: Review the rules

```bash
gcloud compute firewall-rules list --filter="network:learn-vpc" \
  --format="table(name,direction,priority,sourceRanges.list(),allowed[].map().firewall_rule().list(),denied[].map().firewall_rule().list(),targetTags.list())"
```

Read each line and say out loud what it allows, from where, to which VMs.

## Tags or service accounts?

A network tag is a free-text label on a VM. Anyone who can edit the VM can add a tag, and with it gain the rule. A target **service account** is stronger: to attach one to a VM, you need permission to use that service account. Use service accounts for rules that matter, such as access to a database. Use `--target-service-accounts` instead of `--target-tags`.

## What you learned

- Rules have a direction, an action, a priority, sources, targets, and ports. The lowest priority number wins.
- Allow the smallest source range and the fewest ports that work.
- An explicit low-priority deny rule with logging shows you what is blocked.

## Exercise

Write a rule that allows HTTPS (`tcp:443`) from anywhere, but only to VMs that run as a service account called `web-server`. Don't create the service account: write the command, and explain why it is safer than a tag.

## Next steps

- Next tutorial: [Log in to a private VM through IAP](log-in-through-iap.md)
- All tutorials for this stage: [Stage 3: Networking](README.md#stage-3-networking)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-3-networking), stage 3

## Sources

- [VPC firewall rules](https://docs.cloud.google.com/firewall/docs/firewalls)
- [Use VPC firewall rules](https://docs.cloud.google.com/firewall/docs/using-firewalls)
- [Firewall Rules Logging](https://docs.cloud.google.com/firewall/docs/firewall-rules-logging)
- [Firewall policies](https://docs.cloud.google.com/firewall/docs/firewall-policies-overview)
