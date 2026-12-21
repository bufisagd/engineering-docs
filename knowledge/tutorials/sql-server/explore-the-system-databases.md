---
description: Find out what master, model, msdb, and tempdb do in SQL Server 2025 by changing each one and watching the result.
owner: Claude
status: draft
level: beginner
topics: [sql-server, architecture]
last_reviewed:
---

# Explore the system databases

Every SQL Server has four system databases that you can see, and a hidden fifth one. In this tutorial you make each of them show what it does, so that you remember why some need a backup and one never does.

> **Status: draft.** Written in December 2026 from the SQL Server 2025 documentation. **Not yet run on a server:** the outputs show what to expect, and yours may look a little different.

## What you will have at the end

- One experiment for each system database
- A short list of what to back up

Allow about 30 minutes.

## Prerequisites

- [Create a shop database](create-a-shop-database.md), with the database `Shop`

## Step 1: List them

```bash
source ~/.mssql-learn.sh
mssql -W
```

```sql
SELECT database_id, name, recovery_model_desc FROM sys.databases ORDER BY database_id;
GO
```

The first four are always `master`, `tempdb`, `model`, and `msdb`. `Shop` comes after them.

| Database | Job |
|---|---|
| `master` | Everything about the instance: logins, settings, and the list of databases |
| `model` | The template for new databases |
| `msdb` | Jobs, schedules, and the history of backups |
| `tempdb` | Temporary tables and working space |
| `Resource` (hidden) | The read-only code of the system objects |

## Step 2: `master` knows the instance

Logins belong to the whole server, and `master` stores them:

```sql
SELECT name, type_desc, create_date FROM sys.server_principals WHERE type = 'S';
SELECT DB_NAME(database_id) AS db, physical_name FROM sys.master_files ORDER BY database_id;
GO
```

The second query shows the files of every database. Each has at least one data file (`.mdf`) and one log file (`.ldf`).

If `master` is lost, the files of `Shop` still exist, but the instance doesn't know them, and nobody can log in. Never keep your own tables here.

## Step 3: `model` is the template

A new database is a copy of `model`. Add a table to `model`, and watch it appear:

```sql
CREATE TABLE model.dbo.FromModel (Id int);
GO
CREATE DATABASE ModelTest;
GO
SELECT name FROM ModelTest.sys.tables;
GO
```

The new database already has the table `FromModel`. If `CREATE DATABASE` fails because it can't lock `model`, close other sessions that use `model` and try again.

**Clean up now**, or every future database will contain this table:

```sql
DROP DATABASE ModelTest;
DROP TABLE model.dbo.FromModel;
GO
```

DBAs use this on purpose for options, such as the recovery model or the first file size.

## Step 4: `msdb` remembers backups

Make a backup of `Shop`:

```sql
BACKUP DATABASE Shop TO DISK = N'/var/opt/mssql/data/Shop.bak' WITH INIT;
GO
```

`WITH INIT` replaces older backups in this file. Now ask `msdb`:

```sql
SELECT database_name, type, backup_start_date, backup_size
FROM msdb.dbo.backupset
ORDER BY backup_start_date DESC;
GO
```

Your backup is in the list. The type `D` means a full backup. This is a quick way to check any server you take over: a database that isn't in the list has no known backup.

`msdb` also stores the jobs of SQL Server Agent, which you meet in stage 4 of the path.

This backup is on the same disk as the database, so it is good for practice only.

## Step 5: `tempdb` forgets everything

Create two temporary things:

```sql
CREATE TABLE #Mine (Id int);
CREATE TABLE tempdb.dbo.Scratch (Id int);
SELECT create_date AS tempdb_created FROM sys.databases WHERE name = 'tempdb';
GO
```

Write down the date. A name with `#` makes a temporary table that only your session sees, and that disappears when you disconnect. Leave, and restart the server:

```sql
QUIT
```

```bash
docker restart sql1
docker logs --since 1m sql1 2>&1 | grep "ready for client connections"
```

When the message appears, look again:

```bash
mssql -W -Q "SELECT create_date AS tempdb_created FROM sys.databases WHERE name = 'tempdb'"
mssql -W -Q "SELECT OBJECT_ID('tempdb.dbo.Scratch') AS scratch_table"
mssql -W -d Shop -Q "SELECT COUNT(*) AS Orders FROM dbo.Orders"
```

- `tempdb` has a new date: SQL Server makes a new one at every start.
- `scratch_table` is `NULL`: the table is gone.
- `Shop` still has its orders.

The date of `tempdb` is therefore also a quick way to see when SQL Server last started.

All databases share one `tempdb`. A single bad query can fill it and stop the others.

## Step 6: Find the hidden one

`Resource` isn't in `sys.databases`, but it has a version:

```bash
mssql -W -Q "SELECT SERVERPROPERTY('ResourceVersion') AS resource_version"
```

It holds the code of system objects such as `sys.databases`. You never change it: updates of SQL Server replace it.

## What to back up

| Database | Back up? | Why |
|---|---|---|
| `master` | Yes | Logins and settings. Do it after you change them. |
| `msdb` | Yes | Jobs and backup history |
| `model` | Yes, if you changed it | Your template |
| `tempdb` | Not possible | Empty after every start |
| Your own | Yes, always | The data |

## What you learned

- `master` knows the instance, `model` is the template, `msdb` remembers jobs and backups, and `tempdb` starts empty each time.
- Never store your own data in a system database.
- After a disaster, a server needs `master` and `msdb` too, not only your own databases.

## Exercise

Without looking at the table, explain to your mentor what you lose if each of the four databases disappears. Then check in `msdb` which databases on your server have never been backed up. Hint: start with `sys.databases`, and use a `LEFT JOIN`.

## Next steps

- Do the practice task of [stage 1 in the learning path](../../../learning-paths/sql-server.md#stage-1-first-steps)
- Continue with stage 2 of the path. Keep the container and the `Shop` database for it.
- All tutorials for this stage: [Stage 1: First steps](README.md#stage-1-first-steps)
- Learning path: [Microsoft SQL Server](../../../learning-paths/sql-server.md#stage-1-first-steps), stage 1

## Sources

- [System databases](https://learn.microsoft.com/en-us/sql/relational-databases/databases/system-databases)
- [master](https://learn.microsoft.com/en-us/sql/relational-databases/databases/master-database), [model](https://learn.microsoft.com/en-us/sql/relational-databases/databases/model-database), [msdb](https://learn.microsoft.com/en-us/sql/relational-databases/databases/msdb-database), [tempdb](https://learn.microsoft.com/en-us/sql/relational-databases/databases/tempdb-database), [Resource](https://learn.microsoft.com/en-us/sql/relational-databases/databases/resource-database)
- [backupset](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupset-transact-sql)
