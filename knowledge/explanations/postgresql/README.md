# PostgreSQL explanations

Explanations of how PostgreSQL works, ordered by level. They support the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md).

| Level | Document | About |
|---|---|---|
| Beginner | [PostgreSQL architecture: an overview](architecture.md) | A first look at the processes, memory, and files of PostgreSQL 18, and what happens when you read and write data. |
| Intermediate | [Processes and memory in PostgreSQL](processes-and-memory.md) | How PostgreSQL 18 uses processes and memory to serve connections and run queries. |
| Intermediate | [Row versions and vacuum in PostgreSQL](mvcc-and-vacuum.md) | Why PostgreSQL 18 keeps several versions of a row, and how vacuum cleans them up. |
| Intermediate | [The write-ahead log and checkpoints in PostgreSQL](wal-and-checkpoints.md) | How the write-ahead log and checkpoints in PostgreSQL 18 protect data and make replication possible. |
| Advanced | [Storage internals of PostgreSQL](storage-internals.md) | How PostgreSQL 18 lays out tables on disk, and how this affects updates, large values, and transaction ID wraparound. |
| Advanced | [Asynchronous I/O in PostgreSQL](asynchronous-io.md) | What asynchronous I/O in PostgreSQL 18 does, which workloads benefit, and how to choose an I/O method. |
