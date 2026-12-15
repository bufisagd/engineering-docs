---
description: Build an asynchronous streaming replication standby for PostgreSQL 18 on RHEL, and promote it.
owner: Claude
status: draft
level: advanced
topics: [postgresql, rhel, replication]
last_reviewed:
---

# Set up a streaming replication standby in PostgreSQL

**Use case:** you need a second server that can take over if the primary fails, or that can serve read-only queries.

**Outcome:** a standby that continuously replays changes from the primary and accepts read-only connections.

> **Status: draft.** Written for PostgreSQL 18 on RHEL. The replication steps were tested on version 16 with two local clusters on Ubuntu. The RHEL, network, and firewall steps have not been run. Validate on test servers before production use.

## Scope and assumptions

This guide sets up **asynchronous** replication: if the primary is lost, the most recent transactions may be lost too. It does not cover automatic failover, which needs an extra tool such as Patroni.

| Placeholder | Meaning | Example |
|---|---|---|
| `PRIMARY_IP` | Address of the primary | `192.0.2.10` |
| `STANDBY_IP` | Address of the standby | `192.0.2.11` |
| `standby1` | Name of the replication slot | |

## Prerequisites

- Two RHEL servers with the same CPU architecture and the same PostgreSQL major version
- A running primary (see the [setup tutorial](../tutorials/postgresql-18-setup-on-rhel.md))
- `postgresql18-server` and `postgresql18-contrib` installed on the standby, with **no** cluster initialized
- At least as much disk space on the standby as on the primary
- Approval to restart the primary, if step 1 requires it

## On the primary

### 1. Listen on the network

```sql
SHOW listen_addresses;
SHOW wal_level;
```

`wal_level` must be `replica` (the default) or `logical`. If `listen_addresses` is `localhost`, change it:

```sql
ALTER SYSTEM SET listen_addresses = 'localhost, 192.0.2.10';
```

> **Warning:** this needs a restart, which disconnects all sessions.

```bash
sudo systemctl restart postgresql-18
```

### 2. Create a replication role

```sql
CREATE ROLE replicator WITH REPLICATION LOGIN;
\password replicator
```

### 3. Allow the standby to connect

Add this line to `/var/lib/pgsql/18/data/pg_hba.conf`:

```text
host    replication    replicator    192.0.2.11/32    scram-sha-256
```

The word `replication` is a keyword here, not a database name. Then reload, and check the file for errors:

```sql
SELECT pg_reload_conf();
SELECT line_number, error FROM pg_hba_file_rules WHERE error IS NOT NULL;
```

The second query should return no rows. This setup does not force encryption. If the network is not trusted, configure TLS and use `hostssl` instead of `host`.

### 4. Open the firewall for the standby

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.0.2.11/32" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --reload
```

## On the standby

### 5. Store the password

Open a shell as `postgres`:

```bash
sudo -iu postgres
```

Create `~/.pgpass` with an editor, so that the password does not enter your shell history. It needs one line:

```text
192.0.2.10:5432:replication:replicator:YOUR_PASSWORD
```

```bash
chmod 600 ~/.pgpass
```

PostgreSQL ignores this file if other users can read it.

### 6. Check that the data directory is empty

```bash
ls -A /var/lib/pgsql/18/data
```

This should print nothing. If it lists files, **stop** and find out what they are. Do not delete them until you are sure that you are on the standby and that nobody needs the data.

### 7. Copy the primary

```bash
/usr/pgsql-18/bin/pg_basebackup \
  -h 192.0.2.10 -U replicator \
  -D /var/lib/pgsql/18/data \
  -X stream -C -S standby1 -R -P
```

| Option | Purpose |
|---|---|
| `-X stream` | Includes the WAL generated during the copy |
| `-C -S standby1` | Creates a replication slot, so that the primary keeps the WAL the standby needs |
| `-R` | Creates `standby.signal` and saves the connection settings |
| `-P` | Shows progress |

If the command fails after creating the slot, a second attempt reports that the slot already exists. Run it again without `-C`.

Then leave the `postgres` shell:

```bash
exit
```

### 8. Start the standby

```bash
sudo systemctl enable --now postgresql-18
```

## 9. Validate

**On the primary:**

```sql
SELECT application_name, client_addr, state, sync_state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS behind
FROM pg_stat_replication;
```

Expect one row with `state = streaming`, `sync_state = async`, and a small `behind` value.

**On the standby:**

```sql
SELECT pg_is_in_recovery();
```

This should return `t`.

**End to end:** create a table on the primary and read it on the standby:

```sql
-- primary
CREATE TABLE replication_check AS SELECT now() AS created;
-- standby, a moment later
TABLE replication_check;
-- primary: clean up
DROP TABLE replication_check;
```

A write on the standby should fail with `cannot execute ... in a read-only transaction`.

## Risks and recovery notes

- **A stopped standby can fill the primary's disk.** Its slot retains WAL without limit by default. Monitor it and set a limit: see [Tune WAL size and retention](postgresql-tune-wal-size.md#2-limit-what-slots-can-retain).
- **To remove a standby permanently,** stop it, then run `SELECT pg_drop_replication_slot('standby1');` on the primary.
- **A standby does not replace backups.** It also replays mistakes.
- **Raise `max_connections` and similar limits on the standby first,** then on the primary. The standby needs values at least as high.

### Promote the standby

> **Warning:** make sure that the old primary is stopped and cannot restart. If both accept writes, their data diverges and cannot be merged automatically.

On the standby:

```sql
SELECT pg_promote();
SELECT pg_is_in_recovery();   -- should now return f
```

Then point the applications to the new primary. The old one cannot simply rejoin. Rebuild it as a standby, or use `pg_rewind`.

## Related

- [The write-ahead log and checkpoints](../explanations/postgresql-18-wal-and-checkpoints.md)
- [Replication terms](../references/postgresql-18-operations-reference.md#replication)
- [Official documentation: log-shipping standby servers](https://www.postgresql.org/docs/18/warm-standby.html)
