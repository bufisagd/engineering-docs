---
description: Protect Cloud Storage buckets with uniform bucket-level access and public access prevention, and see why public buckets cause data leaks.
owner: Claude
status: draft
level: beginner
topics: [gcp, security, storage]
last_reviewed:
---

# Control bucket access

Many data leaks start with a bucket that someone made public "for a minute". In this tutorial you turn on the two settings that make that hard: **uniform bucket-level access** and **public access prevention**.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Both buckets checked for uniform bucket-level access
- Public access prevention enforced on both, and a failed attempt to make one public
- A way to share a file for a short time without making it public

Allow about 20 minutes.

## Prerequisites

- [Store files in Cloud Storage](store-files-in-cloud-storage.md)

These settings are free.

## Step 1: Understand the two ways to grant access

| Model | How access is granted | Risk |
|---|---|---|
| **Fine-grained** | IAM on the bucket, plus an ACL (access control list) on each object | Access is spread over many objects and hard to review |
| **Uniform bucket-level access** | IAM on the bucket only. Object ACLs are turned off. | One place to look |

You created both buckets with `--uniform-bucket-level-access` in stage 2. Use it on every new bucket.

## Step 2: Check the settings

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

for b in uploads private; do
  gcloud storage buckets describe gs://$DEV_PROJECT-$b \
    --format="default(name,uniform_bucket_level_access,public_access_prevention)"
done
```

Uniform access is `true`. Public access prevention is probably `inherited`: the bucket follows the organization policy, and with no organization that means it is **not** enforced.

## Step 3: Enforce public access prevention

```bash
for b in uploads private; do
  gcloud storage buckets update gs://$DEV_PROJECT-$b --public-access-prevention
done
```

Run the describe command again. It now shows `enforced`.

## Step 4: Try to make a bucket public

```bash
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-private \
  --member=allUsers --role=roles/storage.objectViewer
```

The command fails. `allUsers` (anyone on the internet) and `allAuthenticatedUsers` (anyone with any Google account) can't be granted roles while public access prevention is enforced.

`allAuthenticatedUsers` sounds safe but isn't: anyone can create a Google account.

## Step 5: Share a file for a short time

To give one person a file without making anything public, use a **signed URL**. It works for a set time and is signed by a service account. The service account needs read access to the object, and you need the Token Creator role on the service account, which you set up in stage 2 for `file-writer`.

`file-writer` can't read objects, so this is shown and not run:

```bash
gcloud storage sign-url gs://BUCKET/report.csv \
  --duration=1h \
  --impersonate-service-account=READER_SA_EMAIL
```

Anyone with the URL can download the file until it expires. Treat it like a password.

## Step 6: Set the guardrail for everyone

With an organization, two organization policies enforce these settings on every bucket:

- `storage.uniformBucketLevelAccess`
- `storage.publicAccessPrevention`

Check them on your project, as in the stage 2 tutorial [Look at organization policies](look-at-organization-policies.md):

```bash
gcloud org-policies describe storage.publicAccessPrevention --project=$DEV_PROJECT --effective
```

## What you learned

- Uniform bucket-level access keeps all access in IAM on the bucket.
- Public access prevention blocks `allUsers` and `allAuthenticatedUsers`, even by mistake.
- Use a signed URL, not a public bucket, to share a file for a short time.

## Exercise

Create a third bucket with fine-grained access (`--no-uniform-bucket-level-access`). Upload a file and list its ACL with `gcloud storage objects describe`. Then turn on uniform access for the bucket, and delete the bucket.

## Next steps

- Next tutorial: [Run a scheduled job on Cloud Run](run-a-scheduled-job-on-cloud-run.md)
- All tutorials for this stage: [Stage 4: Compute and storage basics](README.md#stage-4-compute-and-storage-basics)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-4-compute-and-storage-basics), stage 4

## Sources

- [Uniform bucket-level access](https://docs.cloud.google.com/storage/docs/uniform-bucket-level-access)
- [Public access prevention](https://docs.cloud.google.com/storage/docs/public-access-prevention)
- [Use public access prevention](https://docs.cloud.google.com/storage/docs/using-public-access-prevention)
- [Signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)
