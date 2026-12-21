---
description: How PostgreSQL 18 uses processes and memory to serve connections and run queries.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, architecture, performance]
last_reviewed:
---

# Processes and memory in PostgreSQL

PostgreSQL gives each connection its own process, and all processes share one area of memory. This explains why connections are expensive, and why a small memory setting can use a lot of RAM.

> **Status: draft.** Based on the official PostgreSQL 18 documentation. Not yet reviewed by a second person.

**Read first:** [PostgreSQL architecture: an overview](architecture.md)

## One backend per connection

The **postmaster** starts first and listens for connections. For each one, it starts a **backend** that serves that client until it disconnects.

Separate processes protect each other: one session can't easily damage another's private memory. But each has a cost, even when idle. Busy systems therefore use a connection pooler, such as PgBouncer, instead of allowing thousands of connections.

If a backend crashes, the postmaster can't be sure that shared memory is intact. It ends all sessions and runs crash recovery. This is why `kill -9` on one backend disconnects everyone.

## Background processes

| Process | Job |
|---|---|
| Checkpointer | Regularly writes all changed pages to the data files |
| Background writer | Writes some changed pages early, to keep clean buffers available |
| WAL writer | Regularly flushes the write-ahead log |
| Autovacuum | Removes old row versions and updates statistics |
| I/O workers | Read pages for other processes (new in 18) |

Others run only when needed, for example for replication, archiving, or parallel queries.

## Shared memory

**Shared buffers** are PostgreSQL's cache of 8 kB pages. Backends read and change pages there. A page that was changed in memory but not yet written to its file is **dirty**.

The operating system caches files too. A page missing from shared buffers may still be in RAM. For this reason, about 25% of RAM is a good starting point for `shared_buffers` on a dedicated server, and more than 40% rarely helps.

## Private memory

Each backend also uses its own memory for sorting and hashing. `work_mem` limits it **per operation**, not per connection.

For example, with `work_mem = 64MB`, one query might use:

| Operation | Limit |
|---|---|
| Sort | 64 MB |
| Sort | 64 MB |
| Hash join (double, because `hash_mem_multiplier` is 2) | 128 MB |
| **Total** | **256 MB** |

Fifty of these at once could use 12.5 GB. An operation that needs more than its limit uses temporary files. That is slower, but safe.

## How a backend runs a query

1. The **parser** checks the syntax and looks up the names.
2. The **rewriter** replaces views with their definitions.
3. The **planner** estimates the cost of different plans and picks the cheapest.
4. The **executor** runs the plan and returns the rows.

The planner relies on statistics about your data. If they are out of date, it can choose a slow plan. This is why `ANALYZE` can fix a slow query that nobody changed.

## Common misunderstandings

- **"More connections mean more throughput."** Beyond what the CPUs and storage can serve, active connections compete with each other.
- **"`work_mem` is a limit per connection."** It applies to each operation, and one query may have several.

## Related

- Apply it: [Size memory and connections](../../how-to/postgresql/size-memory-and-connections.md)
- Look up settings: [Operations reference](../../references/postgresql/operations-reference.md)
- Go deeper: [Asynchronous I/O](asynchronous-io.md)

## Sources

- [How connections are established](https://www.postgresql.org/docs/18/connect-estab.html)
- [Resource consumption](https://www.postgresql.org/docs/18/runtime-config-resource.html)
- [The path of a query](https://www.postgresql.org/docs/18/query-path.html)
