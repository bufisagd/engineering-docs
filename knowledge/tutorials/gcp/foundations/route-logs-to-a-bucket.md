---
description: Create a Cloud Logging log bucket with one-year retention and a sink that routes audit logs into it, and learn how to send logs to BigQuery.
owner: Claude
status: draft
level: intermediate
topics: [gcp, monitoring, security]
last_reviewed:
---

# Route logs to a bucket

Most logs are kept for 30 days. Audit logs often must be kept longer, for compliance or investigations. In this tutorial you create a **log bucket** with a one-year retention, and a **sink** that copies audit logs into it.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A log bucket, `audit-logs`, in `europe-west1`, that keeps logs for 365 days, with Log Analytics turned on
- A sink, `audit-to-bucket`, that routes all audit logs of the project into it

Allow about 25 minutes.

## Prerequisites

- [Find who changed what](find-who-changed-what.md)

Log storage is free for the first 30 days. Logs kept longer are charged per GiB per month. Audit logs from a learning project are tiny.

## Step 1: Understand how logs are routed

Every log entry goes through the **Log Router**. Sinks decide where each entry goes:

| Default bucket or sink | What it keeps | Retention |
|---|---|---|
| `_Required` | Admin Activity, System Event, and some other audit logs | 400 days, can't be changed |
| `_Default` | Everything else that isn't excluded | 30 days, can be changed |

A sink has a **filter** (which entries) and a **destination**: a log bucket, a BigQuery dataset, a Cloud Storage bucket, Pub/Sub, or another project. An entry can match many sinks.

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud logging sinks list
gcloud logging buckets list --location=global
```

## Step 2: Create a log bucket

```bash
gcloud logging buckets create audit-logs \
  --location=europe-west1 \
  --retention-days=365 \
  --enable-analytics \
  --description="Audit logs kept for one year"
```

- `--location` keeps the logs in that region.
- `--enable-analytics` turns on Log Analytics, so you can query the bucket with SQL.
- With `gcloud logging buckets update --locked`, no one can delete the bucket or shorten its retention. Locking can't be undone, so don't do it here.

## Step 3: Create a sink

```bash
gcloud logging sinks create audit-to-bucket \
  logging.googleapis.com/projects/$DEV_PROJECT/locations/europe-west1/buckets/audit-logs \
  --log-filter='logName:"cloudaudit.googleapis.com"' \
  --description="All audit logs to the one-year bucket"
```

The filter matches all audit log types. For a log bucket in the same project, the sink needs no extra permission.

## Step 4: Check that logs arrive

Make a change that creates an audit entry, such as a label on the uploads bucket:

```bash
gcloud storage buckets update gs://$DEV_PROJECT-uploads --update-labels=checked=yes
```

After a minute or two, read from the new bucket only:

```bash
gcloud logging read 'protoPayload.methodName:"storage.buckets.update"' \
  --bucket=audit-logs --location=europe-west1 --view=_AllLogs \
  --freshness=1h --limit=3 \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName)"
```

Sinks only route new entries. Logs from before the sink existed stay where they were.

## Step 5: Query with Log Analytics

In the console, open **Logging > Log Analytics**, choose the `audit-logs` bucket, and run:

```sql
SELECT
  timestamp,
  proto_payload.audit_log.authentication_info.principal_email AS who,
  proto_payload.audit_log.method_name AS what
FROM `PROJECT_ID.europe-west1.audit-logs._AllLogs`
ORDER BY timestamp DESC
LIMIT 20
```

Replace `PROJECT_ID`. The console shows the exact table name and the columns for your bucket; if a column name differs, pick it from the schema panel.

## Step 6: Know the BigQuery option

To analyze logs with other data, or keep them in a data warehouse, route them to a BigQuery dataset instead. The sink gets a **writer identity**, a service account that you must grant `roles/bigquery.dataEditor` on the dataset:

```bash
gcloud logging sinks describe SINK_NAME --format="value(writerIdentity)"
```

The data engineer path uses BigQuery in depth.

## What you learned

- The Log Router sends every entry to the sinks whose filter matches.
- `_Required` keeps audit activity for 400 days; `_Default` keeps the rest for 30 days.
- A log bucket of your own sets the region and retention, and can be queried with SQL.

## Exercise

Add an **exclusion** to the `_Default` sink that drops `DEBUG` entries, with `gcloud logging sinks update _Default --add-exclusion=name=no-debug,filter='severity=DEBUG'`. Explain why you would do this, and why you must never exclude audit logs from your own audit sink.

## Next steps

- Next tutorial: [Build a dashboard](build-a-dashboard.md)
- All tutorials for this stage: [Stage 5: Logging and monitoring](README.md#stage-5-logging-and-monitoring)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-5-logging-and-monitoring), stage 5

## Sources

- [Routing and storage overview](https://docs.cloud.google.com/logging/docs/routing/overview)
- [Configure log buckets](https://docs.cloud.google.com/logging/docs/buckets)
- [Route logs to supported destinations](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)
- [Log Analytics](https://docs.cloud.google.com/logging/docs/log-analytics)
