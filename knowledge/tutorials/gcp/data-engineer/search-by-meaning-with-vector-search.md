---
description: Create a remote embedding model in BigQuery over gemini-embedding-001, turn product descriptions into embeddings with AI.GENERATE_EMBEDDING, and find products by meaning with VECTOR_SEARCH.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Search by meaning with vector search

A customer searches the shop for "warm jacket for winter hiking". A `LIKE '%winter%'` search misses a "Men's Insulated Parka". **Embeddings** turn text into lists of numbers where similar meanings are close together. BigQuery can create them with a Google model, store them, and search them. In this tutorial you search products by meaning.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A Cloud resource connection, `embed-conn`, and a remote model, `shop.embedding_model`, over `gemini-embedding-001`
- A table, `shop.product_embeddings`, with an embedding for 3,000 products
- Searches by meaning with `VECTOR_SEARCH`, compared with keyword search

Allow about 40 minutes.

## Prerequisites

- `shop.products` from [stage 2](README.md#stage-2-bigquery-as-the-warehouse), in `US`

Cost: the embedding model is billed by Vertex AI for the text you send. 3,000 short product descriptions cost little; check the [Vertex AI pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing) page. Don't embed the whole table while you learn.

## Step 1: Create a connection

BigQuery calls the model through a **connection**, which has its own service account:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable aiplatform.googleapis.com bigqueryconnection.googleapis.com

bq mk --connection --location=US --connection_type=CLOUD_RESOURCE embed-conn

CONN_SA=$(bq show --format=json --connection US.embed-conn | python3 -c \
  'import json,sys; print(json.load(sys.stdin)["cloudResource"]["serviceAccountId"])')
echo $CONN_SA

gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$CONN_SA --role=roles/aiplatform.user
```

The role can take a minute to apply.

## Step 2: Create the remote model

```sql
CREATE OR REPLACE MODEL shop.embedding_model
  REMOTE WITH CONNECTION `US.embed-conn`
  OPTIONS (ENDPOINT = 'gemini-embedding-001');
```

The model is a pointer to the Vertex AI model; nothing is trained. The model and the tables you use with it must be in the same location, here `US`.

## Step 3: Embed the products

Describe each product in one line, and embed it:

```sql
CREATE OR REPLACE TABLE shop.product_embeddings AS
SELECT id, name, category, brand, retail_price, embedding, status
FROM AI.GENERATE_EMBEDDING(
  MODEL shop.embedding_model,
  (
    SELECT id, name, category, brand, retail_price,
           CONCAT(name, '. Category: ', category, '. Brand: ', brand) AS content
    FROM shop.products
    ORDER BY id
    LIMIT 3000
  ),
  STRUCT('RETRIEVAL_DOCUMENT' AS task_type)
);
```

- The input must have a `STRING` column named `content`. The other columns are passed through.
- `RETRIEVAL_DOCUMENT` tells the model these texts will be searched.
- Each `embedding` is an `ARRAY<FLOAT64>` of 3,072 numbers by default.

Check for errors. `status` is empty for rows that worked:

```sql
SELECT COUNT(*) AS rows, COUNTIF(status != '') AS failed,
       ANY_VALUE(ARRAY_LENGTH(embedding)) AS dimensions
FROM shop.product_embeddings;
```

If some rows failed because of quota, rerun the statement for just those IDs.

## Step 4: Search by meaning

```sql
SELECT base.name, base.category, ROUND(distance, 3) AS distance
FROM VECTOR_SEARCH(
  TABLE shop.product_embeddings, 'embedding',
  (
    SELECT embedding
    FROM AI.GENERATE_EMBEDDING(
      MODEL shop.embedding_model,
      (SELECT 'warm jacket for winter hiking' AS content),
      STRUCT('RETRIEVAL_QUERY' AS task_type)
    )
  ),
  top_k => 5,
  distance_type => 'COSINE'
)
ORDER BY distance;
```

- The question is embedded with the same model, with task type `RETRIEVAL_QUERY`. Always use the same model for the question and the documents.
- A smaller cosine distance means a closer meaning.

Compare with a keyword search:

```sql
SELECT name, category FROM shop.product_embeddings
WHERE LOWER(name) LIKE '%winter%' AND LOWER(name) LIKE '%jacket%'
LIMIT 5;
```

The keyword search finds only names with both words. The vector search finds parkas, coats, and fleece that mean the same thing.

## Step 5: Find similar products

Use a product's own embedding as the question, for "customers also viewed":

```sql
SELECT query.name AS product, base.name AS similar, ROUND(distance, 3) AS distance
FROM VECTOR_SEARCH(
  TABLE shop.product_embeddings, 'embedding',
  (SELECT name, embedding FROM shop.product_embeddings WHERE id = (SELECT MIN(id) FROM shop.product_embeddings)),
  top_k => 6,
  distance_type => 'COSINE'
)
WHERE base.name != query.name
ORDER BY distance;
```

## Step 6: Know about vector indexes

Without an index, `VECTOR_SEARCH` compares the question with every row. That is exact, and fine for thousands of rows. For millions, create a **vector index**, which searches faster with approximate results:

```sql
CREATE VECTOR INDEX product_idx
ON shop.product_embeddings(embedding)
OPTIONS (index_type = 'IVF', distance_type = 'COSINE');
```

On a table this small, BigQuery may not build or use the index, and searches every row instead. Check with `SELECT * FROM shop.INFORMATION_SCHEMA.VECTOR_INDEXES`. Drop it when you are done: `DROP VECTOR INDEX product_idx ON shop.product_embeddings;`

## Step 7: Clean up

Keep the embeddings table if you want to try more questions. Otherwise:

```sql
DROP TABLE shop.product_embeddings;
DROP MODEL shop.embedding_model;
```

```bash
bq rm --connection US.embed-conn
```

## What you learned

- Embeddings place texts with similar meanings close together.
- A remote model over `gemini-embedding-001` and `AI.GENERATE_EMBEDDING` create embeddings in SQL.
- `VECTOR_SEARCH` finds the nearest rows; use the same model for questions and documents.
- A vector index speeds up search on large tables, with approximate results.

## Exercise

Add `department` and `retail_price` filters to the search: find the five closest products to "summer dress for a wedding" among women's products under $100. Decide whether to filter before the search, in the base table query, or after it, and compare the results.

## Next steps

- This is the last tutorial in this stage, and the last data engineer tutorial so far. Do the stage's practice task in the [learning path](../../../../learning-paths/gcp-data-engineer.md#stage-7-serving-data-and-machine-learning).
- All tutorials for this stage: [Stage 7: Serving data and machine learning](README.md#stage-7-serving-data-and-machine-learning)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-7-serving-data-and-machine-learning), stage 7

## Sources

- [Introduction to vector search](https://docs.cloud.google.com/bigquery/docs/vector-search-intro)
- [Generate text embeddings by using the AI.GENERATE_EMBEDDING function](https://docs.cloud.google.com/bigquery/docs/generate-text-embedding)
- [The VECTOR_SEARCH function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/search_functions#vector_search)
- [Create a Cloud resource connection](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection)
