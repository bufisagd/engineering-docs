---
description: See the difference between an Oracle instance and an Oracle database by stopping and starting Oracle AI Database 26ai one stage at a time.
owner: Claude
status: draft
level: beginner
topics: [oracle, architecture]
last_reviewed:
---

# Explore the instance and the database

In Oracle, "instance" and "database" are two different things. The **instance** is memory and processes. The **database** is files on disk. In this tutorial you look at both, then start the server slowly enough to see the instance running without its database.

> **Status: draft.** Written in December 2026 from the Oracle AI Database 26ai documentation. **Not yet run on a server:** the outputs show what to expect, and yours may look a little different.

## What you will have at the end

- A list of the memory, processes, and files of your server
- A server that you stopped, and started again in three stages

Allow about 30 minutes.

## Prerequisites

- [Start the Free edition](start-the-free-edition.md), with the container running

## Step 1: Connect as the administrator

```bash
docker exec -it oracle-free sqlplus / as sysdba
```

The `/` means "no user name and password". Oracle trusts you because you are the `oracle` operating system user inside the container. This works only on the server itself, and it also works when the database is stopped, so you need it for this tutorial.

Make the output easier to read:

```sql
set linesize 150 pagesize 50
column name format a70
column member format a70
```

## Step 2: Look at the instance

```sql
select instance_name, status from v$instance;
```

```text
INSTANCE_NAME    STATUS
---------------- ------------
FREE             OPEN
```

Shared memory is called the **SGA** (system global area):

```sql
select name, round(value / 1024 / 1024) as mb from v$sga;
```

These are some of the background processes:

```sql
select pname from v$process
where pname in ('PMON', 'SMON', 'DBW0', 'LGWR', 'CKPT')
order by pname;
```

| Process | Job | Similar in PostgreSQL |
|---|---|---|
| `DBW0` | Writes changed blocks to the data files | Background writer and checkpointer |
| `LGWR` | Writes the redo log | WAL writer |
| `CKPT` | Records checkpoints | Checkpointer |
| `SMON` | Recovers the instance after a crash | Startup process |
| `PMON` | Watches the other processes, and cleans up after failed sessions | Postmaster |

Names that start with `v$` are views of the running instance. You use them every day as an Oracle DBA.

## Step 3: Look at the database

The database is made of three kinds of files:

```sql
select name from v$controlfile;
select member from v$logfile;
select con_id, name from v$datafile order by con_id;
```

| Files | Contain |
|---|---|
| Control files | The list of all other files, and the state of the database |
| Redo log files | Every change, written before the data files. Similar to WAL in PostgreSQL. |
| Data files | Tables and indexes. Each PDB has its own. |

The column `con_id` shows which container owns a file: `1` is the root, `2` is `PDB$SEED`, and `3` is `FREEPDB1`.

## Step 4: Stop everything

This is safe only because nobody else uses your server:

```sql
shutdown immediate
```

```text
Database closed.
Database dismounted.
ORACLE instance shut down.
```

`immediate` rolls back open transactions and disconnects all sessions. The plain `shutdown` waits until every user leaves, which can take forever.

Read the three lines again. They are the three stages of a start, in the opposite order. Your SQL*Plus session stays open, so continue in it.

## Step 5: Start only the instance

```sql
startup nomount
select status from v$instance;
select name from v$database;
```

The status is `STARTED`, but the last query fails:

```text
ORA-01507: database not mounted
```

Memory and processes exist, but Oracle hasn't opened a single database file. This is an instance without a database.

## Step 6: Mount, then open

**Mount** reads the control file, so Oracle now knows which files belong to the database:

```sql
alter database mount;
select status from v$instance;
select name, open_mode from v$database;
```

The status is `MOUNTED`. The database has a name, but its data files are still closed, so its tables can't be read:

```sql
select count(*) from dba_users;
```

This fails with `ORA-01219`: only the views of the running instance are available. Now **open** the data files:

```sql
alter database open;
select status from v$instance;
select count(*) from dba_users;
```

The status is `OPEN`, and the query works.

| Stage | What Oracle uses | When a DBA stops here |
|---|---|---|
| `NOMOUNT` | The parameter file | To create a database, or to restore a control file |
| `MOUNT` | The control file | To restore data files, or to change to `ARCHIVELOG` mode |
| `OPEN` | Data files and redo logs | Normal work |

Normally you type only `startup`, which does all three.

## Step 7: Check the pluggable database

Opening the CDB doesn't always open every PDB:

```sql
select name, open_mode from v$pdbs;
```

If `FREEPDB1` is `MOUNTED`, open it. If it is already `READ WRITE`, skip this command:

```sql
alter pluggable database freepdb1 open;
```

You can also move between containers without a new connection:

```sql
alter session set container = freepdb1;
show con_name
alter session set container = cdb$root;
exit
```

## What you learned

- The instance is memory and processes. The database is files. One can exist without the other.
- A start has three stages: `NOMOUNT`, `MOUNT`, and `OPEN`.
- After a restart, check that the PDBs are open too. "The database is up" may be true for the CDB while your application's PDB is closed.

## Exercise

A colleague says: "The server is running, I see the Oracle processes, but the application cannot connect." Write the two queries you would run first, and what each possible answer tells you.

## Next steps

- Next tutorial: [Learn how Oracle SQL differs](learn-how-oracle-sql-differs.md)
- All tutorials for this stage: [Stage 1: First steps](README.md#stage-1-first-steps)
- Learning path: [Oracle Database](../../../learning-paths/oracle-database.md#stage-1-first-steps), stage 1

## Sources

- [Introduction to Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/introduction-to-oracle-database.html)
- [Oracle database instance](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/oracle-database-instance.html)
- [V$INSTANCE](https://docs.oracle.com/en/database/oracle/oracle-database/26/refrn/V-INSTANCE.html), [V$PDBS](https://docs.oracle.com/en/database/oracle/oracle-database/26/refrn/V-PDBS.html)
