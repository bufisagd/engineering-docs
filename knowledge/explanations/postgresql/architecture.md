---
description: A first look at the processes, memory, and files of PostgreSQL 18, and what happens when you read and write data.
owner: Claude
status: draft
level: beginner
topics: [postgresql, architecture]
last_reviewed:
---

# PostgreSQL architecture: an overview

PostgreSQL is a program that stores data and answers questions about it. When it runs, it has three parts:

- **Processes** do the work.
- **Memory** holds the data being used right now.
- **Files** on disk keep the data permanently.

Once you know how these three work together, most of PostgreSQL's behavior makes sense.

> **Status: draft.** Based on the official PostgreSQL 18 documentation. Not yet reviewed by a second person.

## The big picture

```mermaid
flowchart LR
    A[Your application] <--> B[Backend process]
    B <--> C[Shared memory]
    C <--> D[(Data files)]
    B --> E[(Write-ahead log)]
```

Think of a busy office:

| In the office | In PostgreSQL |
|---|---|
| A receptionist who greets each visitor | The **postmaster**, which accepts connections |
| A clerk assigned to that visitor | A **backend**, one process per connection |
| A shared desk with the papers in use | **Shared memory** |
| The filing cabinet | The **data files** |
| A notebook where every change is written first | The **write-ahead log (WAL)** |
| Staff who tidy up and file papers | The **background processes** |

## What happens when you read data

```sql
SELECT amount FROM orders WHERE order_id = 42;
```

1. Your backend works out the best way to find the row.
2. It looks for the data in shared memory.
3. If the data isn't there, it is read from disk into memory.
4. The backend sends you the result.

Memory is much faster than disk, so data that is used often stays in memory.

## What happens when you change data

```sql
UPDATE orders SET amount = 10 WHERE order_id = 42;
```

1. Your backend changes the data **in memory**.
2. It writes a short note about the change to the **log on disk**.
3. It tells you that the change is saved.
4. Later, a background process writes the changed data to the data files.

Why write to the log first? Adding a line to a notebook is quicker than finding and updating the right paper in the cabinet. If the server crashes before step 4, PostgreSQL reads the log and repeats the change. Nothing that was confirmed is lost.

## An update keeps the old version for a while

PostgreSQL doesn't overwrite a row. It adds a new version and keeps the old one. Someone who is still reading the old version isn't disturbed, so **readers and writers don't have to wait for each other**.

Old versions eventually need to be removed. A background process called **autovacuum** does this for you.

## Two words that cause confusion

- A **database cluster** is all the databases stored in one data directory. It is *not* a group of machines.
- A **server** (or instance) is the running program that manages one cluster.

## Remember these three things

1. Each connection is a process, so connections aren't free.
2. A change goes to the log first, and to the data files later.
3. An update creates a new row version, and autovacuum cleans up the old one.

## Related

- Try it: [Set up PostgreSQL on RHEL](../../tutorials/postgresql/setup-on-rhel.md)
- Look up a word: [Essential terms](../../references/postgresql/terms.md)
- Go deeper (intermediate):
  - [Processes and memory](processes-and-memory.md)
  - [Row versions and vacuum](mvcc-and-vacuum.md)
  - [The write-ahead log and checkpoints](wal-and-checkpoints.md)

## Sources

- [PostgreSQL 18: architectural fundamentals](https://www.postgresql.org/docs/18/tutorial-arch.html)
- [PostgreSQL 18: overview of internals](https://www.postgresql.org/docs/18/overview.html)
