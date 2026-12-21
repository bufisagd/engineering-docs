---
description: Move Terraform state from your computer to a versioned Cloud Storage bucket with the gcs backend, and see how state locking protects it.
owner: Claude
status: draft
level: intermediate
topics: [gcp, automation, storage]
last_reviewed:
---

# Store Terraform state in a bucket

A state file on your laptop works for one person. A team needs one copy that everyone uses, that only one person changes at a time, and that can be recovered. In this tutorial you move the state to a Cloud Storage bucket.

> **Status: draft.** Based on the Google Cloud documentation and the Terraform documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A bucket, `gs://$DEV_PROJECT-tfstate`, with versioning on
- The state of `~/learn-terraform` in that bucket, and no state file on your computer
- A `.gitignore` that keeps state and plugins out of Git

Allow about 20 minutes.

## Prerequisites

- [Write your first Terraform](write-your-first-terraform.md), with the bucket from its exercise created

The state file is a few kilobytes.

## Step 1: Create the state bucket

Create it with `gcloud`, not with the Terraform folder that uses it. Otherwise destroying that folder would delete its own state.

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud storage buckets create gs://$DEV_PROJECT-tfstate \
  --location=europe-west1 \
  --uniform-bucket-level-access \
  --public-access-prevention
gcloud storage buckets update gs://$DEV_PROJECT-tfstate --versioning
```

**Versioning** keeps every old copy of the state. If a change goes wrong, you can get the previous state back.

## Step 2: Add a backend

Create `backend.tf` in `~/learn-terraform`. Replace the bucket name with yours:

```hcl
terraform {
  backend "gcs" {
    bucket = "jdoe-learn-dev-4821-tfstate"
    prefix = "learn-terraform"
  }
}
```

`prefix` is a folder in the bucket. Use one prefix per configuration, so many configurations can share the bucket.

The backend block can't use variables. That is why the name is written out.

## Step 3: Migrate the state

```bash
cd ~/learn-terraform
terraform init -migrate-state
```

Terraform asks whether to copy the existing state to the new backend. Answer `yes`. Then check:

```bash
gcloud storage ls gs://$DEV_PROJECT-tfstate/learn-terraform/
terraform state list
```

The bucket has `default.tfstate`, and `state list` still shows the bucket resource. Remove the local copies, which are now out of date:

```bash
rm -f terraform.tfstate terraform.tfstate.backup
terraform plan
```

The plan says `No changes`: Terraform reads the state from the bucket.

## Step 4: See the lock

The `gcs` backend **locks** the state while a command runs, so two people can't change it at once. Open two terminals in `~/learn-terraform`. In the first:

```bash
terraform apply
```

Don't answer yet. In the second, while the first waits:

```bash
terraform plan
gcloud storage ls gs://$DEV_PROJECT-tfstate/learn-terraform/
```

The plan fails with `Error acquiring the state lock`, and the bucket has a `default.tflock` object. Answer `no` in the first terminal; the lock goes away.

If a crash ever leaves a lock behind, `terraform force-unlock LOCK_ID` removes it. Only use it when you are sure nothing else is running.

## Step 5: Keep state out of Git

Create `.gitignore` in `~/learn-terraform`:

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash.log
```

Do commit `.terraform.lock.hcl`. It records the exact provider versions, so everyone uses the same ones.

## Step 6: Control who can read the state

The state can hold secrets. Only the people and service accounts that run Terraform should read the state bucket. Check who can:

```bash
gcloud storage buckets get-iam-policy gs://$DEV_PROJECT-tfstate
```

## What you learned

- Remote state in a bucket gives a team one copy, with locking and old versions.
- Create the state bucket outside the configuration that uses it.
- Never commit state. Do commit the lock file for providers.

## Exercise

List the old versions of the state with `gcloud storage ls --all-versions gs://$DEV_PROJECT-tfstate/learn-terraform/`. Make a change with `terraform apply`, and list them again. How would you restore the previous version?

## Next steps

- Next tutorial: [Use modules and variables](use-modules-and-variables.md)
- All tutorials for this stage: [Stage 7: Infrastructure as code](README.md#stage-7-infrastructure-as-code)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-7-infrastructure-as-code), stage 7

## Sources

- [Store Terraform state in a Cloud Storage bucket](https://docs.cloud.google.com/docs/terraform/resource-management/store-state)
- [Backend type: gcs](https://developer.hashicorp.com/terraform/language/backend/gcs)
- [Object versioning](https://docs.cloud.google.com/storage/docs/object-versioning)
