---
description: Use Cloud SQL sizing recommendations and metrics to decide whether an instance is too big or too small, and change its machine type with a short restart.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, performance]
last_reviewed:
---

# Right-size an instance

An instance that is too big wastes money every hour. One that is too small makes everything slow. Cloud SQL watches your instances and **recommends** changes. In this tutorial you read those recommendations, check them against the metrics, and change the machine type.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- The sizing recommendations for your project, read with `gcloud`
- A decision, based on 30 days of metrics or the load tests you ran
- `learn-pg` changed to a different machine type, and the restart timed

Allow about 25 minutes.

## Prerequisites

- [Pool connections](pool-connections.md)

No extra cost. A smaller type costs less.

## Step 1: List the recommendations

Cloud SQL has several recommenders. The sizing ones are:

| Recommender | Suggests |
|---|---|
| `google.cloudsql.instance.OverprovisionedRecommender` | A smaller machine type, based on low CPU and memory use |
| `google.cloudsql.instance.UnderprovisionedRecommender` | A larger one, based on high use |
| `google.cloudsql.instance.IdleRecommender` | Stopping an instance nobody uses |
| `google.cloudsql.instance.OutOfDiskRecommender` | More disk, or auto-increase, before it fills |

```bash
gcloud config configurations activate learn-dev
for r in OverprovisionedRecommender UnderprovisionedRecommender IdleRecommender; do
  echo "== $r"
  gcloud recommender recommendations list \
    --project=$(gcloud config get-value project) \
    --location=europe-west1 \
    --recommender=google.cloudsql.instance.$r \
    --format="table(description,primaryImpact.costProjection.cost.units)"
done
```

Recommenders need days to weeks of history. A new learning instance may show nothing yet; the console shows the same under **SQL > Instances**, in the **Recommendations** column.

## Step 2: Check the metrics yourself

Never resize on a recommendation alone. In **Monitoring > Metrics explorer**, look at the last 30 days for `learn-pg`:

- `cpu/utilization`: the 95th percentile, not the average
- `memory/components` with `component=Usage`: how close it is to the total
- `postgresql/num_backends`

A rule of thumb: if the 95th percentile CPU stays below 30% and memory has room, try a smaller type. If CPU is often above 80%, or the cache keeps shrinking, go bigger, but first check Query insights; a missing index is cheaper than a bigger machine.

## Step 3: Change the machine type

Changing the type restarts the instance. Time it:

```bash
date -u +%T
gcloud sql instances patch learn-pg --tier=db-custom-2-7680
date -u +%T
gcloud sql instances describe learn-pg --format="value(settings.tier)"
```

`db-custom-2-7680` is 2 vCPUs and 7.5 GB of memory. Run the `pgbench` lookup from [Find slow queries](find-slow-queries.md) again and compare.

Then go back, to keep the cost down:

```bash
gcloud sql instances patch learn-pg --tier=db-custom-1-3840
```

Some flags depend on memory. If you set `shared_buffers` or `work_mem` by hand, check them after a resize.

## Step 4: Know the other levers

- **Committed use discounts**: commit to a size for one or three years for a lower price. Right-size first.
- **Storage** can grow but not shrink. Watch `disk/utilization` before turning on auto-increase in production.
- **Enterprise Plus** costs more per vCPU, but its data cache can let a smaller machine do the same work.

## What you learned

- Cloud SQL recommenders suggest smaller, larger, or idle instances.
- Check the 95th percentile of CPU and memory over weeks before resizing.
- A machine type change restarts the instance; plan it like maintenance.

## Exercise

Mark one recommendation as claimed or dismissed with `gcloud recommender recommendations mark-claimed` or `mark-dismissed`, if you have one. Otherwise, write down the metrics you would show your manager to justify moving to a smaller machine type.

## Next steps

- Next tutorial: [Set a maintenance window](set-a-maintenance-window.md)
- All tutorials for this stage: [Stage 4: Monitoring, performance, and upgrades](README.md#stage-4-monitoring-performance-and-upgrades)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-4-monitoring-performance-and-upgrades), stage 4

## Sources

- [Overprovisioned instances recommender](https://docs.cloud.google.com/sql/docs/postgres/recommender-sql-overprovisioned)
- [Underprovisioned instances recommender](https://docs.cloud.google.com/sql/docs/postgres/recommender-underprovisioned)
- [Recommenders](https://docs.cloud.google.com/recommender/docs/recommenders)
- [Edit instances](https://docs.cloud.google.com/sql/docs/postgres/edit-instance)
