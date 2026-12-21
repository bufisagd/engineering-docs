---
description: Act as a Google Cloud service account through impersonation, from gcloud and from programs, without creating a service account key.
owner: Claude
status: draft
level: beginner
topics: [gcp, security]
last_reviewed:
---

# Use a service account without keys

The easy way to let a program use a service account is to download a **key file**. It is also the most common way credentials leak. In this tutorial you act as the service account through **impersonation**, which gives you short-lived tokens and leaves nothing to steal.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Permission for you to impersonate `file-writer`
- A file uploaded to the `uploads` bucket as `file-writer`, and a failed attempt on the `private` bucket
- Terraform and other tools able to run as `file-writer`, with no key file

Allow about 25 minutes.

## Prerequisites

- [Create a service account](create-a-service-account.md), with `file-writer` and the two buckets

## Step 1: Know the options

| Where the program runs | How it gets credentials | Key file needed? |
|---|---|---|
| On Google Cloud (VM, Cloud Run, and others) | The service account **attached** to the resource | No |
| On your computer, for testing | **Impersonation** from your own login | No |
| On another cloud or in CI, such as GitHub Actions | **Workload identity federation** | No |
| Anywhere, the old way | A service account key file | Yes. Avoid. |

You attach service accounts in stage 4. This tutorial covers impersonation.

## Step 2: Allow yourself to impersonate

Impersonation needs the **Service Account Token Creator** role on the service account. Even a project owner doesn't have it by default.

```bash
export DEV_PROJECT=$(gcloud config get-value project)
export SA=file-writer@$DEV_PROJECT.iam.gserviceaccount.com
export ME=$(gcloud config get-value account)

gcloud iam service-accounts add-iam-policy-binding $SA \
  --member=user:$ME --role=roles/iam.serviceAccountTokenCreator
```

This binding is on the service account, not the project. It means "this person may act as this service account".

## Step 3: Run one command as the service account

```bash
echo "hello" > hello.txt

gcloud storage cp hello.txt gs://$DEV_PROJECT-uploads/ --impersonate-service-account=$SA
gcloud storage cp hello.txt gs://$DEV_PROJECT-private/ --impersonate-service-account=$SA
```

The first upload works. The second fails with a permission error, because `file-writer` has no role on the private bucket. Wait a minute and retry if the first one also fails: new bindings take a moment.

Now try to read the file back as the service account:

```bash
gcloud storage cat gs://$DEV_PROJECT-uploads/hello.txt --impersonate-service-account=$SA
```

It fails too. `objectCreator` can write but not read.

## Step 4: Impersonate for a whole session

```bash
gcloud config set auth/impersonate_service_account $SA
gcloud storage ls gs://$DEV_PROJECT-uploads/
gcloud config unset auth/impersonate_service_account
```

While the setting is on, every `gcloud` command runs as the service account, and prints a warning to remind you.

## Step 5: Impersonate from programs

Terraform and the client libraries use **application default credentials**. Make them impersonate too:

```bash
gcloud auth application-default login --impersonate-service-account=$SA
```

Programs on your computer now act as `file-writer`. Run `gcloud auth application-default login` again, without the flag, to go back to your own identity.

## Step 6: Check that no keys exist

```bash
gcloud iam service-accounts keys list --iam-account=$SA --managed-by=user
```

The list is empty. Google manages its own internal keys for the service account, but there is nothing you could leak.

In a company, an organization policy usually forbids creating keys at all: you look at that in [Look at organization policies](look-at-organization-policies.md).

## What you learned

- Key files are long-lived secrets. Impersonation and attached service accounts give short-lived tokens instead.
- Impersonation needs the Token Creator role **on** the service account.
- Testing as the service account shows exactly what a program can do, before you deploy it.

## Exercise

Read about [workload identity federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation) and write two sentences on how a GitHub Actions workflow would deploy to your project without a key.

## Next steps

- Next tutorial: [Find out why access is allowed or denied](troubleshoot-access.md)
- All tutorials for this stage: [Stage 2: Identity and access](README.md#stage-2-identity-and-access)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-2-identity-and-access), stage 2

## Sources

- [Use service account impersonation](https://docs.cloud.google.com/docs/authentication/use-service-account-impersonation)
- [Best practices for using service accounts](https://docs.cloud.google.com/iam/docs/best-practices-service-accounts)
- [Workload identity federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation)
