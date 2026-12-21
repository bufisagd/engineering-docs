---
description: Use Cloud Audit Logs to find who created or changed a Google Cloud resource, and turn on data access logs for Cloud Storage.
owner: Claude
status: draft
level: intermediate
topics: [gcp, security, monitoring]
last_reviewed:
---

# Find who changed what

Someone changed a firewall rule last night. Who? In this tutorial you answer questions like that with **Cloud Audit Logs**, and turn on the logs that show who read your data.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- The audit log entry that shows who created `file-vm`
- A list of every change in the project in the last week
- Data access logs turned on for Cloud Storage, and an entry that shows `file-writer` writing a file

Allow about 25 minutes.

## Prerequisites

- [Search logs](search-logs.md)

Admin activity logs are free. Data access logs count toward your log ingestion: free up to 50 GiB a month, then charged. Turn them on with care in busy projects.

## Step 1: Learn the audit log types

| Log | What it records | On by default |
|---|---|---|
| **Admin Activity** | Changes to settings and resources, such as creating a VM | Yes, always, and can't be turned off |
| **Data Access** | Reading settings, and reading or writing user data | No, except for BigQuery |
| **System Event** | Changes Google makes, such as live migration of a VM | Yes, always |
| **Policy Denied** | Access denied by a security policy, such as VPC Service Controls | Yes |

Admin Activity logs are kept for 400 days in the `_Required` log bucket, for free.

## Step 2: Find who created the VM

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud logging read "logName=\"projects/$DEV_PROJECT/logs/cloudaudit.googleapis.com%2Factivity\" \
  AND protoPayload.methodName:\"compute.instances.insert\" \
  AND protoPayload.resourceName:\"file-vm\"" \
  --freshness=30d --limit=1 \
  --format="yaml(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName,protoPayload.resourceName)"
```

`principalEmail` is the person or service account that made the change. In audit logs, the key fields are in `protoPayload`:

- `authenticationInfo.principalEmail`: who
- `methodName`: what they did
- `resourceName`: to what
- `requestMetadata.callerIp`: from where

## Step 3: List every change in the last week

```bash
gcloud logging read "logName=\"projects/$DEV_PROJECT/logs/cloudaudit.googleapis.com%2Factivity\"" \
  --freshness=7d --limit=50 \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName,protoPayload.resourceName.basename())"
```

You see your own changes from stages 3 and 4, and some made by Google service agents.

Find changes to IAM policies only, which matter most for security:

```bash
gcloud logging read "logName:\"cloudaudit.googleapis.com%2Factivity\" AND protoPayload.methodName:\"SetIamPolicy\"" \
  --freshness=30d --limit=20 \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.serviceName,protoPayload.resourceName)"
```

## Step 4: Turn on data access logs for Cloud Storage

Data access logs are set in the project's IAM policy, in a section called `auditConfigs`. Download the policy:

```bash
gcloud projects get-iam-policy $DEV_PROJECT --format=yaml > policy.yaml
```

Add this block at the top level of `policy.yaml`, next to `bindings`. Keep the `etag` line as it is:

```yaml
auditConfigs:
- service: storage.googleapis.com
  auditLogConfigs:
  - logType: DATA_READ
  - logType: DATA_WRITE
```

Upload it:

```bash
gcloud projects set-iam-policy $DEV_PROJECT policy.yaml
```

The `etag` makes the upload fail if someone changed the policy since you downloaded it. If that happens, download it again and redo the edit.

You can also do this in the console, in **IAM & Admin > Audit logs**.

## Step 5: See who wrote a file

Run the Cloud Run job, which writes as `file-writer`:

```bash
gcloud run jobs execute file-job --region=europe-west1 --wait
```

Then find the entry. It can take a minute to appear:

```bash
gcloud logging read "logName=\"projects/$DEV_PROJECT/logs/cloudaudit.googleapis.com%2Fdata_access\" \
  AND protoPayload.serviceName=\"storage.googleapis.com\" \
  AND protoPayload.methodName=\"storage.objects.create\"" \
  --freshness=1h --limit=5 \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.resourceName.basename())"
```

The principal is `file-writer@...`.

## Step 6: Turn them off again (optional)

To stop the data access logs, remove the `auditConfigs` block from a fresh copy of the policy and upload it again. In a real project, keep them on for buckets that hold sensitive data, and route them to a bucket with a long retention, which is the next tutorial.

## What you learned

- Admin Activity logs record every change, always, for 400 days.
- `protoPayload.authenticationInfo.principalEmail` says who did it, and `methodName` says what.
- Data access logs are off by default, are set in `auditConfigs`, and can cost money.

## Exercise

Find out who last changed a firewall rule in `learn-vpc`, and when. Then find every action that `file-writer` took in the last day.

## Next steps

- Next tutorial: [Route logs to a bucket](route-logs-to-a-bucket.md)
- All tutorials for this stage: [Stage 5: Logging and monitoring](README.md#stage-5-logging-and-monitoring)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-5-logging-and-monitoring), stage 5

## Sources

- [Cloud Audit Logs overview](https://docs.cloud.google.com/logging/docs/audit)
- [Understand audit logs](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs)
- [Enable Data Access audit logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access)
