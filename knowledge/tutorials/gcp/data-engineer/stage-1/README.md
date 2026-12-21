# Google Cloud for data engineers, stage 1: Storage and the data lake

These tutorials teach the topics of [stage 1 of the Google Cloud for data engineers learning path](../../../../../learning-paths/gcp-data-engineer.md#stage-1-storage-and-the-data-lake), one topic at a time. Do them in order: each one uses what the one before it created.

The tutorials use the public **New York City taxi trip** data, published as monthly Parquet files by the NYC Taxi and Limousine Commission.

## Before you start

- The [Google Cloud foundations tutorials](../../README.md#foundations), or equal experience. You need the dev project and `gcloud`; the `bq` tool comes with it.
- Python 3, for one tutorial. Cloud Shell has it.
- About 2 GB of free disk space for the downloaded and converted files

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Organize a data lake bucket](organize-a-data-lake-bucket.md) | Buckets for data, Lake layers | 30 min | Create raw, clean, and curated buckets, upload taxi data, and add lifecycle rules |
| 2 | [Convert CSV to Parquet](convert-csv-to-parquet.md) | File formats | 30 min | Convert a CSV file to Parquet with DuckDB, and compare size and speed |
| 3 | [Query files with external tables](query-files-with-external-tables.md) | External data, File formats | 30 min | Query CSV and Parquet files from BigQuery, and compare the bytes scanned |
| 4 | [Create a BigLake table](create-a-biglake-table.md) | External data | 30 min | Query files through a connection, so users need no bucket access |
| 5 | [Create an Iceberg table](create-an-iceberg-table.md) | Open table formats | 30 min | Write an Apache Iceberg table to the curated bucket from BigQuery |

## When you finish

- Keep the buckets, the `lake` dataset, and the connection `lake-conn`. Stages 2 and 3 use them.
- Delete the local files you downloaded, if you need the disk space.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
