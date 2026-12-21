# Google Cloud for database engineers, stage 4: Monitoring, performance, and upgrades

These tutorials teach the topics of [stage 4 of the Google Cloud for database engineers learning path](../../../../../learning-paths/gcp-database-engineer.md#stage-4-monitoring-performance-and-upgrades), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 3 tutorials](../stage-3/README.md), with `learn-pg` on `db-custom-1-3840`, and `pgbench` on `pg-client`
- The email notification channel from the foundations tutorial [Create an alert](../../foundations/stage-5/create-an-alert.md)

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Monitor Cloud SQL](monitor-cloud-sql.md) | Metrics | 35 min | Read the key metrics, and add alerts for CPU, disk, and connections |
| 2 | [Find slow queries](find-slow-queries.md) | Slow queries | 40 min | Find the most expensive query with Query insights, fix it, and measure again |
| 3 | [Pool connections](pool-connections.md) | Connections | 35 min | Put PgBouncer in front of the instance, and serve 200 clients with 50 connections |
| 4 | [Right-size an instance](right-size-an-instance.md) | Sizing | 25 min | Read sizing recommendations and metrics, and change the machine type |
| 5 | [Set a maintenance window](set-a-maintenance-window.md) | Maintenance | 20 min | Choose when Google updates the instance, and block busy periods |
| 6 | [Upgrade PostgreSQL](upgrade-postgresql.md) | Major upgrades | 45 min | Precheck and upgrade a PostgreSQL 17 instance to 18, and measure the downtime |

## When you finish

- You have finished the database engineer tutorials. Delete what you no longer need: `learn-pg` (turn off deletion protection first), `pg-client`, and the secrets. Or stop them, to continue with stages 5 to 7 of the path.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
