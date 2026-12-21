---
description: Check every week whether statistics, vacuum, transaction IDs, and indexes on a PostgreSQL 18 server are in good condition.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, vacuum, monitoring]
last_reviewed:
---

# Check routine maintenance

**Use case:** autovacuum does the daily work. You want to notice when it falls behind, before users do.

**Outcome:** five short checks, with a clear next step for each problem. Allow 10 minutes a week.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7. Validate on a test system before production use.

## Scope and prerequisites

- A superuser, or a member of `pg_monitor`
- Checks 1, 2, 4, and 5 look at **one** database. Repeat them in each.

## 1. Are the statistics fresh?

```sql
SELECT relname, n_live_tup, n_mod_since_analyze,
       greatest(last_analyze, last_autoanalyze) AS analyzed
FROM pg_stat_user_tables
WHERE n_mod_since_analyze > 1000 + 0.2 * n_live_tup
ORDER BY n_mod_since_analyze DESC;
```

**Good:** no rows. **Otherwise:** run `ANALYZE <table>;`. It is quick, and blocks nobody.

## 2. Does vacuum keep up?

```sql
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000 + 0.3 * n_live_tup
ORDER BY n_dead_tup DESC;
```

**Good:** no rows, or only tables that are being vacuumed now. **Otherwise:** [Control table bloat](control-table-bloat.md).

## 3. Is there enough distance to wraparound?

PostgreSQL has a limited supply of transaction IDs, and vacuum recycles them. If it can't, the database finally refuses all changes.

```sql
SELECT datname, age(datfrozenxid) AS xid_age,
       round(100.0 * age(datfrozenxid) / 2147483648, 1) AS pct_used
FROM pg_database
ORDER BY xid_age DESC;
```

| `xid_age` | Meaning |
|---|---|
| Below 200 million | Normal |
| 200 to 500 million | Autovacuum should be working on it. Look again tomorrow. |
| Above 500 million, and growing | Something stops vacuum. Look for the cause with step 2 of [Control table bloat](control-table-bloat.md#2-check-what-holds-vacuum-back). |
| Above 1 billion | Urgent. Get help from a senior DBA today. |

The first limit is the default of `autovacuum_freeze_max_age`. Why this happens: [Storage internals](../../explanations/postgresql/storage-internals.md#freezing-and-transaction-id-wraparound) (advanced).

## 4. Are there broken indexes?

```sql
SELECT indexrelid::regclass AS invalid_index, indrelid::regclass AS table_name
FROM pg_index
WHERE NOT indisvalid;
```

**Good:** no rows. An invalid index is the rest of a failed `CREATE INDEX CONCURRENTLY`. It slows down writes, and helps no query. **Otherwise:** make sure that nobody is building it now, then use `DROP INDEX CONCURRENTLY` and create it again.

## 5. Are there indexes that nobody uses?

```sql
SELECT s.relname AS table_name, s.indexrelname AS index_name, s.last_idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes AS s
JOIN pg_index AS i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

Don't drop them right away. A report may need one only at the end of the year, and standbys count separately. Check since when the numbers are collected, then ask the owner:

```sql
SELECT stats_reset FROM pg_stat_database WHERE datname = current_database();
```

## What you don't need to do

- `VACUUM FULL` every night. It locks the tables, and the space is needed again anyway.
- `REINDEX` everything every week. Do it for a measured problem, or after an update whose release notes ask for it.
- Your own `VACUUM` job next to autovacuum. The exception is `VACUUM (ANALYZE)` after a large load.

## Risks and recovery notes

- The checks only read. You can run them at any time.
- Dropping an index that is needed after all makes queries slow until you build it again. Save its definition first: `SELECT pg_get_indexdef('index_name'::regclass);`

## Related

- [Row versions and vacuum](../../explanations/postgresql/mvcc-and-vacuum.md)
- [Maintain tables](../../tutorials/postgresql/maintain-tables.md)
- [Official documentation: routine maintenance](https://www.postgresql.org/docs/18/maintenance.html)
