---
description: Turn on Query insights for Cloud SQL for PostgreSQL, find the query that causes the most load during a pgbench run, fix it with an index, and measure the improvement.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, performance]
last_reviewed:
---

# Find slow queries

When the database is slow, the first question is: which query? **Query insights** collects query statistics, plans, and wait events, and shows which queries cause the most load. In this tutorial you create a slow query, find it, fix it, and prove it.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Query insights turned on for `learn-pg`
- A slow query found in the insights dashboard, with its plan
- An index that fixes it, and before and after numbers from `pgbench`

Allow about 40 minutes.

## Prerequisites

- [Monitor Cloud SQL](monitor-cloud-sql.md)

Query insights is free on the Enterprise edition, with 7 days of data.

## Step 1: Turn on Query insights

```bash
gcloud config configurations activate learn-dev
gcloud sql instances patch learn-pg \
  --insights-config-query-insights-enabled \
  --insights-config-record-application-tags \
  --insights-config-query-string-length=1024
```

This doesn't restart the instance.

## Step 2: Create a slow query

On `pg-client`, write a custom `pgbench` script that looks up history rows by account, a column with no index:

```bash
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
export PATH=/usr/lib/postgresql/18/bin:$PATH
export PGHOST=127.0.0.1 PGUSER=pg-client@jdoe-learn-dev-4821.iam PGDATABASE=appdb

cat > lookup.sql <<'SQL'
\set aid random(1, 1000000)
SELECT count(*), sum(delta) FROM pgbench_history WHERE aid = :aid;
SQL

# Add rows to pgbench_history first: each pgbench transaction adds one
pgbench -c 4 -T 300 -n

# Measure the lookup
pgbench -c 4 -T 120 -n -f lookup.sql -P 20 | tee before.txt
```

Write down the `tps` (transactions per second) and `latency average` at the end of `before.txt`.

## Step 3: Find it in Query insights

In the console, open **SQL > learn-pg > Query insights**.

1. The **Database load** chart shows the load by query over the last hour.
2. In the **Queries** table, sort by **Times called** or **Avg execution time**. The `pgbench_history WHERE aid = $1` query is at or near the top.
3. Open it. You see its average time, rows scanned against rows returned, and sample **query plans**.

The plan shows a **sequential scan** on `pgbench_history`: every lookup reads the whole table to return a few rows.

You can find the same in SQL, through `pg_stat_statements` from stage 1:

```sql
SELECT calls, round(mean_exec_time::numeric, 2) AS mean_ms, left(query, 80) AS query
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 5;
```

## Step 4: Fix it

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*), sum(delta) FROM bench.pgbench_history WHERE aid = 42;
CREATE INDEX CONCURRENTLY pgbench_history_aid_idx ON bench.pgbench_history (aid);
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*), sum(delta) FROM bench.pgbench_history WHERE aid = 42;
```

The second plan uses an index scan and reads a handful of buffers instead of thousands. `CONCURRENTLY` builds the index without blocking writes, which is what you use in production.

## Step 5: Measure again

```bash
pgbench -c 4 -T 120 -n -f lookup.sql -P 20 | tee after.txt
tail -n 4 before.txt after.txt
```

Compare `tps` and `latency average`. Look at Query insights again after a few minutes: the query's average time and its share of the load have dropped.

## What you learned

- Query insights shows which queries cause the load, with plans and wait events.
- `pg_stat_statements` gives the same numbers in SQL.
- Measure before and after every fix, with the same load.

## Exercise

Tag your queries with an application name: run `pgbench` with `PGAPPNAME=report-job` set, and find the tag in Query insights' **Tags** view. How would tags help in a database used by ten applications?

## Next steps

- Next tutorial: [Pool connections](pool-connections.md)
- All tutorials for this stage: [Stage 4: Monitoring, performance, and upgrades](README.md#stage-4-monitoring-performance-and-upgrades)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-4-monitoring-performance-and-upgrades), stage 4

## Sources

- [Use Query insights to improve query performance](https://docs.cloud.google.com/sql/docs/postgres/using-query-insights)
- [PostgreSQL: pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [PostgreSQL: CREATE INDEX CONCURRENTLY](https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
