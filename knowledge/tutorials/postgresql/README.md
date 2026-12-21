# PostgreSQL tutorials

These tutorials belong to the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md), and are grouped by its stages. The later stages have no tutorials yet. Learn them through the resources and practice tasks in the path.

## Conventions

- Tutorials build on each other. Do them in order.
- They use PostgreSQL 18 on RHEL or Rocky Linux, on a disposable machine of your own, never a shared or production server.
- Keep the server and the `shop` database until the end of stage 4.
- When you finish a stage, do its practice task in the learning path, and show the result to your mentor.
- Every tutorial is a draft until someone has run it end to end. Its first lines say what was checked.

## Stage 1: Linux and installation

Level: beginner.

**Before you start:**

- A computer that can run a virtual machine
- No knowledge of Linux or PostgreSQL is needed

If you already have a disposable machine with RHEL or Rocky Linux and a user with `sudo` rights, skip the first tutorial.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Install Rocky Linux on a virtual machine](install-rocky-linux.md) | Rocky Linux | 60 min | Create a virtual machine, and log in to it with SSH |
| 2 | [Use basic Linux commands](use-basic-linux-commands.md) | Basic commands | 45 min | Work with files, permissions, packages, services, and logs |
| 3 | [Write your first Bash script](write-your-first-bash-script.md) | Bash scripting | 45 min | Write a disk report, and run it every hour |
| 4 | [Set up PostgreSQL on RHEL](setup-on-rhel.md) | PostgreSQL | 20 min | Install PostgreSQL 18, create a first database, and load data into it |

## Stage 2: PostgreSQL basics

Level: beginner.

**Before you start:**

- The [stage 1 tutorials](#stage-1-linux-and-installation), with the server and the `shop` database
- Read [PostgreSQL architecture: an overview](../../explanations/postgresql/architecture.md). It covers the first topic of this stage, which has no tutorial.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create database objects](create-database-objects.md) | Objects | 40 min | Build a small library database with rules that protect it |
| 2 | [Query data](query-data.md) | Queries | 45 min | Filter, join, group, and change data |
| 3 | [Use functions and operators](use-functions-and-operators.md) | Functions and operators | 40 min | Work with text, numbers, dates, and JSON |
| 4 | [Control access with roles](control-access-with-roles.md) | Roles and access | 35 min | Create a role that can read but not change data |
| 5 | [Back up and restore a database](back-up-and-restore-a-database.md) | Logical backup | 40 min | Dump a database, restore it, and rescue deleted rows |

## Stage 3: How PostgreSQL works

Level: intermediate.

**Before you start:**

- The [stage 2 tutorials](#stage-2-postgresql-basics), with the server and the `shop` database
- Several terminals on the server. Most of these tutorials use two or more at once.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Explore a running PostgreSQL server](explore-running-server.md) | MVCC | 15 min | See the files, row versions, vacuum, and processes of a running server for yourself |
| 2 | [Test transactions and isolation](test-transactions-and-isolation.md) | ACID | 40 min | Break a transfer, compare isolation levels, and crash the server |
| 3 | [Watch locks and deadlocks](watch-locks-and-deadlocks.md) | Locks | 35 min | Cause a blocked update, a lock queue, and a deadlock, and find the cause |
| 4 | [Maintain tables](maintain-tables.md) | Routine maintenance | 35 min | See what `ANALYZE`, `VACUUM`, and `REINDEX` are good for, and what stops them |
| 5 | [Change server settings](change-server-settings.md) | `postgresql.conf` | 35 min | Change settings at three levels, and repair a broken configuration |

## Stage 4: Security

Level: intermediate.

**Before you start:**

- The [stage 3 tutorials](#stage-3-how-postgresql-works), with the server and the `shop` database
- Read [How a PostgreSQL server is protected](../../explanations/postgresql/security-layers.md)

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Encrypt connections with TLS](encrypt-connections-with-tls.md) | TLS (SSL) | 40 min | Create a certificate authority, turn on TLS, and refuse plain connections |
| 2 | [Connect through an SSH tunnel](connect-through-an-ssh-tunnel.md) | Tunneling | 20 min | Reach a database that isn't open to the network |
| 3 | [Encrypt a column](encrypt-a-column.md) | Passwords and encryption | 30 min | Hash passwords, encrypt a column, and find out where the key leaks |

Hardening has no tutorial. Instead, use the guide [Harden a server](../../how-to/postgresql/harden-a-server.md) on your practice server when you finish the others.
