---
description: Build features as of a cutoff date with a table function, train a logistic regression in BigQuery ML that predicts which customers will order again, evaluate and explain it, and score current customers.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Train a model with BigQuery ML

The shop wants to know which customers will order again, to send the others a coupon. **BigQuery ML** trains and runs models with SQL, where the data already is. In this tutorial you build the training data carefully, train a model, judge it, and score customers.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A table function, `shop.customer_features_at`, that computes features as of any date
- A training table with a label: did the customer order in the 90 days after the cutoff?
- A model, `shop.reorder_model`, with its evaluation and the features that matter most
- A table of current customers with their probability of ordering again

Allow about 45 minutes.

## Prerequisites

- The `shop` dataset from [stage 2](README.md#stage-2-bigquery-as-the-warehouse), in `US`

Cost: creating a model is billed by the data it processes, at a higher rate than queries. Check the [BigQuery ML pricing](https://cloud.google.com/bigquery/pricing#bqml). The training table here is a few MiB, so the cost is small.

## Step 1: Frame the question

- **Label**: did the customer place an order in the 90 days **after** a cutoff date?
- **Features**: what we knew about the customer **before** the cutoff.

Features must use only data from before the cutoff. A feature computed with later data, such as the total number of orders ever, leaks the answer into the training data. The model looks excellent in testing and fails in use. This is called **label leakage**.

## Step 2: Write the features once

A **table function** takes the cutoff as a parameter, so training and scoring use exactly the same logic:

```sql
CREATE OR REPLACE TABLE FUNCTION shop.customer_features_at(cutoff TIMESTAMP) AS (
  SELECT
    o.user_id,
    COUNT(*) AS orders_before,
    SUM(o.num_of_item) AS items_before,
    COUNTIF(o.status = 'Returned') AS returns_before,
    TIMESTAMP_DIFF(cutoff, MAX(o.created_at), DAY) AS days_since_last_order,
    TIMESTAMP_DIFF(cutoff, MIN(o.created_at), DAY) AS days_since_first_order,
    ANY_VALUE(u.age) AS age,
    ANY_VALUE(u.gender) AS gender,
    ANY_VALUE(u.country) AS country,
    ANY_VALUE(u.traffic_source) AS traffic_source
  FROM shop.orders AS o
  JOIN shop.users AS u ON u.id = o.user_id
  WHERE o.created_at < cutoff
    AND o.status != 'Cancelled'
  GROUP BY o.user_id
);
```

## Step 3: Build the training table

Pick a cutoff 90 days before the newest order, so the label window ends at the newest data:

```sql
CREATE OR REPLACE TABLE shop.reorder_training AS
WITH b AS (
  SELECT TIMESTAMP_SUB(MAX(created_at), INTERVAL 90 DAY) AS cutoff FROM shop.orders
),
reordered AS (
  SELECT DISTINCT o.user_id
  FROM shop.orders AS o, b
  WHERE o.created_at >= b.cutoff
    AND o.created_at < TIMESTAMP_ADD(b.cutoff, INTERVAL 90 DAY)
    AND o.status != 'Cancelled'
)
SELECT f.*, r.user_id IS NOT NULL AS ordered_again
FROM b, shop.customer_features_at(b.cutoff) AS f
LEFT JOIN reordered AS r ON r.user_id = f.user_id;
```

If BigQuery rejects passing `b.cutoff` to the function, declare it first in a script: `DECLARE cutoff TIMESTAMP DEFAULT (SELECT TIMESTAMP_SUB(MAX(created_at), INTERVAL 90 DAY) FROM shop.orders);`, and use `cutoff` instead.

Check the balance of the label:

```sql
SELECT ordered_again, COUNT(*) AS customers
FROM shop.reorder_training GROUP BY ordered_again;
```

Most customers don't order again. A model that always says "no" would be right most of the time, and useless. Keep that in mind when you read the evaluation.

## Step 4: Train the model

```sql
CREATE OR REPLACE MODEL shop.reorder_model
OPTIONS (
  model_type = 'LOGISTIC_REG',
  input_label_cols = ['ordered_again'],
  auto_class_weights = TRUE,
  data_split_method = 'RANDOM',
  data_split_eval_fraction = 0.2,
  enable_global_explain = TRUE
) AS
SELECT * EXCEPT (user_id)
FROM shop.reorder_training;
```

- `LOGISTIC_REG` predicts a yes or no, with a probability. It trains fast and is easy to explain: a good first model.
- `auto_class_weights` makes the rare "yes" count as much as the common "no".
- The `user_id` is left out: it identifies a customer, it doesn't describe one.
- BigQuery ML handles text columns such as `country` and missing values for you.

Training takes a few minutes. In the console, open the model and look at the **Training** tab.

## Step 5: Evaluate the model

```sql
SELECT * FROM ML.EVALUATE(MODEL shop.reorder_model);
```

| Metric | Question it answers |
|---|---|
| `precision` | Of the customers predicted to order again, how many did? |
| `recall` | Of the customers who ordered again, how many did the model find? |
| `roc_auc` | How well does the model rank customers, from 0.5 (random) to 1 (perfect)? |

See the errors with a confusion matrix:

```sql
SELECT * FROM ML.CONFUSION_MATRIX(MODEL shop.reorder_model);
```

The shop's data is generated, so don't expect a strong model. A `roc_auc` well above 0.5 means the features carry some signal.

## Step 6: See what matters

```sql
SELECT * FROM ML.GLOBAL_EXPLAIN(MODEL shop.reorder_model)
ORDER BY attribution DESC;
```

`days_since_last_order` and `orders_before` usually matter most: recent and frequent customers come back. If a feature looks too important, check it for leakage.

## Step 7: Score current customers

Use the same function, with today's newest order as the cutoff:

```sql
CREATE OR REPLACE TABLE shop.reorder_scores AS
SELECT
  user_id,
  (SELECT p.prob FROM UNNEST(predicted_ordered_again_probs) AS p WHERE p.label) AS p_order_again
FROM ML.PREDICT(
  MODEL shop.reorder_model,
  (SELECT * FROM shop.customer_features_at((SELECT MAX(created_at) FROM shop.orders)))
);

SELECT * FROM shop.reorder_scores ORDER BY p_order_again LIMIT 10;
```

The customers at the top of this list are the least likely to come back: the ones to send a coupon.

## Step 8: Know the access rules

The model is an object in the `shop` dataset. People with read access to the dataset can use it with `ML.PREDICT`, and see its features and weights. Keep models trained on sensitive data in a dataset with the same access rules as that data.

## What you learned

- Build features as of a cutoff and the label from after it, to avoid label leakage.
- A table function keeps training and scoring features identical.
- `CREATE MODEL`, `ML.EVALUATE`, `ML.GLOBAL_EXPLAIN`, and `ML.PREDICT` train, judge, explain, and use a model in SQL.
- Read precision and recall, not only accuracy, when the label is rare.

## Exercise

Train a second model with `model_type = 'BOOSTED_TREE_CLASSIFIER'` on the same table, and compare its `roc_auc` with the logistic regression. Then add a feature for the customer's total spend before the cutoff, from `shop.order_items`, and see whether it helps.

## Next steps

- Next tutorial: [Search by meaning with vector search](search-by-meaning-with-vector-search.md)
- All tutorials for this stage: [Stage 7: Serving data and machine learning](README.md#stage-7-serving-data-and-machine-learning)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-7-serving-data-and-machine-learning), stage 7

## Sources

- [Introduction to BigQuery ML](https://docs.cloud.google.com/bigquery/docs/bqml-introduction)
- [The CREATE MODEL statement for generalized linear models](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-glm)
- [The ML.EVALUATE function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-evaluate)
- [The ML.PREDICT function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict)
- [Table functions](https://docs.cloud.google.com/bigquery/docs/table-functions)
