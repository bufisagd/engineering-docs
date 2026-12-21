---
description: Install PostgreSQL 18 on a RHEL server, open it to one application network, and verify the result.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, rhel, installation, configuration]
last_reviewed:
---

# Install PostgreSQL on RHEL

> **Not approved.** Do not use this procedure on a production server until it has been tested on RHEL, reviewed, and approved. The steps follow the PostgreSQL 18 documentation and the PGDG package scripts, but have not been run on RHEL.

## Purpose and scope

Use this procedure to set up a new, standalone PostgreSQL 18 server.

**Not covered:** backups, monitoring, TLS, replication, upgrades, and data directories outside the default location. Set up backups before you store any data that matters.

New to PostgreSQL? Do the [setup tutorial](../../knowledge/tutorials/postgresql/stage-1/setup-on-rhel.md) on a practice machine first.

## Status, owner, and environment

| Item | Value |
|---|---|
| Approval | Not approved. Approver and date: to be filled in |
| Owner | See the top of this page |
| Operating system | RHEL, Rocky Linux, or AlmaLinux 8, 9, or 10 on `x86_64` |
| Packages | PostgreSQL 18 from the PGDG repository |

## Prerequisites and permissions

- An approved change request, if your environment needs one
- `sudo` rights on the server
- Access to `https://download.postgresql.org`, directly or through a proxy
- Enough disk space for the expected data in `/var/lib/pgsql`

Agree on these values before you start. The examples use the values on the right.

| Value | Example |
|---|---|
| `SERVER_IP`: the server's address | `192.0.2.10` |
| `APP_NETWORK`: where clients connect from | `192.0.2.0/24` |
| Database name | `app_db` |
| Role that owns the database | `app_owner` |
| Locale. It is hard to change later. | `C.UTF-8` |

## Impact and risk

| Action | Impact |
|---|---|
| Installing on a **new** server | None for other systems |
| Installing on a server that **already runs PostgreSQL** | Can conflict with it. Step 1 checks this. **Stop** if you find an existing installation. |
| Opening the firewall | The database becomes reachable from the network you enter. Never use `0.0.0.0/0`. |

## Steps

### 1. Check the server

```bash
cat /etc/redhat-release
uname -m
rpm -qa 'postgresql*'
sudo ss -ltnp 'sport = :5432'
sudo ls -A /var/lib/pgsql
df -h /var/lib
```

**Expected:** a supported release and `x86_64`. No PostgreSQL packages, nothing listening on port 5432, and enough free space. `ls` reports that the directory does not exist.

**Stop and ask** if you find PostgreSQL packages, a listener, or files in `/var/lib/pgsql`.

### 2. Add the PGDG repository

```bash
RHEL_MAJOR=$(rpm -E %rhel)
sudo dnf install "https://download.postgresql.org/pub/repos/yum/reporpms/EL-${RHEL_MAJOR}-x86_64/pgdg-redhat-repo-latest.noarch.rpm"
```

On RHEL 8 and 9 only, turn off the built-in PostgreSQL module:

```bash
sudo dnf -qy module disable postgresql
```

**Expected:** `dnf repolist` lists `pgdg18`.

### 3. Install the packages

```bash
sudo dnf install postgresql18-server postgresql18-contrib
/usr/pgsql-18/bin/postgres --version
```

Check the package list before you confirm. All PostgreSQL packages should come from a `pgdg` repository.

**Expected:** `postgres (PostgreSQL) 18.x`. Write down the exact version.

### 4. Initialize the cluster

```bash
sudo PGSETUP_INITDB_OPTIONS="--encoding=UTF8 --locale=C.UTF-8" \
  /usr/pgsql-18/bin/postgresql-18-setup initdb
```

**Expected:** `Initializing database ... OK`.

If `OK` is missing, the step failed, even if you see no error. Read the log with `sudo cat /var/lib/pgsql/18/initdb.log`.

### 5. Start the service

```bash
sudo systemctl enable --now postgresql-18
systemctl is-active postgresql-18
systemctl is-enabled postgresql-18
```

**Expected:** `active` and `enabled`. If not, see [PostgreSQL service does not start](../troubleshooting/postgresql-service-does-not-start.md).

### 6. Create the role and the database

Open `psql` as the administrator:

```bash
sudo -iu postgres psql
```

```sql
CREATE ROLE app_owner LOGIN;
\password app_owner
CREATE DATABASE app_db OWNER app_owner;
REVOKE CONNECT ON DATABASE app_db FROM PUBLIC;
\q
```

**Expected:** `CREATE ROLE`, `CREATE DATABASE`, and `REVOKE`. Store the password in the team's password manager, never in this repository or in a ticket.

`REVOKE` stops other roles from connecting to this database. The owner keeps access.

### 7. Allow the application network

Let PostgreSQL listen on the server's address:

```bash
sudo -iu postgres psql -c "ALTER SYSTEM SET listen_addresses = 'localhost, 192.0.2.10'"
```

Back up `pg_hba.conf`, then add one rule for the new role and database:

```bash
sudo cp -p /var/lib/pgsql/18/data/pg_hba.conf /var/lib/pgsql/18/data/pg_hba.conf.orig
echo 'host    app_db    app_owner    192.0.2.0/24    scram-sha-256' \
  | sudo tee -a /var/lib/pgsql/18/data/pg_hba.conf
```

Check the rules **before** the restart, because an invalid rule prevents the server from starting:

```bash
sudo -iu postgres psql -c "SELECT line_number, error FROM pg_hba_file_rules WHERE error IS NOT NULL"
```

**Expected:** `(0 rows)`. Then restart, which `listen_addresses` requires:

```bash
sudo systemctl restart postgresql-18
sudo ss -ltnp 'sport = :5432'
```

**Expected:** PostgreSQL listens on `127.0.0.1:5432` and `192.0.2.10:5432`, and not on `0.0.0.0:5432`.

> This rule also accepts unencrypted connections. If the network is not trusted, set up [TLS](https://www.postgresql.org/docs/18/ssl-tcp.html) first and use `hostssl` instead of `host`.

### 8. Open the firewall

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.0.2.0/24" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-rich-rules
```

**Expected:** `success` twice, then your rule.

## Validation

On the server:

```bash
sudo -iu postgres psql -c "SHOW server_version" -c "SHOW data_checksums" -c "SHOW server_encoding" -c "\l app_db"
```

From a machine in the application network that has `psql`:

```bash
psql -h 192.0.2.10 -U app_owner -d app_db -c "SELECT current_user, inet_server_addr()"
```

- [ ] The version is the one from step 3
- [ ] `data_checksums` is `on` and the encoding is `UTF8`
- [ ] The database belongs to `app_owner`
- [ ] The remote connection works and asks for a password
- [ ] The same connection from *outside* the application network fails
- [ ] After a planned reboot, the service is `active`

If a connection fails, see [PostgreSQL connection fails](../troubleshooting/postgresql-connection-fails.md).

**Record in the change request:** server name, exact PostgreSQL version, locale, allowed network, and who validated it.

## Rollback or recovery

| Failed at | What to do |
|---|---|
| Steps 2–3 | `sudo dnf remove 'postgresql18*' pgdg-redhat-repo` |
| Step 4 | Read the log, fix the cause, move the incomplete directory aside as shown below, and repeat the step |
| Step 7 | Restore the rules, undo the setting, and restart (see below) |
| Step 8 | Run the same command with `--remove-rich-rule` instead of `--add-rich-rule`, then `sudo firewall-cmd --reload` |

Undo step 7:

```bash
sudo cp -p /var/lib/pgsql/18/data/pg_hba.conf.orig /var/lib/pgsql/18/data/pg_hba.conf
sudo -iu postgres psql -c "ALTER SYSTEM RESET listen_addresses"
sudo systemctl restart postgresql-18
```

If the server is down, `ALTER SYSTEM` does not work. Instead, remove the `listen_addresses` line from `/var/lib/pgsql/18/data/postgresql.auto.conf`, then restart.

Remove the cluster, but keep its files:

> **Warning:** this takes the database offline. Do it only on the server you just installed, and only if nobody uses it yet.

```bash
sudo systemctl disable --now postgresql-18
sudo mv /var/lib/pgsql/18/data "/var/lib/pgsql/18/data.old-$(date +%Y%m%d%H%M)"
```

Delete the old directory later, after someone else has confirmed that it contains no needed data.

## Escalation and references

Stop and contact the DBA on call if step 1 finds an existing installation, or if a step still fails after one attempt to fix it. Include the step, the full error message, and the output of `sudo journalctl -u postgresql-18 -n 50`.

- [PostgreSQL downloads for the Red Hat family](https://www.postgresql.org/download/linux/redhat/)
- [PostgreSQL 18: initdb](https://www.postgresql.org/docs/18/app-initdb.html)
- [PostgreSQL 18: pg_hba.conf](https://www.postgresql.org/docs/18/auth-pg-hba-conf.html)
- Next: [Size memory and connections](../../knowledge/how-to/postgresql/size-memory-and-connections.md)
