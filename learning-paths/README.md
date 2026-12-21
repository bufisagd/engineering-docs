# Learning Paths

Learning paths describe a recommended progression toward a capability.

They are guides, not rigid curricula. Mentors should adapt the sequence to the learner's experience and the team's needs.

Each path should state:
- Intended audience
- Prerequisites
- Learning outcomes
- Suggested sequence
- Practice activities
- Evidence of completion
- Next learning steps

## Table of Contents

New to databases? Start with the PostgreSQL DBA path. Its first two stages teach the Linux and SQL basics that most other paths expect.

### PostgreSQL

| Path | About |
|---|---|
| [PostgreSQL DBA](postgresql-dba.md) | From Linux basics to running highly available PostgreSQL 18, in eight stages. |
| [CloudNativePG](cloudnativepg.md) | Run PostgreSQL on Kubernetes. |
| [Neon](neon.md) | Serverless PostgreSQL with branches. |
| [Supabase](supabase.md) | PostgreSQL with a web API, login, and storage. |

### Specializations

These continue where the PostgreSQL DBA path ends. They use PostgreSQL for practice, but most ideas apply to any database.

| Path | Main question | Goes well with |
|---|---|---|
| [Performance](postgresql-performance.md) | Why is it slow? | Data modeling |
| [Data modeling and development](postgresql-data-modeling.md) | Is the design right, and can we change it safely? | Performance |
| [High availability](postgresql-high-availability.md) | Does it survive a failure? | DBRE |
| [Database reliability engineering (DBRE)](postgresql-dbre.md) | Can we run it without manual work? | High availability |
| [Migration and upgrades](postgresql-migration.md) | Can we move it without losing data? | A cloud path |
| [Security and compliance](postgresql-security.md) | Is the data protected, and can we prove it? | DBRE |

Choose one to learn deeply and a second to support it. Each topic has one home, so the paths link to each other instead of repeating the same lesson.

### Domains

These are about a kind of data, not a way of working. Choose one when your team supports that data.

| Path | Data |
|---|---|
| [AI and vector search](postgresql-ai-vector-search.md) | Embeddings for search by meaning, with pgvector. |
| [Analytics](postgresql-analytics.md) | Reports and dashboards over many rows. |
| [Geospatial](postgresql-geospatial.md) | Maps, raster, topology, 3D, and routes, with PostGIS and pgRouting. |
| [Time series](postgresql-time-series.md) | Sensor readings, metrics, and events. |

### Cloud platforms

Each cloud has the same four paths, from a shared foundation to a role, then to a specialization. Start with the foundations of your cloud, then choose the role that matches your work. Each topic has one home, so the later paths link back instead of repeating it.

```mermaid
flowchart LR
    F[Foundations] --> DB[Database engineer]
    F --> DE[Data engineer]
    DE --> DA[Data architect]
    DB -.-> DA
```

| Order | Path | AWS | Google Cloud | Alibaba Cloud |
|---|---|---|---|---|
| 1. Foundation | Accounts, access, networks, monitoring, security, and Terraform. For everyone. | [AWS foundations](aws-foundations.md) | [Google Cloud foundations](gcp-foundations.md) | [Alibaba Cloud foundations](alibaba-cloud-foundations.md) |
| 2. Role | **Database engineer:** run, protect, and migrate managed databases. | [RDS, Aurora, Aurora DSQL](aws-database-engineer.md) | [Cloud SQL, AlloyDB, Spanner](gcp-database-engineer.md) | [ApsaraDB RDS, PolarDB](alibaba-cloud-database-engineer.md) |
| 2. Role | **Data engineer:** build and run pipelines and a warehouse. | [S3, Glue, Redshift](aws-data-engineer.md) | [BigQuery, Dataflow, Dataform](gcp-data-engineer.md) | [MaxCompute, DataWorks, Flink](alibaba-cloud-data-engineer.md) |
| 3. Specialization | **Data architect:** design a data platform for many teams. After the data engineer path. | [AWS data architect](aws-data-architect.md) | [Google Cloud data architect](gcp-data-architect.md) | [Alibaba Cloud data architect](alibaba-cloud-data-architect.md) |

The stages have the same numbers and themes in every cloud, so it's easy to compare clouds or move from one to another.

### Other relational databases

| Path | About |
|---|---|
| [CockroachDB](cockroachdb.md) | Distributed SQL that survives the loss of a server. |
| [Microsoft SQL Server](sql-server.md) | SQL Server 2025, practiced on Linux. |
| [MySQL](mysql.md) | MySQL 9.7, up to automatic failover with InnoDB Cluster. |
| [Oracle Database](oracle-database.md) | Oracle AI Database 26ai, practiced on the Free edition. |

### NoSQL and search

| Path | Stores | About |
|---|---|---|
| [Cassandra](cassandra.md) | Wide rows | Very high write volumes over many equal servers. |
| [CouchDB](couchdb.md) | Documents | Copies that work offline and sync later. |
| [DynamoDB](dynamodb.md) | Keys and documents | Managed by AWS, designed from known queries. |
| [Elasticsearch](elasticsearch.md) | Search documents | Search in text, logs, and metrics. |
| [HBase](hbase.md) | Wide rows | Very large tables on Hadoop. |
| [MongoDB](mongodb.md) | Documents | Data that is read and written as one unit. |
| [Neo4j](neo4j.md) | Graphs | Questions about connections between things. |
| [Redis](redis.md) | Keys in memory | Caches, sessions, counters, and queues. |
