# Explanations

Explanations help readers understand how something works, why it exists, and what trade-offs it introduces.

They are understanding-oriented rather than step-by-step task instructions.

## Include

- Context and motivation
- Core concepts
- Mechanism or flow
- Examples or diagrams
- Trade-offs and limitations
- Common misconceptions
- Links to related tutorials, how-to guides, and references

## Authoring tips

Use plain language first, then introduce precise terminology. Explain the mechanism rather than merely repeating a definition. A useful explanation should help readers reason about situations they have not seen before.

## Table of Contents

| Level | Document | About |
|---|---|---|
| Beginner | [PostgreSQL 18 architecture: an overview](postgresql-18-architecture.md) | A first look at the processes, memory, and files of PostgreSQL 18, and what happens when you read and write data. |
| Intermediate | [Processes and memory in PostgreSQL 18](postgresql-18-processes-and-memory.md) | How PostgreSQL 18 uses processes and memory to serve connections and run queries. |
| Intermediate | [Row versions and vacuum in PostgreSQL 18](postgresql-18-mvcc-and-vacuum.md) | Why PostgreSQL 18 keeps several versions of a row, and how vacuum cleans them up. |
| Intermediate | [The write-ahead log and checkpoints in PostgreSQL 18](postgresql-18-wal-and-checkpoints.md) | How the write-ahead log and checkpoints in PostgreSQL 18 protect data and make replication possible. |
| Advanced | [Storage internals of PostgreSQL 18](postgresql-18-storage-internals.md) | How PostgreSQL 18 lays out tables on disk, and how this affects updates, large values, and transaction ID wraparound. |
| Advanced | [Asynchronous I/O in PostgreSQL 18](postgresql-18-asynchronous-io.md) | What asynchronous I/O in PostgreSQL 18 does, which workloads benefit, and how to choose an I/O method. |
