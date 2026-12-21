---
description: Explain why a principal can or can't do something in Google Cloud with the Policy Troubleshooter, and use role recommendations to remove unused access.
owner: Claude
status: draft
level: beginner
topics: [gcp, security, troubleshooting]
last_reviewed:
---

# Find out why access is allowed or denied

"Permission denied" is the most common error in a new cloud project, and "too much access" is the most common risk. In this tutorial you use Google's tools to explain both: why a request was allowed or refused, and which granted roles are never used.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- The ability to explain any access decision, and the binding behind it
- A habit of checking role recommendations

Allow about 20 minutes.

## Prerequisites

- [Use a service account without keys](use-a-service-account-without-keys.md)

These tools are free.

## Step 1: Read a permission error

Try something `file-writer` can't do:

```bash
export DEV_PROJECT=$(gcloud config get-value project)
export SA=file-writer@$DEV_PROJECT.iam.gserviceaccount.com

gcloud storage ls gs://$DEV_PROJECT-uploads/ --impersonate-service-account=$SA
```

The error names two things you need: the **principal** and the missing **permission**, here `storage.objects.list`. Always find these two first.

## Step 2: Ask the troubleshooter

```bash
gcloud policy-intelligence troubleshoot-policy iam \
  //storage.googleapis.com/projects/_/buckets/$DEV_PROJECT-uploads \
  --principal-email=$SA --permission=storage.objects.list
```

The output goes through each policy that could apply, from the bucket up to the project, and says whether any binding grants the permission. Here none does: `objectCreator` doesn't include listing.

The resource name has a fixed form for each service. For a project it is `//cloudresourcemanager.googleapis.com/projects/PROJECT_ID`. The [full resource names page](https://docs.cloud.google.com/iam/docs/full-resource-names) lists them.

## Step 3: Fix it with the smallest change

Decide whether the program really needs to list files. If it does, `roles/storage.objectViewer` adds list and read. If it only needs to check one file, it doesn't need list at all.

Never fix a permission error by granting Owner or Editor "to see if it works". Those grants tend to stay.

## Step 4: Explain a successful request

The troubleshooter also explains why something is **allowed**, which matters when access is wider than expected:

```bash
gcloud policy-intelligence troubleshoot-policy iam \
  //cloudresourcemanager.googleapis.com/projects/$DEV_PROJECT \
  --principal-email=$(gcloud config get-value account) \
  --permission=resourcemanager.projects.delete
```

It shows that your access comes from `roles/owner` on the project.

## Step 5: Read role recommendations

Google watches which permissions each principal actually uses, and recommends removing or narrowing roles that are not needed:

```bash
gcloud recommender recommendations list \
  --project=$DEV_PROJECT --location=global \
  --recommender=google.iam.policy.Recommender \
  --format="table(description, stateInfo.state)"
```

In a new project the list is usually empty. Recommendations need up to 90 days of usage history. Look again in a few weeks, and in any older project you can access: there you will often find unused Editor grants.

In the console, the same recommendations appear as an icon next to each principal on the **IAM** page.

## What you learned

- Every permission error names a principal and a permission. Start from those.
- The Policy Troubleshooter explains both denied and allowed requests, and names the binding.
- Fix access with the smallest role that works, never with a broad one "for now".
- Role recommendations show access that is granted but not used.

## Exercise

As yourself, run the troubleshooter for the tester account and the permission `compute.instances.list` on the dev project. Explain the result from what you granted and removed in the earlier tutorials.

## Next steps

- Next tutorial: [Look at organization policies](look-at-organization-policies.md)
- All tutorials for this stage: [Stage 2: Identity and access](README.md#stage-2-identity-and-access)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-2-identity-and-access), stage 2

## Sources

- [Policy Troubleshooter for IAM](https://docs.cloud.google.com/policy-intelligence/docs/troubleshoot-access)
- [`gcloud policy-intelligence troubleshoot-policy iam`](https://docs.cloud.google.com/sdk/gcloud/reference/policy-intelligence/troubleshoot-policy/iam)
- [Role recommendations](https://docs.cloud.google.com/policy-intelligence/docs/role-recommendations-overview)
