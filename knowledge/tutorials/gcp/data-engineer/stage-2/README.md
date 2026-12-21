# Google Cloud for data engineers, stage 2: BigQuery as the warehouse

These tutorials teach the topics of [stage 2 of the Google Cloud for data engineers learning path](../../../../../learning-paths/gcp-data-engineer.md#stage-2-bigquery-as-the-warehouse), one topic at a time. Do them in order: each one uses what the one before it created.

The tutorials use `bigquery-public-data.thelook_ecommerce`, a public dataset of a made-up online clothing shop with orders, order items, users, and products. It is stored in the `US` multi-region, so the datasets in this stage are in `US` too: BigQuery can't join tables in different locations.

## Before you start

- The [stage 1 tutorials](../stage-1/README.md), or equal experience with BigQuery and `bq`
- Good SQL, including joins and `GROUP BY`

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create datasets](create-datasets.md) | Architecture, Datasets | 30 min | Create datasets with locations, expiration, and access, and copy the shop data |
| 2 | [Estimate query cost](estimate-query-cost.md) | Pricing, Query cost | 25 min | Estimate bytes with a dry run, cap a query's cost, and compare pricing models |
| 3 | [Partition a table](partition-a-table.md) | Partitioning | 30 min | Build a sales fact table partitioned by date, and measure the bytes it saves |
| 4 | [Cluster a table](cluster-a-table.md) | Clustering | 25 min | Cluster the fact table by customer, and measure again |
| 5 | [Use nested and repeated fields](use-nested-and-repeated-fields.md) | Nested data | 30 min | Store order items inside orders, and query them with `UNNEST` |
| 6 | [Create a materialized view](create-a-materialized-view.md) | Precomputed results | 25 min | Precompute daily revenue, and see BigQuery use it automatically |
| 7 | [Find expensive queries](find-expensive-queries.md) | Query cost | 25 min | Rank queries and users by bytes and slot time from the jobs history |

## When you finish

- Keep the `shop` dataset. Stage 5 transforms it with Dataform.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
