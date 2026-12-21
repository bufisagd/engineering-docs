---
description: Create errors in a hosted Supabase project, find them in the API and PostgreSQL logs, and read database metrics from the Prometheus-compatible Metrics API.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, monitoring]
last_reviewed:
---

# Monitor with logs and metrics

When a user reports "it doesn't work", the logs say what happened, and the metrics say whether the server had trouble. In this tutorial you cause errors in your hosted project, find them, and read the metrics.

> **Status: draft.** Based on the Supabase documentation, checked in December 2026. The steps need a hosted project, and have not been run.

## What you will have at the end

- Two errors, found in the logs
- A look at the metrics that a monitoring system would collect
- A list of values that deserve an alert

Allow about 35 minutes.

## Prerequisites

- The hosted project with the `notes` table, from [Deploy changes to a hosted project](deploy-changes.md)

No cost. The Free plan keeps logs for one day.

## Step 1: Cause two errors

```bash
source ~/.supabase-learn.env
# 1. A table that anon may not read
curl -s "$SUPABASE_URL/rest/v1/notes" -H "apikey: $PUBLISHABLE_KEY"; echo
# 2. A statement that fails in the database
psql "$DB_URL" -c "select 1/0"
```

The first returns code `42501`, and the second `division by zero`.

## Step 2: Find them in the dashboard

Open **Logs**. New events can take a moment to appear.

1. Set the time range to the last hour.
2. For **Log Type**, select **API Gateway**. Find the request to `/rest/v1/notes`, and open it to see its status code and path.
3. Change the log type to **Postgres**, and the level to error. Find `permission denied for table notes` and `division by zero`.

One failed request leaves traces in two places. The gateway log knows the **path and status**. The Postgres log knows the **reason**. Start with the gateway log to see who is affected, and then find the reason in the Postgres log at the same time.

## Step 3: Do the same with the CLI

In the folder `notes-app`, which is linked to the project:

```bash
supabase logs --remote --service postgres --level error --since 30m
```

Add `--output-format json` to process the result with a script. `supabase logs sources --remote` lists the services you can choose.

Logs are kept for a limited time: 1 day on Free, 7 on Pro, and 28 on Team. If you need them longer, export them with a log drain.

## Step 4: Read the metrics

Each project offers about 200 values in the Prometheus format. Read them once with your secret key:

```bash
curl -s "$SUPABASE_URL/customer/v1/privileged/metrics" --user "service_role:$SECRET_KEY" > metrics.txt
grep -c '^# TYPE' metrics.txt
grep '^# HELP' metrics.txt | grep -i -E 'connection|disk|cpu|memory' | head -20
```

The first number counts the metrics. The second command shows what some of them mean.

> For a real monitoring system, don't use a secret key: it can read all your data. Create an access token that has only **Logs: Read only** for this project, and use the [Management API endpoint](https://supabase.com/docs/guides/observability/metrics) instead. Collect once a minute.

The Metrics API is in beta, so names can change. Test your alerts after changes.

## Step 5: Decide what deserves an alert

| Signal | Why it matters | First question to ask |
|---|---|---|
| Database connections near the maximum | New clients get errors | Who holds them? See [Watch the connection limits](watch-connection-limits.md). |
| Disk almost full | The database may stop accepting writes | Which table grew? Is WAL being kept? |
| CPU high for a long time | Everything gets slower | Which query is at the top of `outliers`? |
| Share of 5xx answers in the API | Users see failures | What does the Postgres log say at that time? |
| Replication lag, if you use replicas | Reads return old data | Is the replica too small, or a query too long? |

The dashboard has charts under **Observability**, which are enough for a test project. For production, connect Grafana or your existing monitoring system, so that alerts reach the person on call.

Clean up:

```bash
rm metrics.txt
```

## What you learned

- The gateway log shows the request. The Postgres log shows the reason.
- Logs disappear after 1 to 28 days, depending on the plan.
- Metrics come in the Prometheus format. Read them with a limited token, not a secret key.

## Exercise

Send a request to `/rest/v1/does_not_exist`. Which code do you get, and in which log do you find it? Why is it missing from the other one?

## Next steps

- Next tutorial: [Use extensions](use-extensions.md)
- All tutorials for this stage: [Stage 4: Connections and performance](README.md#stage-4-connections-and-performance)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-4-connections-and-performance), stage 4

## Sources

- [Logs](https://supabase.com/docs/guides/observability/logs), [Logs in the CLI](https://supabase.com/docs/guides/observability/cli-logs)
- [Metrics API](https://supabase.com/docs/guides/observability/metrics)
