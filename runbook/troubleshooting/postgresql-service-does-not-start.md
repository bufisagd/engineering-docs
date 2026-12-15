---
description: Find out why the PostgreSQL 18 service on RHEL does not start or keeps restarting, and fix it safely.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, rhel, troubleshooting]
last_reviewed:
---

# PostgreSQL service does not start

> **Status: draft.** Most PostgreSQL error messages were reproduced on version 16. The exceptions are `Permission denied`, `No space left on device`, and the two messages that come from the PGDG package scripts (`missing or empty` and `An old version of the database format was found`). The RHEL commands have not been run.

## Symptom and scope

One or more of these:

- `systemctl start postgresql-18` fails
- `systemctl status postgresql-18` shows `failed` or `activating (auto-restart)`
- The service starts and stops again every few seconds

This guide is for PostgreSQL 18 from PGDG packages on RHEL. If the service is `active` but clients cannot connect, see [PostgreSQL connection fails](postgresql-connection-fails.md).

## Impact and urgency

While the service is down, **nobody can use any database on this server**.

| Situation | Urgency |
|---|---|
| New server without data | Low. Take your time. |
| Production server | High. Tell the DBA on call now, then start the checks. |
| The log contains `PANIC`, `could not read`, or `invalid page` | High. Possible data damage: **stop and escalate.** |

> **Do not** delete `postmaster.pid`, delete anything in `pg_wal`, or run `pg_resetwal`. These are common suggestions online, and they can destroy data.

## Initial checks

All of these are safe, because they only read information.

```bash
systemctl status postgresql-18 --no-pager
sudo journalctl -u postgresql-18 -n 50 --no-pager
sudo sh -c 'tail -n 50 "$(ls -t /var/lib/pgsql/18/data/log/*.log | head -1)"'
```

Look in **both** logs. PostgreSQL writes early errors to the journal, and later ones to its own log file. Find the first `FATAL` line, and read the `LOG` and `HINT` lines around it. They usually name the cause.

If the service is in a restart loop, the same error repeats every few seconds. The message `Start request repeated too quickly` only means that systemd gave up. The real error is further up.

## Interpret the error

| Message | Likely cause | Go to |
|---|---|---|
| `"/var/lib/pgsql/18/data/" is missing or empty` | The cluster was never initialized, or its disk is not mounted | [A](#a-data-directory-missing-or-empty) |
| `configuration file ... contains errors` | A mistake in `postgresql.conf` or `postgresql.auto.conf` | [B](#b-configuration-error) |
| `could not load ... pg_hba.conf` | A mistake in `pg_hba.conf` | [B](#b-configuration-error) |
| `could not bind ... Address already in use` | Another program uses the port | [C](#c-port-or-address-problem) |
| `could not bind ... Cannot assign requested address` | `listen_addresses` contains an address this server does not have | [C](#c-port-or-address-problem) |
| `data directory ... has invalid permissions` | Wrong permissions | [D](#d-permissions-or-selinux) |
| `Permission denied` | Wrong owner, or blocked by SELinux | [D](#d-permissions-or-selinux) |
| `could not map anonymous shared memory` | `shared_buffers` is too large for this server | [E](#e-not-enough-memory) |
| `No space left on device` | The disk is full | [F](#f-disk-full) |
| `lock file "postmaster.pid" already exists` | PostgreSQL may already be running | [G](#g-lock-file-exists) |
| `An old version of the database format was found` or `database files are incompatible with server` | The data belongs to another major version | [Escalate](#when-to-escalate). This needs a planned upgrade. |

## Causes and safe fixes

After each fix, continue with [Validate](#validate).

### A. Data directory missing or empty

Check whether the disk is mounted, and whether the directory contains data:

```bash
findmnt --target /var/lib/pgsql
grep pgsql /etc/fstab
sudo ls -A /var/lib/pgsql/18/data
```

- **A separate disk is expected, but not mounted:** mount it. **Do not** initialize a new cluster. You would get an empty database in place of the real one.
- **This is a new installation:** initialize the cluster with step 4 of [Install PostgreSQL on RHEL](../procedures/postgresql-install-on-rhel.md#4-initialize-the-cluster).
- **There should be data, but it is gone:** stop and escalate.

### B. Configuration error

The log names the file and line. For the configuration files, you can also check without starting the server:

```bash
sudo -iu postgres /usr/pgsql-18/bin/postgres -D /var/lib/pgsql/18/data -C shared_buffers
```

If this prints a value instead of an error, `postgresql.conf` and `postgresql.auto.conf` can be read. It does not check `pg_hba.conf`.

Correct the line with `sudoedit`, or put back the previous version of the file. Only correct what the log mentions.

### C. Port or address problem

```bash
sudo ss -ltnp 'sport = :5432'
ip -brief address
sudo grep -rn listen_addresses /var/lib/pgsql/18/data/postgresql.conf /var/lib/pgsql/18/data/postgresql.auto.conf
```

- **Another PostgreSQL uses the port:** find out which one is meant to run. Do not stop it before you know who uses it.
- **The address is wrong:** correct `listen_addresses`. `postgresql.auto.conf` overrides `postgresql.conf`.

### D. Permissions or SELinux

```bash
sudo ls -ldZ /var/lib/pgsql/18/data
sudo ausearch -m AVC -ts recent
```

The directory should belong to `postgres:postgres` with mode `drwx------`. If it does not:

```bash
sudo chown postgres:postgres /var/lib/pgsql/18/data
sudo chmod 700 /var/lib/pgsql/18/data
```

If `ausearch` shows denials for PostgreSQL, restore the default labels:

```bash
sudo restorecon -Rv /var/lib/pgsql
```

Do not turn off SELinux to work around the problem.

### E. Not enough memory

```bash
free -h
sudo grep -n shared_buffers /var/lib/pgsql/18/data/postgresql.conf /var/lib/pgsql/18/data/postgresql.auto.conf
```

Set `shared_buffers` back to its last working value, or to about 25% of RAM. See [Size memory and connections](../../knowledge/how-to/postgresql-size-memory-and-connections.md).

### F. Disk full

```bash
df -h /var/lib/pgsql
df -i /var/lib/pgsql
sudo du -xh --max-depth=2 /var/lib/pgsql/18 | sort -h | tail
```

Make the disk larger, or move files that do **not** belong to PostgreSQL. Do not delete anything inside the data directory. Once the server runs, find the cause: if `pg_wal` is large, see [Diagnose WAL growth](../../knowledge/how-to/postgresql-diagnose-wal-growth.md).

### G. Lock file exists

```bash
ps -u postgres -o pid,lstart,args
```

- **PostgreSQL runs with this data directory:** it was probably started outside systemd. Find out by whom before you change anything.
- **No PostgreSQL process is running:** escalate. PostgreSQL normally handles an old lock file by itself, so something unusual has happened. Deleting the file while a server still uses the data destroys the database.

## Validate

If systemd gave up after repeated failures, reset its counter first:

```bash
sudo systemctl reset-failed postgresql-18
sudo systemctl start postgresql-18
systemctl is-active postgresql-18
/usr/pgsql-18/bin/pg_isready
sudo -iu postgres psql -c "SELECT now() - pg_postmaster_start_time() AS uptime"
```

**Expected:** `active`, `accepting connections`, and a short uptime. Check again after a minute: the uptime should have increased, which shows that the service is not restarting.

After a crash, startup can take several minutes while PostgreSQL replays its log. Messages such as `redo in progress` mean that it is working. **Let it finish.**

## When to escalate

Stop and contact the DBA on call if:

- The message is not in the table above
- The log contains `PANIC`, `could not read`, or `invalid page`
- Data seems to be missing, or belongs to another version
- One fix did not solve the problem

Include the output of the initial checks, what you changed, and when the service last worked.

## Related

- [Install PostgreSQL on RHEL](../procedures/postgresql-install-on-rhel.md)
- [Official documentation: server start failures](https://www.postgresql.org/docs/18/server-start.html#SERVER-START-FAILURES)
