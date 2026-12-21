---
description: Read a Google Cloud project's IAM policy, grant and remove a predefined role, compare role types, and create a custom role.
owner: Claude
status: draft
level: beginner
topics: [gcp, security]
last_reviewed:
---

# Grant and remove roles

In Google Cloud, nobody can do anything until a **role** is granted to them on a resource. In this tutorial you read who has access to your project, grant a role to a second account, see what it can and can't do, and create a role of your own.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A second account that can view, but not change, your dev project
- A custom role with only the permissions you chose
- The ability to read an IAM policy

Allow about 30 minutes.

## Prerequisites

- The [stage 1 tutorials](README.md#stage-1-projects-and-cost), with the `learn-dev` configuration active
- A second Google account. This tutorial calls it `tester@gmail.com`.

IAM is free.

## Step 1: Learn the three words

| Word | Meaning | Example |
|---|---|---|
| Principal | Who gets access | `user:tester@gmail.com`, `group:...`, `serviceAccount:...` |
| Role | A named set of permissions | `roles/storage.objectViewer` |
| Permission | One action on one kind of resource | `storage.objects.get` |

A **policy** on a resource lists which principals have which roles. You never grant a permission directly, only a role that contains it.

## Step 2: Read the project's policy

```bash
export DEV_PROJECT=$(gcloud config get-value project)
gcloud projects get-iam-policy $DEV_PROJECT --format=yaml
```

Each `binding` has a `role` and a list of `members`. You should see yourself with `roles/owner`, and some service accounts that Google created for its own services. Leave those alone: removing them breaks the services.

## Step 3: Compare role types

| Type | Example | Use it |
|---|---|---|
| Basic | `roles/owner`, `roles/editor`, `roles/viewer` | Almost never. Editor can change nearly everything. |
| Predefined | `roles/compute.viewer`, `roles/bigquery.dataViewer` | By default. Google keeps them up to date. |
| Custom | `projects/.../roles/bucketLister` | When no predefined role fits |

See what a role contains:

```bash
gcloud iam roles describe roles/viewer --format="value(includedPermissions)" | tr ';' '\n' | wc -l
gcloud iam roles describe roles/storage.objectViewer
```

`roles/viewer` holds thousands of permissions. `roles/storage.objectViewer` holds a handful.

## Step 4: Grant a predefined role

Give the second account read-only access to Compute Engine in the dev project:

```bash
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/compute.viewer
```

Log in to the console as `tester@gmail.com` in a private browser window, and open the dev project.

- **Compute Engine > VM instances** opens. There are no VMs, but no error either.
- **Cloud Storage > Buckets** shows a permission error. The role covers Compute Engine only.
- Trying to create a VM fails.

## Step 5: Remove the role

```bash
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/compute.viewer
```

Refresh the tester's window. Access is gone, usually within a minute, sometimes up to a few minutes.

## Step 6: Create a custom role

Create a role that can only list buckets and read their settings:

```bash
gcloud iam roles create bucketLister --project=$DEV_PROJECT \
  --title="Bucket lister" \
  --description="List buckets and read bucket metadata" \
  --permissions=storage.buckets.list,storage.buckets.get \
  --stage=GA

gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=projects/$DEV_PROJECT/roles/bucketLister
```

As the tester, the list of buckets now opens, but opening a bucket to see its files fails.

Custom roles need care: when Google adds a permission to a product, predefined roles get it and your custom role doesn't.

## Step 7: Clean up

```bash
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=projects/$DEV_PROJECT/roles/bucketLister
gcloud iam roles delete bucketLister --project=$DEV_PROJECT
```

A deleted custom role is kept for 7 days and can be restored with `undelete`. Its ID can't be reused for 37 days.

## What you learned

- Access is a role granted to a principal on a resource. Permissions come only through roles.
- Prefer predefined roles. Basic roles are far too broad.
- Changes take effect within minutes, not always at once.
- Custom roles fill gaps, but don't get new permissions automatically.

## Exercise

Find the predefined role that lets someone read data in BigQuery tables but not run queries. Then find the role they also need to run queries. Hint: `gcloud iam roles list --filter="name:roles/bigquery"`.

## Next steps

- Next tutorial: [Grant access to a group](grant-access-to-a-group.md)
- All tutorials for this stage: [Stage 2: Identity and access](README.md#stage-2-identity-and-access)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-2-identity-and-access), stage 2

## Sources

- [IAM overview](https://docs.cloud.google.com/iam/docs/overview)
- [Roles and permissions](https://docs.cloud.google.com/iam/docs/roles-overview)
- [Manage access to projects](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access)
- [Create and manage custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles)
