---
description: Install PostgreSQL 18 on RHEL, create a first database, and load data into it.
owner: Claude
status: draft
level: beginner
topics: [postgresql, rhel, installation]
last_reviewed:
---

# Set up PostgreSQL on RHEL

In this tutorial you install PostgreSQL 18 on a Red Hat Enterprise Linux (RHEL) machine, and create your first database with some data in it.

> **Status: draft.** Commands are based on the official PostgreSQL 18 documentation and the PGDG packages. The full sequence has not yet been run on a RHEL host. Use a disposable machine, not a production server.

## What you will have at the end

- A running PostgreSQL 18 server that starts on boot
- A database called `shop`, owned by its own login role
- A table with 100,000 rows to experiment with

Allow about 20 minutes.

## Prerequisites

- RHEL 8, 9, or 10 (or Rocky Linux / AlmaLinux) on `x86_64`, with no PostgreSQL installed
- A user with `sudo` rights
- Internet access to `download.postgresql.org`
- At least 2 GB of RAM and 5 GB of free disk space

You don't need to know PostgreSQL. You should be comfortable typing commands in a terminal.

Two kinds of prompt appear in this tutorial. Commands in `bash` blocks run in your Linux shell. Commands in `sql` blocks run inside `psql`, the PostgreSQL command-line client.

## Step 1: Check your RHEL version

```bash
cat /etc/redhat-release
uname -m
```

Note the major version (8, 9, or 10). The second command should print `x86_64`.

## Step 2: Add the PostgreSQL repository

RHEL ships its own PostgreSQL packages, but the version depends on your RHEL release. The PostgreSQL Global Development Group (PGDG) publishes a repository with every supported version, so you will use that.

```bash
RHEL_MAJOR=$(rpm -E %rhel)
sudo dnf install -y "https://download.postgresql.org/pub/repos/yum/reporpms/EL-${RHEL_MAJOR}-x86_64/pgdg-redhat-repo-latest.noarch.rpm"
```

`rpm -E %rhel` prints your major version, so the same command works on 8, 9, and 10.

**On RHEL 8 and 9 only**, turn off the built-in PostgreSQL module so that it can't conflict with the PGDG packages:

```bash
sudo dnf -qy module disable postgresql
```

## Step 3: Install the server

```bash
sudo dnf install -y postgresql18-server postgresql18-contrib
```

- `postgresql18-server` is the database server. It also pulls in the client tools, such as `psql`.
- `postgresql18-contrib` adds optional extensions maintained with PostgreSQL.

Check the result:

```bash
/usr/pgsql-18/bin/postgres --version
```

You should see `postgres (PostgreSQL) 18.x`.

## Step 4: Initialize the database cluster

The software is installed, but there is nowhere to store data yet. PostgreSQL calls that storage a **database cluster**: one data directory, managed by one server. (It doesn't mean a group of machines.)

```bash
sudo /usr/pgsql-18/bin/postgresql-18-setup initdb
```

You should see `Initializing database ... OK`. If it fails, read `/var/lib/pgsql/18/initdb.log`.

Look at what was created:

```bash
sudo ls /var/lib/pgsql/18/data
```

Notice three entries: `base` (your data), `pg_wal` (the change log used for crash recovery), and `postgresql.conf` (the main configuration file).

## Step 5: Start the server

```bash
sudo systemctl enable --now postgresql-18
systemctl status postgresql-18 --no-pager
```

`enable` starts the service at every boot, and `--now` also starts it immediately. Look for `Active: active (running)`.

## Step 6: Connect as the administrator

The installation created a Linux user and a database superuser, both called `postgres`. Local connections use **peer** authentication: PostgreSQL asks Linux who you are, and lets you in if the names match. That is why you switch to the Linux user and need no password.

```bash
sudo -iu postgres psql
```

The prompt changes to `postgres=#`. Now ask the server about itself:

```sql
SELECT version();
SHOW data_directory;
SHOW data_checksums;
```

`data_checksums` should be `on`. PostgreSQL 18 enables this by default, so that it can detect pages damaged by faulty storage.

## Step 7: Create a role and a database

Applications should not connect as the superuser. Still in `psql`, create a login role, set its password, and create a database that it owns:

```sql
CREATE ROLE shop_user LOGIN;
\password shop_user
CREATE DATABASE shop OWNER shop_user;
\q
```

`\password` prompts for the password and encrypts it before sending, so it doesn't end up in your command history or the server log.

Now connect as the new role over TCP:

```bash
psql -h localhost -U shop_user -d shop
```

Enter the password. This time PostgreSQL uses password authentication (`scram-sha-256`), because `-h localhost` makes it a network connection rather than a local socket. The prompt becomes `shop=>`. The `>` tells you that you aren't a superuser.

## Step 8: Create a table and load data

```sql
CREATE TABLE orders (
    order_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer   text          NOT NULL,
    amount     numeric(10,2) NOT NULL,
    created_at timestamptz   NOT NULL DEFAULT now()
);

INSERT INTO orders (customer, amount)
SELECT 'customer-' || (g % 100), (g % 500) + 0.99
FROM generate_series(1, 100000) AS g;

SELECT count(*) FROM orders;
```

The count should be `100000`.

## Check your work

You have succeeded if all of these are true:

- [ ] `systemctl is-enabled postgresql-18` prints `enabled`
- [ ] `psql -h localhost -U shop_user -d shop -c "SELECT count(*) FROM orders"` prints `100000`
- [ ] After `sudo reboot`, the previous command still works

## If something goes wrong

| Symptom | Likely cause and fix |
|---|---|
| `Peer authentication failed for user "shop_user"` | You connected through the local socket. Add `-h localhost`. |
| `Connection refused` | The server isn't running. Check `sudo journalctl -u postgresql-18`. |
| `Data directory is not empty!` in Step 4 | The cluster already exists. Continue with Step 5. |
| `password authentication failed` | Reset it: `sudo -iu postgres psql -c "\password shop_user"`. |

For other problems, see [PostgreSQL service does not start](../../../runbook/troubleshooting/postgresql-service-does-not-start.md) and [PostgreSQL connection fails](../../../runbook/troubleshooting/postgresql-connection-fails.md).

## Exercise

Find the five customers who spent the most. Connect as `shop_user` and try:

```sql
SELECT customer, sum(amount) AS total
FROM orders
GROUP BY customer
ORDER BY total DESC
LIMIT 5;
```

Then change the query to show the five who spent the *least*.

## Remove everything (optional)

> **Warning:** this permanently deletes the data directory. Run it only on your practice machine.

```bash
sudo systemctl disable --now postgresql-18
sudo dnf remove -y 'postgresql18*'
sudo rm -rf /var/lib/pgsql/18
```

## Next steps

- Next tutorial: [Create database objects](create-database-objects.md), the first one of stage 2 (keep the `shop` database)
- Understand what you installed: [PostgreSQL architecture: an overview](../../explanations/postgresql/architecture.md)
- Look up a word: [Essential terms](../../references/postgresql/terms.md)
- All tutorials for this stage: [Stage 1: Linux and installation](README.md#stage-1-linux-and-installation)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-1-linux-and-installation), stage 1

## Sources

- [PostgreSQL downloads for the Red Hat family](https://www.postgresql.org/download/linux/redhat/)
- [PostgreSQL 18: initdb](https://www.postgresql.org/docs/18/app-initdb.html)
