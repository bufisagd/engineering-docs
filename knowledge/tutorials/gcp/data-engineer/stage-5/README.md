# Google Cloud for data engineers, stage 5: Transformation and orchestration

These tutorials teach the topics of [stage 5 of the Google Cloud for data engineers learning path](../../../../../learning-paths/gcp-data-engineer.md#stage-5-transformation-and-orchestration), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 3 tutorials](../stage-3/README.md), with `taxi.trips`, `taxi.zones_beam`, and the function `load-trips`
- The `shop` dataset from [stage 2](../stage-2/README.md)
- The path's stage 4, streaming and change data capture, has no tutorials yet. These tutorials use the batch tables from stage 3 instead of a change data capture (CDC) table.

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Transform with SQL in BigQuery](transform-with-sql-in-bigquery.md) | ELT | 30 min | Build cleaned and summary tables from loaded data, inside BigQuery |
| 2 | [Build a Dataform pipeline](build-a-dataform-pipeline.md) | SQL pipelines | 45 min | Turn the SQL into a Dataform repository with dependencies and tests |
| 3 | [Make a Dataform table incremental](make-a-dataform-table-incremental.md) | Incremental tables | 30 min | Process only new months, and check that a second run changes nothing |
| 4 | [Merge changes into a table](merge-changes-into-a-table.md) | Idempotent loads | 25 min | Apply inserts, updates, and deletes with one `MERGE` that is safe to rerun |
| 5 | [Keep history with SCD type 2](keep-history-with-scd-type-2.md) | Slowly changing dimensions | 35 min | Build a customer dimension that keeps every old address |
| 6 | [Schedule queries and workflows](schedule-queries-and-workflows.md) | Simple scheduling | 45 min | Run SQL on a schedule, schedule the Dataform pipeline, and chain steps with Workflows |
| 7 | [Orchestrate with Airflow](orchestrate-with-airflow.md) | Workflows of many steps | 90 min | Run the load and the Dataform pipeline as one Airflow DAG, then delete the environment |

## When you finish

- Delete the Airflow environment if you haven't; it costs money every hour.
- Keep the curated tables. Stage 7 builds dashboards and models on them.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
