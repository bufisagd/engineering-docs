---
description: Create a Google Cloud service account and grant it access to a single bucket, not the whole project.
owner: Claude
status: draft
level: beginner
topics: [gcp, security]
last_reviewed:
---

# Create a service account

Programs need an identity too. In this tutorial you create a **service account** for a small program, and give it permission to write to one bucket only, instead of the whole project.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A service account called `file-writer`
- Two buckets, where the service account may write to one and has no access to the other

Allow about 20 minutes.

## Prerequisites

- [Grant and remove roles](grant-and-remove-roles.md)

Service accounts are free. The buckets hold almost nothing.

## Step 1: Understand service accounts

A service account is an identity for a program, with an email address like `file-writer@PROJECT_ID.iam.gserviceaccount.com`. It is two things at once:

- A **principal**: you grant it roles, like a user.
- A **resource**: you grant people roles **on** it, to control who may use it.

Google also creates service accounts for its own services, called **service agents**. You saw them in the project policy. Don't use or remove them.

## Step 2: Create the service account

```bash
export DEV_PROJECT=$(gcloud config get-value project)

gcloud iam service-accounts create file-writer \
  --display-name="Writes files to the upload bucket"

export SA=file-writer@$DEV_PROJECT.iam.gserviceaccount.com
gcloud iam service-accounts describe $SA
```

## Step 3: Create two buckets

```bash
gcloud storage buckets create gs://$DEV_PROJECT-uploads --location=europe-west1 --uniform-bucket-level-access
gcloud storage buckets create gs://$DEV_PROJECT-private --location=europe-west1 --uniform-bucket-level-access
```

## Step 4: Grant access on the bucket, not the project

Grant the role on the `uploads` bucket only:

```bash
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-uploads \
  --member=serviceAccount:$SA --role=roles/storage.objectCreator
```

`roles/storage.objectCreator` can create objects, but not read, overwrite, or delete them. It fits a program that only uploads.

Compare the two places a role can be granted:

```bash
gcloud projects get-iam-policy $DEV_PROJECT --flatten="bindings[].members" \
  --filter="bindings.members:$SA" --format="value(bindings.role)"
gcloud storage buckets get-iam-policy gs://$DEV_PROJECT-uploads
```

The first command shows nothing: the service account has no role on the project. The second shows the role on the bucket.

Granting a storage role on the project would give access to **every** bucket in it, including ones created later.

## Step 5: Check what it may do

You test this for real in the next tutorial, by acting as the service account. For now, ask the Policy Troubleshooter:

```bash
gcloud policy-intelligence troubleshoot-policy iam \
  //storage.googleapis.com/projects/_/buckets/$DEV_PROJECT-private \
  --principal-email=$SA --permission=storage.objects.create
```

The result says access is **not granted** for the private bucket. Run it again with the `uploads` bucket: access is granted, and the output names the binding that grants it.

## What you learned

- A service account is an identity for a program, and also a resource that people need permission to use.
- Grant roles on the smallest resource that works, such as one bucket.
- Choose the narrowest role: creating files is not the same as reading or deleting them.

## Exercise

Find the predefined role that lets a program read files from a bucket but not write them, and grant it to `file-writer` on the `private` bucket. Check the result with the troubleshooter, then remove it.

## Next steps

- Next tutorial: [Use a service account without keys](use-a-service-account-without-keys.md)
- All tutorials for this stage: [Stage 2: Identity and access](README.md#stage-2-identity-and-access)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-2-identity-and-access), stage 2

## Sources

- [Service accounts overview](https://docs.cloud.google.com/iam/docs/service-account-overview)
- [Create service accounts](https://docs.cloud.google.com/iam/docs/service-accounts-create)
- [IAM roles for Cloud Storage](https://docs.cloud.google.com/storage/docs/access-control/iam-roles)
