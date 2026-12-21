---
description: Change PostgreSQL 18 settings for a session, a role, and the server, tell a reload from a restart, and repair a broken configuration.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, configuration]
last_reviewed:
---

# Change server settings

In this tutorial you change settings at three levels, find out which ones need a restart, and repair a configuration that you broke yourself.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7 on Ubuntu. The service commands have not yet been run on RHEL. Use a disposable machine, not a production server.

Allow about 35 minutes.

## What you will have at the end

- A sort that no longer uses the disk
- A server that logs slow statements
- A repaired `postgresql.conf`, found with one query

## Prerequisites

- The server and the `shop` database from [stage 1](README.md#stage-1-linux-and-installation)
- Two terminals: one connected as `shop_user`, and one as the administrator:

```bash
psql -h localhost -U shop_user -d shop
sudo -iu postgres psql -d shop
```

## Step 1: Ask a setting about itself

As the administrator:

```sql
SELECT name, setting, unit, context, source
FROM pg_settings
WHERE name IN ('work_mem', 'shared_buffers', 'log_min_duration_statement');
```

`context` tells you what a change needs:

| `context` | You need |
|---|---|
| `user` | Nothing. Anyone can change it for their session. |
| `superuser` | A superuser, for a session, or for all with a reload |
| `sighup` | A reload |
| `postmaster` | A **restart** |

## Step 2: Change it for one session

As `shop_user`:

```sql
EXPLAIN (ANALYZE, COSTS OFF) SELECT * FROM orders ORDER BY amount;
```

Find the line `Sort Method: external merge  Disk: ...`. The sort didn't fit into `work_mem`, so it used the disk. Give this session more:

```sql
SET work_mem = '32MB';
EXPLAIN (ANALYZE, COSTS OFF) SELECT * FROM orders ORDER BY amount;
```

Now it says `quicksort  Memory: ...`. Nobody else is affected, and the change ends with your session.

## Step 3: Change it for one role

As the administrator:

```sql
ALTER ROLE shop_user SET work_mem = '16MB';
```

As `shop_user`, type `SHOW work_mem;`. It is still `32MB`, because this applies only to **new** sessions. Leave with `\q`, connect again, and it shows `16MB`.

## Step 4: Change it for the server, with a reload

As the administrator, log every statement that is slower than 500 ms:

```sql
ALTER SYSTEM SET log_min_duration_statement = '500ms';
SHOW log_min_duration_statement;
```

It still shows `-1`, which means off. `ALTER SYSTEM` only writes to the file `postgresql.auto.conf`. The server reads it when you ask it to:

```sql
SELECT pg_reload_conf();
SHOW log_min_duration_statement;
SELECT pg_sleep(1);
```

Now look for `duration:` in the log:

```bash
sudo sh -c 'tail -n 5 /var/lib/pgsql/18/data/log/*.log'
```

## Step 5: Change it with a restart

```sql
ALTER SYSTEM SET shared_buffers = '256MB';
SELECT pg_reload_conf();
SELECT name, setting, unit, pending_restart FROM pg_settings WHERE name = 'shared_buffers';
```

`pending_restart` is `t`. The new value is waiting, and the old one is still in use. Forgotten changes like this surprise people months later, at the next restart. Restart now:

```bash
sudo systemctl restart postgresql-18
sudo -iu postgres psql -c "SHOW shared_buffers"
```

## Step 6: Break it, and find the mistake

Add a line with a typing error:

```bash
echo "wrok_mem = 8MB" | sudo tee -a /var/lib/pgsql/18/data/postgresql.conf
```

Before you reload or restart, let PostgreSQL check the files:

```bash
sudo -iu postgres psql -c "SELECT sourceline, name, error FROM pg_file_settings WHERE error IS NOT NULL"
```

It shows the line, and `unrecognized configuration parameter`. The running server isn't affected. But it would **not start again** after a restart. So always check before a restart. Remove the line, and run the check again. It must return no rows:

```bash
sudo sed -i '/^wrok_mem/d' /var/lib/pgsql/18/data/postgresql.conf
sudo -iu postgres psql -c "SELECT sourceline, name, error FROM pg_file_settings WHERE error IS NOT NULL"
```

## Step 7: Clean up

```bash
sudo -iu postgres psql -c "ALTER SYSTEM RESET shared_buffers" -c "ALTER SYSTEM RESET log_min_duration_statement" -c "ALTER ROLE shop_user RESET work_mem"
sudo systemctl restart postgresql-18
```

## What you learned

- `context` in `pg_settings` says whether a reload is enough.
- `ALTER SYSTEM` alone changes nothing yet.
- A setting for a session or a role is safer than one for the whole server.
- `pg_file_settings` finds mistakes before a restart does.

## Exercise

Set `work_mem` to different values for the server, the database `shop`, the role `shop_user`, and your session. Which one wins? Predict it with [Where a value comes from](../../references/postgresql/operations-reference.md#where-a-value-comes-from), then test it. Undo everything.

## Next steps

- Next stage: [Stage 4: Security](README.md#stage-4-security)
- Choose good values: [Size memory and connections](../../how-to/postgresql/size-memory-and-connections.md)
- Look up a setting: [Operations reference](../../references/postgresql/operations-reference.md)
- All tutorials for this stage: [Stage 3: How PostgreSQL works](README.md#stage-3-how-postgresql-works)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-3-how-postgresql-works), stage 3

## Sources

- [Setting parameters](https://www.postgresql.org/docs/18/config-setting.html)
- [pg_file_settings](https://www.postgresql.org/docs/18/view-pg-file-settings.html)
