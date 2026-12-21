---
description: A specialization path for designing PostgreSQL 18 databases, and helping developers to use them well.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, data-modeling]
last_reviewed:
---

# PostgreSQL data modeling and development specialization

This path teaches you to design tables that stay correct and easy to change, and to work closely with developers. A good design prevents problems that no server setting can fix later.

Server tuning and deeper index work belong to the [performance](postgresql-performance.md) path.

## Who this is for

DBAs who review designs and support developers, and developers who want to know databases well.

## Prerequisites

- Stages 2, 3, and 6 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience. Stage 5 helps, but is not required.
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Turn business rules into tables and constraints
- Choose data types and keys for good reasons
- Write transactions that stay correct with many users
- Test database code
- Change a busy table without stopping the application

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-modeling) | Modeling | Intermediate |
| [2](#stage-2-types-and-constraints) | Types and constraints | Intermediate |
| [3](#stage-3-queries-and-transactions) | Queries and transactions | Intermediate |
| [4](#stage-4-database-code-and-tests) | Database code and tests | Intermediate |
| [5](#stage-5-safe-schema-changes) | Safe schema changes | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers.

## Stage 1: Modeling

| Topic | What to learn | Resource |
|---|---|---|
| Entities and relationships | Draw the model with the people who know the business | [dbdiagram.io](https://dbdiagram.io/) |
| Normal forms | Store each fact once, and know when to break this rule | [Normalization basics](https://learn.microsoft.com/en-us/previous-versions/troubleshoot/microsoft-365/microsoft-365-apps/access/database-normalization-description) |
| Keys | Natural keys, identity columns, or UUIDs | [Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html), [Identity columns](https://www.postgresql.org/docs/18/ddl-identity-columns.html) |
| Common mistakes | Types and habits to avoid | [Don't do this](https://wiki.postgresql.org/wiki/Don%27t_Do_This) |

**Practice:** interview a colleague about a process they know, and model it. Show them the diagram, and correct it together.

**You are done when** the model answers ten questions that your colleague asks, and stores no fact twice without a reason.

## Stage 2: Types and constraints

Let the database refuse wrong data. Applications change, and several may use the same tables.

| Topic | What to learn | Resource |
|---|---|---|
| Data types | Text, numbers, time zones, ranges | [Data types](https://www.postgresql.org/docs/18/datatype.html), [Range types](https://www.postgresql.org/docs/18/rangetypes.html) |
| JSON | Good for data that varies. Use columns for everything you search or join. | [JSON types](https://www.postgresql.org/docs/18/datatype-json.html) |
| Constraints | Check, unique, foreign key, and exclusion | [Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html) |
| Generated columns | Values that the database calculates | [Generated columns](https://www.postgresql.org/docs/18/ddl-generated-columns.html) |

**Practice:** build a room booking database that cannot accept two bookings for the same room and time. Use only constraints, without application code.

**You are done when** two sessions that book at the same moment cannot both succeed.

## Stage 3: Queries and transactions

| Topic | What to learn | Resource |
|---|---|---|
| SQL | Window functions, common table expressions, `MERGE` | [Window functions](https://www.postgresql.org/docs/18/tutorial-window.html), [WITH queries](https://www.postgresql.org/docs/18/queries-with.html), [MERGE](https://www.postgresql.org/docs/18/sql-merge.html) |
| Isolation | What can go wrong at each level | [Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html) |
| Locks | `SELECT FOR UPDATE`, `SKIP LOCKED`, and deadlocks | [Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html) |
| Application habits | Short transactions, and no loops with one query per row | [Use The Index, Luke](https://use-the-index-luke.com/) |

**Practice:** write a job queue that ten workers use at the same time. Then write a money transfer that fails under load, and correct it.

**You are done when** no job runs twice, and the total amount of money never changes.

## Stage 4: Database code and tests

| Topic | What to learn | Resource |
|---|---|---|
| Functions | SQL and PL/pgSQL, and when to keep logic in the application | [SQL functions](https://www.postgresql.org/docs/18/xfunc-sql.html), [PL/pgSQL](https://www.postgresql.org/docs/18/plpgsql.html) |
| Triggers | Useful for auditing, confusing for hidden business rules | [Triggers](https://www.postgresql.org/docs/18/triggers.html) |
| Tests | Test constraints, functions, and permissions | [pgTAP](https://pgtap.org/) |

**Practice:** write tests for your booking database and for one function. Include wrong data that must be refused.

**You are done when** the tests run with one command, and fail when you remove a constraint.

## Stage 5: Safe schema changes

A change that takes a second on a test table can block a production table for an hour.

| Topic | What to learn | Resource |
|---|---|---|
| Locks | Which lock each `ALTER TABLE` needs, and why `lock_timeout` matters | [ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html), [Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html) |
| Without blocking | `CREATE INDEX CONCURRENTLY`, and `NOT VALID` followed by `VALIDATE` | [CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html), [ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html) |
| Several steps | Add the new form, move the data, then remove the old form | [Parallel change](https://martinfowler.com/bliki/ParallelChange.html) |
| Tools | Keep changes in Git, and check them automatically | [Sqitch](https://sqitch.org/), [Flyway](https://documentation.red-gate.com/flyway), [Squawk](https://squawkhq.com/docs/) |

**Practice:** on a table with ten million rows under load, rename a column, add a required column, and add a foreign key. The application must keep working.

**You are done when** no query waited longer than one second, and each step can be reversed.

## Final project

Build a small production-like system, and present it to the team:

- A model of a real process, agreed with its users
- Constraints and tests for every important rule
- All changes in Git, applied by a tool
- A one-page checklist for reviewing schema changes, tried on two real pull requests

Your mentor then asks for a new requirement that changes the model, while the application is running. Plan the change, carry it out without stopping the application, and write down what you learned.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a model agreed with a colleague
- [ ] Stage 2: a double booking refused
- [ ] Stage 3: a queue, and a correct transfer
- [ ] Stage 4: tests that run with one command
- [ ] Stage 5: three changes without blocking
- [ ] Final project: presented, and the new requirement delivered

## Next steps

- Combine with [performance](postgresql-performance.md), because design and speed depend on each other
- Compare other ways to model data: [MongoDB](mongodb.md), [Neo4j](neo4j.md), or [DynamoDB](dynamodb.md)
