---
description: Read the organization policies that apply to a Google Cloud project, and set a guardrail such as allowed regions if you have an organization.
owner: Claude
status: draft
level: beginner
topics: [gcp, security]
last_reviewed:
---

# Look at organization policies

IAM decides **who** may do something. Organization policies decide **what may be done at all**, whoever asks: for example "no resources outside Europe" or "no service account keys". In this tutorial you read the policies on your project and, if you have an organization, set one.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A list of the guardrails that apply to your project
- If you have an organization, a location guardrail that you have tested

Allow about 20 minutes.

## Prerequisites

- [Create projects](../stage-1/create-projects.md)
- For steps 4 to 6 only: an organization, and the Organization Policy Administrator role. Personal Gmail accounts have no organization, so read those steps and skip the commands.

Organization policies are free.

## Step 1: Know how they differ from IAM

| | IAM | Organization policy |
|---|---|---|
| Answers | Who may do this? | May this be done at all? |
| Example | "Analysts may read this dataset" | "No public IP addresses on VMs" |
| Applies to | The principals named | Everyone, including owners |
| Set on | Any resource | Organization, folder, or project. Inherited downwards. |

Each policy sets a **constraint**, such as `gcp.resourceLocations` or `iam.disableServiceAccountKeyCreation`.

## Step 2: List the constraints that exist

```bash
export DEV_PROJECT=$(gcloud config get-value project)
gcloud org-policies list --project=$DEV_PROJECT --show-unset --format="table(constraint)" | head -40
```

`--show-unset` lists constraints even where nobody has set a policy. Look for these, which data teams meet often:

| Constraint | Effect |
|---|---|
| `gcp.resourceLocations` | Limits the regions where resources may be created |
| `iam.disableServiceAccountKeyCreation` | Forbids service account keys |
| `compute.vmExternalIpAccess` | Limits which VMs may have a public IP |
| `sql.restrictPublicIp` | Forbids public IPs on Cloud SQL |
| `storage.publicAccessPrevention` | Stops buckets from being made public |
| `iam.allowedPolicyMemberDomains` | Limits IAM grants to your company's domains |

## Step 3: See what applies to your project

```bash
gcloud org-policies describe iam.disableServiceAccountKeyCreation --project=$DEV_PROJECT --effective
gcloud org-policies describe gcp.resourceLocations --project=$DEV_PROJECT --effective
```

`--effective` shows the result after inheritance from the folder and organization. On a project without an organization, you see Google's defaults. In a company project, you often see rules your platform team set, which explain errors such as "constraint violated" when you create a resource.

## Step 4 (organization only): Limit locations

Write a policy that allows only European locations in the dev project:

```bash
cat > locations.yaml <<EOF
name: projects/$DEV_PROJECT/policies/gcp.resourceLocations
spec:
  rules:
  - values:
      allowedValues:
      - in:eu-locations
EOF

gcloud org-policies set-policy locations.yaml
```

`in:eu-locations` is a **value group** that Google keeps up to date as regions are added.

## Step 5 (organization only): Test it

```bash
gcloud storage buckets create gs://$DEV_PROJECT-us-test --location=us-central1
```

The command fails with a message that the location violates the constraint. The same bucket in `europe-west1` works.

## Step 6 (organization only): Remove it

```bash
gcloud org-policies delete gcp.resourceLocations --project=$DEV_PROJECT
```

## What you learned

- Organization policies limit what can be done, even by owners. IAM limits who can do it.
- Policies are inherited, so check the **effective** policy on your project.
- Location and "no keys" policies are the guardrails data teams meet most often.

## Exercise

Your company must keep all data in the EU and forbid public buckets. List the two constraints you would set, and on which level of the hierarchy, so that new projects follow them automatically.

## Next steps

- You have finished the tutorials for stage 2. Do the stage's practice task in the learning path.
- All tutorials for this stage: [Stage 2: Identity and access](README.md)
- Learning path: [Google Cloud foundations](../../../../../learning-paths/gcp-foundations.md#stage-2-identity-and-access), stage 2

## Sources

- [Introduction to Organization Policy](https://docs.cloud.google.com/resource-manager/docs/organization-policy/overview)
- [Restricting resource locations](https://docs.cloud.google.com/resource-manager/docs/organization-policy/defining-locations)
- [Organization policy constraints](https://docs.cloud.google.com/resource-manager/docs/organization-policy/org-policy-constraints)
- [`gcloud org-policies`](https://docs.cloud.google.com/sdk/gcloud/reference/org-policies)
