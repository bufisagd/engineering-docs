---
description: See the files, row versions, vacuum, and processes of a running PostgreSQL 18 server for yourself.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, rhel, architecture, vacuum]
last_reviewed:
---

# Explore a running PostgreSQL server

In this tutorial you use small experiments to see how PostgreSQL works inside: where a table is stored, what an update really does, how vacuum helps, and which processes are running.

> **Status: draft.** The SQL was tested on version 16. The full sequence has not yet been run on PostgreSQL 18 or RHEL. Use a disposable machine, not a production server.

Allow about 20 minutes.

## Prerequisites

- The server and the `shop` database from [Set up PostgreSQL on RHEL](../stage-1/setup-on-rhel.md)
- Basic SQL: `SELECT` and `UPDATE`

## Step 1: Find your table on disk

Connect to the database:

```bash
psql -h localhost -U shop_user -d shop
```

Ask where the table is stored and how big it is:

```sql
SELECT pg_relation_filepath('orders'),
       pg_size_pretty(pg_relation_size('orders')) AS table_size;
```

Example output (your numbers will differ):

```text
 pg_relation_filepath | table_size
----------------------+------------
 base/16389/16391     | 6672 kB
```

A table is an ordinary file inside the data directory.

## Step 2: Watch an update create a new row version

`ctid` is a row version's physical position (page, slot). `xmin` is the transaction that created it.

```sql
SELECT ctid, xmin, amount FROM orders WHERE order_id = 1;
UPDATE orders SET amount = amount + 1 WHERE order_id = 1;
SELECT ctid, xmin, amount FROM orders WHERE order_id = 1;
```

Example output of the two `SELECT`s:

```text
 ctid  | xmin | amount
-------+------+--------
 (0,1) |  732 |   1.99

   ctid   | xmin | amount
----------+------+--------
 (833,41) |  733 |   2.99
```

The row moved. PostgreSQL did not overwrite it. It wrote a new version and left the old one behind, to be cleaned up later by a process called *vacuum*.

## Step 3: Watch the table grow, and then stop growing

Update every row, then check the size:

```sql
UPDATE orders SET amount = amount + 1;
SELECT pg_size_pretty(pg_relation_size('orders')) AS table_size;
```

The table is now about twice as big, although it has the same number of rows. Every row has a new version, and the old ones still take up space.

Now clean up with vacuum, update everything again, and compare:

```sql
VACUUM orders;
UPDATE orders SET amount = amount + 1;
SELECT pg_size_pretty(pg_relation_size('orders')) AS table_size;
```

This time the size stays about the same. Vacuum did not shrink the file, but it made the old space reusable, and the second update used it.

## Step 4: List the server processes

Leave `psql` with `\q`, then run:

```bash
ps -u postgres -o pid,args
```

Among the lines you should find:

```text
/usr/pgsql-18/bin/postgres -D /var/lib/pgsql/18/data/
postgres: logger
postgres: io worker 0
postgres: io worker 1
postgres: io worker 2
postgres: checkpointer
postgres: background writer
postgres: walwriter
postgres: autovacuum launcher
postgres: logical replication launcher
```

PostgreSQL is a team of cooperating processes. The `io worker` processes are new in version 18.

## Step 5: Change a setting

Configuration changes take effect in one of two ways: a reload or a restart. Try one that needs only a reload, which logs any statement slower than 500 ms:

```bash
sudo -u postgres psql -c "ALTER SYSTEM SET log_min_duration_statement = '500ms'"
sudo -u postgres psql -c "SELECT pg_reload_conf()"
sudo -u postgres psql -c "SHOW log_min_duration_statement"
```

The last command should print `500ms`. Now trigger it, and look at the log:

```bash
sudo -u postgres psql -c "SELECT pg_sleep(1)"
sudo sh -c 'tail -n 5 /var/lib/pgsql/18/data/log/*.log'
```

You should see a line containing `duration:` and `SELECT pg_sleep(1)`.

Undo the change when you are done:

```bash
sudo -u postgres psql -c "ALTER SYSTEM RESET log_min_duration_statement"
sudo -u postgres psql -c "SELECT pg_reload_conf()"
```

## Check your work

You can now answer these questions:

- [ ] Which file holds the `orders` table?
- [ ] Why did the `ctid` change after an update?
- [ ] Why did the table stop growing after `VACUUM`?
- [ ] Which process serves your own `psql` session? (Hint: `SELECT pg_backend_pid();`)

## Exercise

Open two `psql` sessions. In the first, run `BEGIN;` and update one row, but do not commit. In the second, read that row, then try to update it. What happens in each case? Type `ROLLBACK;` in the first session and watch the second.

## Next steps

- Understand steps 2 and 3: [Row versions and vacuum](../../../explanations/postgresql/mvcc-and-vacuum.md)
- Understand step 4: [Processes and memory](../../../explanations/postgresql/processes-and-memory.md)
- Solve the situation from the exercise: [Resolve blocking sessions](../../../how-to/postgresql/resolve-blocking-sessions.md)
- All tutorials for this stage: [Stage 3: How PostgreSQL works](README.md)
- Learning path: [PostgreSQL DBA](../../../../learning-paths/postgresql-dba.md#stage-3-how-postgresql-works), stage 3

## Sources

- [System columns](https://www.postgresql.org/docs/18/ddl-system-columns.html)
- [Routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
