---
description: Choose when Google applies maintenance to a Cloud SQL instance with a maintenance window and release channel, block busy periods with a deny period, and get notified in advance.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, configuration]
last_reviewed:
---

# Set a maintenance window

Google updates Cloud SQL instances several times a year: the operating system, PostgreSQL minor versions, and Cloud SQL itself. On the Enterprise edition, maintenance restarts the instance for a short time. In this tutorial you choose **when** that happens, and block the weeks when it must not.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A maintenance window on Sunday at 03:00 UTC, on the `production` release channel
- A deny period over the year-end holidays
- Email notifications before upcoming maintenance

Allow about 20 minutes.

## Prerequisites

- [Right-size an instance](right-size-an-instance.md)

No cost.

## Step 1: Understand maintenance

| | Enterprise | Enterprise Plus |
|---|---|---|
| Downtime | A short restart, usually under a minute or two | Near zero, usually under a second |
| Counted in the SLA | No | Yes |

Without a window, Cloud SQL picks the time. Applications should reconnect after any restart, as you practiced in [Test a failover](test-a-failover.md).

## Step 2: Look at the current settings

```bash
gcloud config configurations activate learn-dev
gcloud sql instances describe learn-pg \
  --format="yaml(settings.maintenanceWindow,settings.denyMaintenancePeriods,scheduledMaintenance)"
```

`scheduledMaintenance` shows an upcoming event, if one is planned.

## Step 3: Set the window and channel

```bash
gcloud sql instances patch learn-pg \
  --maintenance-window-day=SUN \
  --maintenance-window-hour=3 \
  --maintenance-release-channel=production
```

- The day and hour are in **UTC**. Pick your quietest hour; 03:00 UTC is 04:00 in Brussels in winter.
- The `preview` channel gets updates earlier. Put a test instance on `preview` and production on `production`, so problems show up in test first.

## Step 4: Block a busy period

A **deny period** stops maintenance for up to 90 days, such as during a sales peak or holiday freeze:

```bash
gcloud sql instances patch learn-pg \
  --deny-maintenance-period-start-date=2026-12-20 \
  --deny-maintenance-period-end-date=2027-01-05 \
  --deny-maintenance-period-time=00:00:00
```

Choose dates in the future when you run this. Maintenance that is due during a deny period happens after it.

## Step 5: Get notified

In the console, open **SQL > learn-pg > Overview > Maintenance**, or your user preferences under **Communications**, and turn on notifications for **Cloud SQL maintenance windows**. You get an email at least a week before scheduled maintenance.

When maintenance is scheduled, you can move it with **Reschedule**: apply it now, or delay it to the next window.

## What you learned

- Maintenance restarts an Enterprise instance briefly; choose a window in UTC.
- Use the `preview` channel for test instances and `production` for production.
- Deny periods block maintenance in busy weeks, for up to 90 days.

## Exercise

Look up the self-service maintenance option in the documentation. When would you apply an update yourself before the scheduled date?

## Next steps

- Next tutorial: [Upgrade PostgreSQL](upgrade-postgresql.md)
- All tutorials for this stage: [Stage 4: Monitoring, performance, and upgrades](README.md#stage-4-monitoring-performance-and-upgrades)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-4-monitoring-performance-and-upgrades), stage 4

## Sources

- [About maintenance on Cloud SQL instances](https://docs.cloud.google.com/sql/docs/postgres/maintenance)
- [Find and set maintenance windows](https://docs.cloud.google.com/sql/docs/postgres/set-maintenance-window)
- [Self-service maintenance](https://docs.cloud.google.com/sql/docs/postgres/self-service-maintenance)
