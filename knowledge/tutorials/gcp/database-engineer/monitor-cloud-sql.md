---
description: Read the key Cloud SQL for PostgreSQL metrics in Cloud Monitoring, and create alert policies for CPU, disk use, connections, and replication lag.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, monitoring]
last_reviewed:
---

# Monitor Cloud SQL

Cloud SQL sends metrics to Cloud Monitoring without an agent. In this tutorial you learn which ones matter for a PostgreSQL database, and add alerts so you hear about trouble before your users do.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A list of the metrics to watch, and where to find them
- Alert policies for CPU above 80%, disk above 85%, and connections above 40 (of 50)
- An alert that fired during a `pgbench` load test

Allow about 35 minutes.

## Prerequisites

- The [stage 3 tutorials](README.md#stage-3-backup-high-availability-and-disaster-recovery)
- [Create an alert](../foundations/create-an-alert.md), for the email channel and the alert policy format

Cloud SQL metrics are free. Each alert policy costs a few cents a month.

## Step 1: Learn the key metrics

All Cloud SQL metrics start with `cloudsql.googleapis.com/database/` and use the resource type `cloudsql_database`, with the label `database_id` set to `PROJECT_ID:INSTANCE`.

| Metric | Watch for |
|---|---|
| `cpu/utilization` | Above 80% for minutes |
| `memory/components` (usage, cache) | Little free memory, and the cache shrinking |
| `disk/utilization` | Above 85%, or growing fast; auto-increase costs money and never shrinks |
| `postgresql/num_backends` | Close to `max_connections` |
| `replication/replica_lag` | More seconds than your reads can accept |
| `postgresql/transaction_id_utilization` | Rising toward wraparound; autovacuum isn't keeping up |
| `postgresql/deadlock_count` | Any deadlocks |

Open **SQL > learn-pg > Overview** in the console for the main charts, or **Monitoring > Metrics explorer** for any metric.

## Step 2: Create the CPU alert

Write the policy file, as in the foundations path. Replace the project ID and the channel:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
CHANNEL=$(gcloud beta monitoring channels list --filter='displayName="My email"' --format="value(name)")

cat > sql-cpu.json <<JSON
{
  "displayName": "learn-pg CPU above 80%",
  "combiner": "OR",
  "conditions": [{
    "displayName": "CPU above 80% for 5 minutes",
    "conditionThreshold": {
      "filter": "metric.type=\"cloudsql.googleapis.com/database/cpu/utilization\" AND resource.type=\"cloudsql_database\" AND resource.labels.database_id=\"$DEV_PROJECT:learn-pg\"",
      "aggregations": [{"alignmentPeriod": "60s", "perSeriesAligner": "ALIGN_MEAN"}],
      "comparison": "COMPARISON_GT",
      "thresholdValue": 0.8,
      "duration": "300s"
    }
  }],
  "notificationChannels": ["$CHANNEL"],
  "documentation": {"content": "Check Query insights for the top queries on learn-pg.", "mimeType": "text/markdown"}
}
JSON

gcloud monitoring policies create --policy-from-file=sql-cpu.json
```

## Step 3: Create the disk and connection alerts

Copy the file twice and change three things in each:

| File | `displayName` | Metric in `filter` | `thresholdValue` |
|---|---|---|---|
| `sql-disk.json` | `learn-pg disk above 85%` | `cloudsql.googleapis.com/database/disk/utilization` | `0.85` |
| `sql-conn.json` | `learn-pg connections above 40` | `cloudsql.googleapis.com/database/postgresql/num_backends` | `40` |

For connections, use `ALIGN_MAX` and a `duration` of `60s`: a short burst to the limit already fails logins.

```bash
gcloud monitoring policies create --policy-from-file=sql-disk.json
gcloud monitoring policies create --policy-from-file=sql-conn.json
```

## Step 4: Trigger an alert

On `pg-client`, open many connections through the proxy and hold them:

```bash
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
export PATH=/usr/lib/postgresql/18/bin:$PATH
export PGHOST=127.0.0.1 PGUSER=pg-client@jdoe-learn-dev-4821.iam PGDATABASE=appdb
pgbench -c 45 -T 300 -P 30
```

Within a few minutes, the connections alert opens an incident and you get an email. If the CPU stays high long enough, that alert fires too.

## Step 5: Plan the replication lag alert

`learn-pg` has no replica now. When you add one, create a fourth policy on `cloudsql.googleapis.com/database/replication/replica_lag` for the **replica's** `database_id`, with a threshold in seconds, such as `30`.

## What you learned

- Cloud SQL metrics need no agent; filter them by `database_id`.
- Alert on CPU, disk, connections, and replica lag, and on transaction ID use for long-running databases.
- Test each alert with real load.

## Exercise

Add an alert on `postgresql/transaction_id_utilization` above 50%. Explain what it means when it fires, and what you would check first.

## Next steps

- Next tutorial: [Find slow queries](find-slow-queries.md)
- All tutorials for this stage: [Stage 4: Monitoring, performance, and upgrades](README.md#stage-4-monitoring-performance-and-upgrades)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-4-monitoring-performance-and-upgrades), stage 4

## Sources

- [Monitor Cloud SQL instances](https://docs.cloud.google.com/sql/docs/postgres/monitor-instance)
- [Cloud SQL metrics](https://docs.cloud.google.com/monitoring/api/metrics_gcp_c#gcp-cloudsql)
- [Create alerting policies by using the API](https://docs.cloud.google.com/monitoring/alerts/using-alerting-api)
