---
description: Find and filter Google Cloud log entries with gcloud and the logging query language, by resource, severity, time, and text.
owner: Claude
status: draft
level: intermediate
topics: [gcp, monitoring, troubleshooting]
last_reviewed:
---

# Search logs

When something breaks, logs tell you what happened. In this tutorial you learn to find the entries you need with the **logging query language**, from the command line and in the console.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Queries that find logs by resource, severity, time, and text
- The logs of the Cloud Run job from stage 4, and the VM's system logs

Allow about 25 minutes.

## Prerequisites

- The [stage 4 tutorials](README.md#stage-4-compute-and-storage-basics)

Reading logs is free. Cloud Logging includes 50 GiB of log ingestion per project each month for free.

## Step 1: Learn what a log entry contains

Every entry has the same main fields:

| Field | Example |
|---|---|
| `timestamp` | `2026-12-18T10:00:03Z` |
| `severity` | `DEFAULT`, `INFO`, `WARNING`, `ERROR` |
| `resource.type` and `resource.labels` | `cloud_run_job`, with `job_name` |
| `logName` | `projects/PROJECT_ID/logs/run.googleapis.com%2Fstdout` |
| `textPayload`, `jsonPayload`, or `protoPayload` | The message itself |

## Step 2: Read the newest entries

```bash
gcloud config configurations activate learn-dev
gcloud logging read --limit=10 --format="table(timestamp,severity,resource.type,logName.basename())"
```

`gcloud logging read` shows entries from the last day by default. Change that with `--freshness`, such as `--freshness=7d`.

## Step 3: Filter by resource

Filters are written in the logging query language. Find the Cloud Run job's output:

```bash
gcloud logging read 'resource.type="cloud_run_job" AND resource.labels.job_name="file-job"' \
  --limit=10 --format="value(timestamp,textPayload)"
```

Find the cron runs on the VM, through its system log. Without the Ops Agent, a VM only sends a few logs; tutorial 4 installs the agent.

```bash
gcloud logging read 'resource.type="gce_instance" AND logName:"syslog" AND textPayload:"CRON"' \
  --freshness=1d --limit=5 --format="value(timestamp,textPayload)"
```

If you see nothing, that is expected until the Ops Agent sends the syslog.

## Step 4: Learn the operators

| Operator | Meaning | Example |
|---|---|---|
| `=` | Equals | `severity="ERROR"` |
| `>=` | Greater or equal, also for severity | `severity>=WARNING` |
| `:` | Has, or contains | `textPayload:"permission"` |
| `=~` | Matches a regular expression | `resource.labels.job_name=~"^file-"` |
| `AND`, `OR`, `NOT` | Combine | `NOT severity="DEBUG"` |

Find every warning or worse from the last hour:

```bash
gcloud logging read 'severity>=WARNING' --freshness=1h --limit=20 \
  --format="table(timestamp,severity,resource.type,logName.basename())"
```

Search any field for a word:

```bash
gcloud logging read '"denied"' --freshness=1d --limit=5
```

A bare string searches all fields. It is slower; add a resource type when you can.

## Step 5: Use the Logs Explorer

Open **Logging > Logs Explorer** in the console. Paste one of the filters above into the query box and run it. The console adds:

- A histogram of entries over time, to see when a problem started
- Buttons to show entries before and after one entry
- **Log Analytics**, to query logs with SQL, on log buckets where it is turned on

Save a query you will use again with **Save**.

## What you learned

- Every entry has a timestamp, severity, resource, log name, and payload.
- Filter by resource first, then by severity, text, or time.
- `gcloud logging read` and the Logs Explorer use the same query language.

## Exercise

Make the Cloud Run job fail: run it with `gcloud run jobs execute file-job --region=europe-west1 --args='^;^-c;exit 3'`. Then write one query that finds only the failed execution's log entries.

## Next steps

- Next tutorial: [Find who changed what](find-who-changed-what.md)
- All tutorials for this stage: [Stage 5: Logging and monitoring](README.md#stage-5-logging-and-monitoring)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-5-logging-and-monitoring), stage 5

## Sources

- [Cloud Logging overview](https://docs.cloud.google.com/logging/docs/overview)
- [Logging query language](https://docs.cloud.google.com/logging/docs/view/logging-query-language)
- [gcloud logging read](https://docs.cloud.google.com/sdk/gcloud/reference/logging/read)
- [Cloud Logging pricing](https://cloud.google.com/stackdriver/pricing)
