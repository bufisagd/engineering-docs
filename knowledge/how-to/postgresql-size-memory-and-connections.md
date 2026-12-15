---
description: Choose, apply, and verify memory and connection settings for a dedicated PostgreSQL 18 server.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, configuration, performance]
last_reviewed:
---

# Size memory and connections in PostgreSQL

**Use case:** you are configuring a new server, or an existing one runs out of memory, refuses connections, or writes many temporary files.

**Outcome:** memory and connection settings that fit the machine, with evidence that they work.

> **Status: draft.** Written for PostgreSQL 18. The values are starting points, not final answers. Validate on a test system before production use.

## Scope and prerequisites

- A server dedicated to PostgreSQL, with at least 4 GB of RAM
- Superuser access, and approval to restart the service
- PGDG packages on RHEL (service `postgresql-18`)

The examples assume **32 GB of RAM**.

## 1. Record the current state

```sql
SELECT name, setting, unit, source
FROM pg_settings
WHERE name IN ('shared_buffers', 'effective_cache_size', 'work_mem', 'hash_mem_multiplier',
               'maintenance_work_mem', 'autovacuum_work_mem', 'max_connections');

SELECT state, count(*)
FROM pg_stat_activity
WHERE backend_type = 'client backend'
GROUP BY state;

SELECT datname, temp_files, pg_size_pretty(temp_bytes) AS temp_size, stats_reset
FROM pg_stat_database
WHERE datname IS NOT NULL;
```

Save the output. You need it for comparison, and to undo the change.

## 2. Choose the number of connections

Count the connections that are `active` at peak, not the total. If most are `idle`, you need a connection pooler such as PgBouncer, not a higher `max_connections`.

Keep `max_connections` at the default of 100 unless you have measured a need for more. If clients report `too many clients already`, look for a connection leak or a missing pooler first.

## 3. Choose the memory settings

| Setting | Starting point | With 32 GB |
|---|---|---|
| `shared_buffers` | 25% of RAM | `8GB` |
| `effective_cache_size` | 50–75% of RAM. A hint for the planner that allocates nothing. | `24GB` |
| `maintenance_work_mem` | Up to about 5% of RAM | `1GB` |
| `autovacuum_work_mem` | Lower than the above, as each worker can use this much | `512MB` |
| `work_mem` | See below | `32MB` |

For `work_mem`, divide the memory you can spare by the expected number of simultaneous operations:

```text
RAM left after shared_buffers and an OS reserve:   32 - 8 - 8 = 16 GB
Peak active queries * operations per query:        100 * 4    = 400
work_mem:                                          16 GB / 400 = about 40 MB -> 32 MB
```

Each hash operation may use `work_mem` × `hash_mem_multiplier` (2 by default), and each parallel worker has its own allowance. Choose a lower value if your queries use many hash joins or parallel plans.

## 4. Apply the settings

```sql
ALTER SYSTEM SET shared_buffers       = '8GB';
ALTER SYSTEM SET effective_cache_size = '24GB';
ALTER SYSTEM SET maintenance_work_mem = '1GB';
ALTER SYSTEM SET autovacuum_work_mem  = '512MB';
ALTER SYSTEM SET work_mem             = '32MB';
```

`shared_buffers` needs a restart.

> **Warning:** a restart disconnects all sessions. Use an approved maintenance window.

```bash
sudo systemctl restart postgresql-18
```

If the server does not start, read `sudo journalctl -u postgresql-18` and the server log. To undo a setting while the server is down, remove its line from `/var/lib/pgsql/18/data/postgresql.auto.conf`. This is the one case where editing that file by hand is justified.

## 5. Give heavy jobs more memory separately

Do not raise `work_mem` for everyone because of one report. Set it for a single role:

```sql
ALTER ROLE reporting_user SET work_mem = '256MB';
```

Or for a single transaction:

```sql
BEGIN;
SET LOCAL work_mem = '256MB';
-- run the heavy query here
COMMIT;
```

## 6. Validate

Confirm that the settings are active and nothing awaits a restart:

```sql
SHOW shared_buffers;
SELECT name FROM pg_settings WHERE pending_restart;
```

After a period of normal load, check:

| Check | Good sign | If not |
|---|---|---|
| `temp_files` in `pg_stat_database` | Grows more slowly than before | Find the queries with `log_temp_files`, then use step 5 |
| `free -h` | Plenty of `available` memory, little swap in use | Lower `work_mem` or the number of connections |
| `sudo journalctl -k \| grep -i "out of memory"` | No output | Lower `work_mem` first |

To see whether one query spills to disk, run it with `EXPLAIN ANALYZE` (this executes the query). `Sort Method: external merge  Disk:` means it did not fit in `work_mem`.

## Risks and recovery notes

- A `work_mem` that is too high can exhaust memory, and Linux may then kill a PostgreSQL process. All sessions are disconnected when that happens.
- On a primary with standbys, raise `max_connections` on the standbys first.
- To undo a setting, run `ALTER SYSTEM RESET` with its name. Then reload, or restart for `shared_buffers` and `max_connections`.

## Related

- Next step for large servers: [Enable huge pages](postgresql-enable-huge-pages.md) (advanced)
- [How PostgreSQL uses memory](../explanations/postgresql-processes-and-memory.md)
- [Memory parameters and defaults](../references/postgresql-operations-reference.md#memory-and-connections)
- [Official documentation: resource consumption](https://www.postgresql.org/docs/18/runtime-config-resource.html)
