# PostgreSQL explanations

Explanations of how PostgreSQL works, grouped by the stages of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md). A document that is useful in several stages is listed in the first one that needs it.

## Stage 1: Linux and installation

| Level | Document | About |
|---|---|---|
| Beginner | [How Linux runs PostgreSQL](how-linux-runs-postgresql.md) | How PostgreSQL 18 uses Linux users, files, permissions, services, and logs, and why this matters to a DBA. |

## Stage 2: PostgreSQL basics

| Level | Document | About |
|---|---|---|
| Beginner | [PostgreSQL architecture: an overview](architecture.md) | A first look at the processes, memory, and files of PostgreSQL 18, and what happens when you read and write data. |
| Beginner | [Database objects in PostgreSQL](database-objects.md) | How databases, schemas, tables, constraints, indexes, views, and sequences in PostgreSQL 18 fit together. |
| Beginner | [How PostgreSQL evaluates a query](how-a-query-is-evaluated.md) | In which order PostgreSQL 18 evaluates the parts of a query, and how NULL and joins change the result. |
| Beginner | [Roles and access in PostgreSQL](roles-and-access.md) | How PostgreSQL 18 decides who may connect and what they may do: pg_hba.conf, roles, privileges, and ownership. |
| Beginner | [Logical backups in PostgreSQL](logical-backups.md) | What a logical backup with pg_dump in PostgreSQL 18 contains, what it leaves out, and when you need another kind of backup. |

## Stage 3: How PostgreSQL works

| Level | Document | About |
|---|---|---|
| Intermediate | [Transactions and isolation in PostgreSQL](transactions-and-isolation.md) | What ACID means in PostgreSQL 18, and how isolation levels decide what concurrent transactions see of each other. |
| Intermediate | [Row versions and vacuum in PostgreSQL](mvcc-and-vacuum.md) | Why PostgreSQL 18 keeps several versions of a row, and how vacuum cleans them up. |
| Intermediate | [Locks in PostgreSQL](locks.md) | Why sessions wait for each other in PostgreSQL 18: row locks, table locks, the lock queue, and deadlocks. |
| Intermediate | [Processes and memory in PostgreSQL](processes-and-memory.md) | How PostgreSQL 18 uses processes and memory to serve connections and run queries. |
| Intermediate | [The write-ahead log and checkpoints in PostgreSQL](wal-and-checkpoints.md) | How the write-ahead log and checkpoints in PostgreSQL 18 protect data and make replication possible. |

## Stage 4: Security

| Level | Document | About |
|---|---|---|
| Intermediate | [How a PostgreSQL server is protected](security-layers.md) | Which layers protect a PostgreSQL 18 server, which threat each one stops, and what encryption does and does not do. |

## Stage 5: Performance and troubleshooting

| Level | Document | About |
|---|---|---|
| Advanced | [Storage internals of PostgreSQL](storage-internals.md) | How PostgreSQL 18 lays out tables on disk, and how this affects updates, large values, and transaction ID wraparound. |
| Advanced | [Asynchronous I/O in PostgreSQL](asynchronous-io.md) | What asynchronous I/O in PostgreSQL 18 does, which workloads benefit, and how to choose an I/O method. |
