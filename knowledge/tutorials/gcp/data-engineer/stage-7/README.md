# Google Cloud for data engineers, stage 7: Serving data and machine learning

These tutorials teach the topics of [stage 7 of the Google Cloud for data engineers learning path](../../../../../learning-paths/gcp-data-engineer.md#stage-7-serving-data-and-machine-learning), one topic at a time. Tutorials 1 and 2 build on each other. The others can be done in any order.

## Before you start

- The [stage 5 tutorials](../stage-5/README.md), with `taxi_curated.daily_zone_revenue` in `europe-west1`
- The `shop` dataset from [stage 2](../stage-2/README.md), in `US`
- Your second project, `jdoe-learn-prod-4821`, from the [foundations path](../../foundations/stage-1/README.md)
- The path's stage 6, data governance and security, has no tutorials yet. Where it matters, the tutorials point out how access rules apply.

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Build a Looker Studio dashboard](build-a-looker-studio-dashboard.md) | Dashboards | 40 min | Chart the curated taxi tables, and choose whose access rules the dashboard uses |
| 2 | [Speed up dashboards with BI Engine](speed-up-dashboards-with-bi-engine.md) | Fast dashboards | 25 min | Reserve memory for the dashboard's tables and see queries served from it |
| 3 | [Share a dataset with BigQuery sharing](share-a-dataset-with-bigquery-sharing.md) | Sharing data | 35 min | Publish a curated dataset and query it from another project without a copy |
| 4 | [Serve results to an application](serve-results-to-an-application.md) | Serving applications | 45 min | Export a summary to Bigtable and read one row in milliseconds |
| 5 | [Train a model with BigQuery ML](train-a-model-with-bigquery-ml.md) | Machine learning in SQL | 45 min | Predict which customers will order again, and judge the model |
| 6 | [Search by meaning with vector search](search-by-meaning-with-vector-search.md) | Vector search | 40 min | Turn product names into embeddings and find similar products |

Tutorials 2 and 4 use paid capacity that bills by the hour. Each one tells you how to remove it at the end.

## When you finish

- Check that you removed the BI Engine reservation, the BigQuery reservation, and the Bigtable instance.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
