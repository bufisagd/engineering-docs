---
description: Choose Cloud Storage classes, change the class of an object, and add a lifecycle rule that deletes files older than seven days.
owner: Claude
status: draft
level: beginner
topics: [gcp, storage]
last_reviewed:
---

# Store files in Cloud Storage

Cloud Storage keeps files, called **objects**, in **buckets**. In this tutorial you learn how storage classes change the price, and you let a lifecycle rule clean up old files for you.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A lifecycle rule on `gs://$DEV_PROJECT-uploads` that deletes objects older than seven days
- An understanding of storage classes, soft delete, and versioning

Allow about 25 minutes.

## Prerequisites

- [Create a VM](create-a-vm.md)

The files in this tutorial are a few bytes. Storage costs fractions of a cent.

## Step 1: Learn the storage classes

Every object has a storage class. Colder classes cost less to store and more to read, and charge for a **minimum storage duration**: deleting an object early still bills the full period.

| Class | Minimum duration | Use for |
|---|---|---|
| Standard | None | Data you read often |
| Nearline | 30 days | Data you read about once a month |
| Coldline | 90 days | Data you read about once a quarter |
| Archive | 365 days | Backups and records you rarely read |

All classes are equally fast to read and equally durable. Only the price changes. **Autoclass** can move objects between classes for you, based on how often they are read.

## Step 2: Look at a bucket

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud storage buckets describe gs://$DEV_PROJECT-uploads \
  --format="yaml(location,default_storage_class,soft_delete_policy,lifecycle_config)"
gcloud storage ls -l gs://$DEV_PROJECT-uploads/vm/
```

The bucket is in `EUROPE-WEST1`, its default class is `STANDARD`, and it has a **soft delete** policy: deleted objects can be restored for 7 days by default.

## Step 3: Change the class of one object

```bash
gcloud storage objects update gs://$DEV_PROJECT-uploads/vm/test.txt --storage-class=NEARLINE
gcloud storage objects describe gs://$DEV_PROJECT-uploads/vm/test.txt --format="value(storage_class)"
```

The object is now `NEARLINE`. Changing the default class of the bucket only affects new objects.

## Step 4: Add a lifecycle rule

Write a rule file that deletes objects older than seven days, and moves objects to Nearline after one day:

```bash
cat > lifecycle.json <<'JSON'
{
  "rule": [
    {
      "action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
      "condition": {"age": 1, "matchesStorageClass": ["STANDARD"]}
    },
    {
      "action": {"type": "Delete"},
      "condition": {"age": 7}
    }
  ]
}
JSON

gcloud storage buckets update gs://$DEV_PROJECT-uploads --lifecycle-file=lifecycle.json
gcloud storage buckets describe gs://$DEV_PROJECT-uploads --format="json(lifecycle_config)"
```

`age` counts days since the object was created. Lifecycle rules run in the background, so an object may stay up to a day after it matches.

The first rule is only an example: moving tiny files that live seven days to Nearline costs more than it saves, because of the 30-day minimum. Remove it in the exercise.

## Step 5: Know soft delete and versioning

- **Soft delete** keeps deleted objects for a period, 7 days by default, so you can restore them. It is on for new buckets, and you pay for the kept data.
- **Object versioning** keeps old versions when an object is overwritten or deleted. Use it with a lifecycle rule such as `numNewerVersions`, or old versions grow forever.

List and restore a soft-deleted object:

```bash
gcloud storage rm gs://$DEV_PROJECT-uploads/vm/test.txt
gcloud storage ls --soft-deleted gs://$DEV_PROJECT-uploads/vm/
gcloud storage restore gs://$DEV_PROJECT-uploads/vm/test.txt#GENERATION
```

Replace `GENERATION` with the number shown by the `ls` command.

## What you learned

- Storage classes change the price, not the speed. Colder classes have a minimum storage duration.
- Lifecycle rules delete or move objects by age, with no code.
- Soft delete and versioning protect against mistakes, and both cost storage.

## Exercise

Rewrite `lifecycle.json` with only the delete rule, apply it, and explain why the Nearline rule was a bad fit for this bucket.

## Next steps

- Next tutorial: [Control bucket access](control-bucket-access.md)
- All tutorials for this stage: [Stage 4: Compute and storage basics](README.md#stage-4-compute-and-storage-basics)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-4-compute-and-storage-basics), stage 4

## Sources

- [Storage classes](https://docs.cloud.google.com/storage/docs/storage-classes)
- [Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle)
- [Soft delete](https://docs.cloud.google.com/storage/docs/soft-delete)
- [Object versioning](https://docs.cloud.google.com/storage/docs/object-versioning)
- [Autoclass](https://docs.cloud.google.com/storage/docs/autoclass)
