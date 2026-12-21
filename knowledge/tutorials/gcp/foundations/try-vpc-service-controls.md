---
description: Learn how VPC Service Controls perimeters stop data from leaving a set of Google Cloud projects, and test one in dry-run mode in an organization.
owner: Claude
status: draft
level: intermediate
topics: [gcp, security]
last_reviewed:
---

# Try VPC Service Controls

IAM answers "who may do this". But a valid login can still be stolen, or used to copy data to a bucket in another company's project. **VPC Service Controls** draws a **perimeter** around projects, so data in Google services can't leave it, even with valid credentials.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- An understanding of perimeters, restricted services, and dry-run mode
- If you have an organization: a dry-run perimeter around the dev project, and the log entry of a copy it would have blocked

Allow about 25 minutes.

## Prerequisites

- [Review security findings](review-security-findings.md)

VPC Service Controls has no charge. Steps 3 to 6 need an **organization** and the Access Context Manager Editor role. Without one, read them and do the exercise.

## Step 1: Understand the threat

Imagine someone steals the credentials of `file-writer`. IAM lets it write to the uploads bucket. Without a perimeter, nothing stops it from also writing data to a bucket the attacker owns in their own project, because that bucket's IAM allows it.

A perimeter fixes this: services inside the perimeter can't be called with data going to, or coming from, projects outside it.

## Step 2: Learn the parts

| Part | What it is |
|---|---|
| **Access policy** | The container for all perimeters in an organization |
| **Service perimeter** | A list of projects and a list of **restricted services**, such as `storage.googleapis.com` and `bigquery.googleapis.com` |
| **Access levels** | Conditions, such as an IP range, that allow calls from outside |
| **Ingress and egress rules** | Exceptions for specific identities, projects, or methods |
| **Dry-run mode** | The perimeter only logs what it would block |

Always start in dry-run mode. An enforced perimeter that is wrong breaks applications at once.

From inside a VPC, use `restricted.googleapis.com` (see [Turn on Private Google Access](turn-on-private-google-access.md)), so VMs can only reach services the perimeter supports.

## Step 3: Find the access policy (organization only)

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
export ORG_ID=$(gcloud projects get-ancestors $DEV_PROJECT --format="value(id)" | tail -1)

gcloud access-context-manager policies list --organization=$ORG_ID
export POLICY=POLICY_ID
```

Replace `POLICY_ID` with the number from the output. If there is none, an administrator creates one with `gcloud access-context-manager policies create --organization=$ORG_ID --title="Org policy"`.

## Step 4: Create a dry-run perimeter

```bash
PROJECT_NUMBER=$(gcloud projects describe $DEV_PROJECT --format="value(projectNumber)")

gcloud access-context-manager perimeters dry-run create learn_perimeter \
  --policy=$POLICY \
  --title="Learning perimeter" \
  --resources=projects/$PROJECT_NUMBER \
  --restricted-services=storage.googleapis.com
```

Perimeter names may only contain letters, numbers, and underscores. Resources are given by project **number**.

## Step 5: Break the rule and read the log

Copy a file from the dev project to a bucket in the prod project, which is outside the perimeter:

```bash
export PROD_PROJECT=jdoe-learn-prod-4821
gcloud storage buckets create gs://$PROD_PROJECT-outside --project=$PROD_PROJECT --location=europe-west1
gcloud storage cp gs://$DEV_PROJECT-cmek/data.txt gs://$PROD_PROJECT-outside/
```

The copy works, because the perimeter is in dry-run mode. But it is logged as a violation:

```bash
gcloud logging read "logName=\"projects/$DEV_PROJECT/logs/cloudaudit.googleapis.com%2Fpolicy\" AND protoPayload.metadata.dryRun=true" \
  --freshness=1h --limit=5 \
  --format="yaml(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName,protoPayload.metadata.violationReason)"
```

If the perimeter were enforced, the copy would fail with a `Request is prohibited by organization's policy` error.

## Step 6: Clean up

```bash
gcloud access-context-manager perimeters dry-run delete learn_perimeter --policy=$POLICY
gcloud storage rm --recursive gs://$PROD_PROJECT-outside
```

## What you learned

- IAM controls who; a perimeter controls where data may go, even with valid credentials.
- A perimeter lists projects and restricted services, with access levels and rules as exceptions.
- Test every perimeter in dry-run mode and read the violation logs before you enforce it.

## Exercise

Write the egress rule (as YAML for `--egress-policies`) that would allow only `file-writer` to copy objects to `gs://$PROD_PROJECT-outside`. Use the VPC Service Controls documentation on ingress and egress rules.

## Next steps

- Next stage: [Stage 7: Infrastructure as code](README.md#stage-7-infrastructure-as-code)
- All tutorials for this stage: [Stage 6: Security basics](README.md#stage-6-security-basics)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-6-security-basics), stage 6

## Sources

- [VPC Service Controls overview](https://docs.cloud.google.com/vpc-service-controls/docs/overview)
- [Dry run mode for service perimeters](https://docs.cloud.google.com/vpc-service-controls/docs/dry-run-mode)
- [Ingress and egress rules](https://docs.cloud.google.com/vpc-service-controls/docs/ingress-egress-rules)
- [Supported products](https://docs.cloud.google.com/vpc-service-controls/docs/supported-products)
