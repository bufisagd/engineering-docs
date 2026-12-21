---
description: Check a Google Cloud project for common misconfigurations, such as open firewall rules, public buckets, service account keys, and broad roles, with gcloud and Security Command Center, and fix one.
owner: Claude
status: draft
level: intermediate
topics: [gcp, security]
last_reviewed:
---

# Review security findings

Most cloud breaches come from settings, not clever attacks: a firewall open to the world, a public bucket, a forgotten key. In this tutorial you check your project for these problems by hand, learn how **Security Command Center** (SCC) finds them for you, and fix one.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A planted problem, an SSH rule open to the internet, found and removed
- A short checklist of posture checks you can run on any project
- If you have an organization: SCC findings for your project

Allow about 30 minutes.

## Prerequisites

- [Store a secret](store-a-secret.md)

The checks with `gcloud` are free. SCC needs a project that belongs to an **organization**; personal Gmail accounts can skip step 7.

## Step 1: Plant a problem

Create a rule that a careless person might add "just for a minute":

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud compute firewall-rules create learn-allow-ssh-anywhere \
  --network=learn-vpc --direction=INGRESS --action=ALLOW \
  --rules=tcp:22 --source-ranges=0.0.0.0/0 --target-tags=ssh-iap
```

## Step 2: Find firewall rules open to the internet

```bash
gcloud compute firewall-rules list \
  --filter="direction=INGRESS AND sourceRanges:0.0.0.0/0 AND allowed:*" \
  --format="table(name,network.basename(),allowed[].map().firewall_rule().list(),targetTags.list())"
```

`learn-allow-ssh-anywhere` is listed. Your deny rule from stage 3 is not, because it denies. Fix it:

```bash
gcloud compute firewall-rules delete learn-allow-ssh-anywhere --quiet
```

## Step 3: Find VMs with public IP addresses

```bash
gcloud compute instances list \
  --format="table(name,zone.basename(),networkInterfaces[0].accessConfigs[0].natIP)"
```

An empty last column means no public IP. Every VM in these tutorials should be empty.

## Step 4: Find buckets that could become public

```bash
for b in $(gcloud storage buckets list --format="value(name)"); do
  gcloud storage buckets describe gs://$b \
    --format="csv[no-heading](name,uniform_bucket_level_access,public_access_prevention)"
done
```

Every bucket should show `True` and `enforced`. The `-cmek` bucket from tutorial 1 is already right; fix any other with the commands from [Control bucket access](control-bucket-access.md).

## Step 5: Find service account keys

```bash
for sa in $(gcloud iam service-accounts list --format="value(email)"); do
  echo "== $sa"
  gcloud iam service-accounts keys list --iam-account=$sa --managed-by=user --format="value(name.basename(),validAfterTime)"
done
```

User-managed keys are long-lived passwords. There should be none: you used impersonation and attached service accounts instead.

## Step 6: Find broad roles

```bash
gcloud projects get-iam-policy $DEV_PROJECT --flatten="bindings[].members" \
  --filter="bindings.role:(roles/owner OR roles/editor)" \
  --format="table(bindings.role,bindings.members)"
```

You should see yourself as Owner. You may also see the **Compute Engine default service account** with Editor. Any VM that runs as it could change almost anything in the project. Nothing in these tutorials uses it now, so remove the role:

```bash
PROJECT_NUMBER=$(gcloud projects describe $DEV_PROJECT --format="value(projectNumber)")
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$PROJECT_NUMBER-compute@developer.gserviceaccount.com \
  --role=roles/editor
```

In an organization, the policy `iam.automaticIamGrantsForDefaultServiceAccounts` stops this grant in new projects.

## Step 7: Look at Security Command Center (organization only)

SCC runs checks like these all the time and lists the problems as **findings**, such as `OPEN_FIREWALL`, `PUBLIC_BUCKET_ACL`, or `USER_MANAGED_SERVICE_ACCOUNT_KEY`. The Standard tier has no charge; Premium adds more checks and threat detection, and is charged.

Once an administrator has activated SCC, list the active findings for your project:

```bash
gcloud scc findings list projects/$DEV_PROJECT --location=global \
  --filter='state="ACTIVE"' \
  --format="table(finding.category,finding.severity,finding.resourceName.basename())"
```

Plant the rule from step 1 again, wait for the next scan, and see the finding appear. Delete the rule and the finding becomes inactive.

## Shared responsibility

Google secures the data centers, hardware, and the services themselves. You are responsible for how you configure them: who has access, which firewall rules you open, which buckets you share, and the code you run. Every check in this tutorial is on your side.

## What you learned

- Open firewall rules, public IPs, public buckets, keys, and broad roles cause most problems.
- You can find each one with a short `gcloud` command, and SCC finds them continuously.
- Configuration is your part of the shared responsibility.

## Exercise

Turn the checks in steps 2 to 6 into one shell script, `posture-check.sh`, that prints a line for each problem it finds. Run it on both projects.

## Next steps

- Next tutorial: [Try VPC Service Controls](try-vpc-service-controls.md)
- All tutorials for this stage: [Stage 6: Security basics](README.md#stage-6-security-basics)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-6-security-basics), stage 6

## Sources

- [Security Command Center overview](https://docs.cloud.google.com/security-command-center/docs/security-command-center-overview)
- [Security Command Center service tiers](https://docs.cloud.google.com/security-command-center/docs/service-tiers)
- [Security Health Analytics findings](https://docs.cloud.google.com/security-command-center/docs/concepts-vulnerabilities-findings)
- [Default service accounts](https://docs.cloud.google.com/compute/docs/access/service-accounts#default_service_account)
- [Shared responsibility and shared fate](https://docs.cloud.google.com/architecture/framework/security/shared-responsibility-shared-fate)
