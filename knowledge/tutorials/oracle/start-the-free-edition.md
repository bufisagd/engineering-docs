---
description: Start Oracle AI Database 26ai Free in a container, and connect to the container database and a pluggable database.
owner: Claude
status: draft
level: beginner
topics: [oracle, installation]
last_reviewed:
---

# Start the Free edition

Oracle offers a free edition for learning and small applications. In this tutorial you start it in a container and connect with SQL*Plus, Oracle's command-line tool. You also learn the most important question in any Oracle session: which database am I in?

> **Status: draft.** Written in December 2026 from the Oracle AI Database 26ai documentation. **Not yet run on a server:** the outputs show what to expect, and yours may look a little different.

## What you will have at the end

- A running Oracle AI Database 26ai Free
- A connection to the container database, and one to a pluggable database

Allow about 45 minutes.

## Prerequisites

- Stages 1 and 2 of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md), or equal experience
- [Docker](https://docs.docker.com/engine/install/), set up so that you can use it without `sudo`
- A computer with 8 GB of memory, and about 15 GB of free disk space
- `openssl`, to make a password

No cost. The image is covered by the [Oracle Free Use Terms and Conditions](https://www.oracle.com/downloads/licenses/oracle-free-license.html). Read them before you download it.

## Step 1: Save a password

Create a file that only you can read, outside any Git repository:

```bash
( umask 077; echo "ORACLE_PWD=Aa1$(openssl rand -hex 12)" > ~/.oracle-learn.env )
cat ~/.oracle-learn.env
```

The database uses this password for its administrators: `SYS`, `SYSTEM`, and `PDBADMIN`. The random part has only letters and numbers, because characters such as `@` and `/` have a special meaning in Oracle connection text.

## Step 2: Start the container

```bash
docker run -d --name oracle-free \
  -p 127.0.0.1:1521:1521 \
  --env-file ~/.oracle-learn.env \
  -v oracle-data:/opt/oracle/oradata \
  container-registry.oracle.com/database/free:latest
```

| Part | Meaning |
|---|---|
| `-p 127.0.0.1:1521:1521` | Oracle listens on port 1521. Only your own computer can reach it. |
| `--env-file` | Gives the password to the container without showing it in your shell history |
| `-v oracle-data:...` | Keeps the data files in a Docker volume, so they survive if you delete the container |

The download is large, and the first start takes several minutes. Follow the log:

```bash
docker logs -f oracle-free
```

Wait for this message, then press Ctrl+C. The database keeps running.

```text
DATABASE IS READY TO USE!
```

If the container stops instead, read the last lines of the log. Too little memory or disk space is a common cause.

## Step 3: Connect to the container database

```bash
docker exec -it oracle-free sqlplus sys@//localhost:1521/FREE as sysdba
```

Enter the password from step 1. You see no characters while you type.

The connection text has three parts:

| Part | Meaning |
|---|---|
| `sys` | The user. `SYS` owns the database, like `postgres` in PostgreSQL. |
| `//localhost:1521/FREE` | Host, port, and **service name**. The service decides which database you reach. |
| `as sysdba` | Connect with full administrator rights. `SYS` needs this. |

At the `SQL>` prompt, ask where you are:

```sql
show con_name
```

```text
CON_NAME
------------------------------
CDB$ROOT
```

You are in the root of the **container database** (CDB). Only administrators work here.

## Step 4: List the databases inside

```sql
column name format a20
select con_id, name, open_mode from v$pdbs order by con_id;
```

```text
    CON_ID NAME                 OPEN_MODE
---------- -------------------- ----------
         2 PDB$SEED             READ ONLY
         3 FREEPDB1             READ WRITE
```

These are **pluggable databases** (PDBs). `PDB$SEED` is a template for new ones. `FREEPDB1` is for you: application users and tables belong in a PDB, never in the root.

```sql
exit
```

## Step 5: Connect to the pluggable database

Change only the service name:

```bash
docker exec -it oracle-free sqlplus sys@//localhost:1521/FREEPDB1 as sysdba
```

```sql
show con_name
select 'Hello from ' || sys_context('userenv', 'con_name') as message from dual;
exit
```

Both answers name `FREEPDB1`. You used the same server, port, user, and password, but you are in a different database.

## Step 6: Stop and start

```bash
docker stop -t 120 oracle-free
docker start oracle-free
docker logs --tail 5 oracle-free
```

`-t 120` gives the database two minutes to close its files. Without it, Docker stops the container by force after 10 seconds.

Keep the container. The next tutorials use it. If you ever want to start again from nothing, these commands delete the container **and all its data**:

```bash
docker rm -f oracle-free
docker volume rm oracle-data
```

## Without a container

On RHEL or Oracle Linux 8, 9, or 10, you can install the RPM packages from the [Get started page](https://www.oracle.com/database/free/get-started/). Everything after step 2 is the same, but without `docker exec -it oracle-free`.

## What you learned

- One container database (CDB) holds several pluggable databases (PDBs).
- The service name in the connection text decides which one you reach: `FREE` or `FREEPDB1`.
- `show con_name` tells you where you are. Run it before you change anything.

## Exercise

PostgreSQL also has several databases in one server. Compare the two: in PostgreSQL, can a role named `shop` be different in two databases of the same cluster? Read about local users in the [multitenant guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/multi/introduction-to-the-multitenant-architecture.html), and find out how Oracle answers this.

## Next steps

- Next tutorial: [Explore the instance and the database](explore-the-instance-and-database.md)
- All tutorials for this stage: [Stage 1: First steps](README.md#stage-1-first-steps)
- Learning path: [Oracle Database](../../../learning-paths/oracle-database.md#stage-1-first-steps), stage 1

## Sources

- [Oracle AI Database Free: get started](https://www.oracle.com/database/free/get-started/)
- [Oracle container images](https://github.com/oracle/docker-images/blob/main/OracleDatabase/SingleInstance/README.md)
- [Introduction to the multitenant architecture](https://docs.oracle.com/en/database/oracle/oracle-database/26/multi/introduction-to-the-multitenant-architecture.html)
