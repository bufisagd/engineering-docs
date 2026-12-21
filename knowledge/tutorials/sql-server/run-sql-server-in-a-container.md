---
description: Run SQL Server 2025 Developer edition in a container, and prove that the data survives when the container is replaced.
owner: Claude
status: draft
level: beginner
topics: [sql-server, installation]
last_reviewed:
---

# Run SQL Server in a container

SQL Server runs on Linux as well as on Windows. A container is the fastest way to get one for practice. In this tutorial you start SQL Server 2025, check it, and learn where its data is kept.

> **Status: draft.** Written in December 2026 from the SQL Server 2025 documentation. **Not yet run on a server:** the outputs show what to expect, and yours may look a little different.

## What you will have at the end

- A running SQL Server 2025, Developer edition
- A Docker volume with its data, separate from the container

Allow about 30 minutes.

## Prerequisites

- Stages 1 and 2 of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md), or equal experience
- [Docker](https://docs.docker.com/engine/install/), set up so that you can use it without `sudo`
- A computer with an x86-64 processor and at least 4 GB of memory. SQL Server itself needs 2 GB.
- `openssl`, to make a password

No cost. The Developer editions are free for development and testing, but **not for production**.

## Step 1: Save a password

SQL Server creates an administrator login named `sa`. Its password needs at least eight characters, and three of these four: upper case, lower case, digits, and symbols. If it is too weak, the container stops.

Create a file that only you can read, outside any Git repository:

```bash
( umask 077; echo "MSSQL_SA_PASSWORD=Aa1$(openssl rand -hex 12)" > ~/.mssql-learn.env )
cat ~/.mssql-learn.env
```

## Step 2: Start the container

`ACCEPT_EULA=Y` means that you accept Microsoft's license terms. Read them first: the [Docker quickstart](https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker) links to them.

```bash
docker run -d --name sql1 --hostname sql1 \
  -p 127.0.0.1:1433:1433 \
  -e ACCEPT_EULA=Y \
  -e MSSQL_MEMORY_LIMIT_MB=2048 \
  --env-file ~/.mssql-learn.env \
  -v sql1-data:/var/opt/mssql \
  mcr.microsoft.com/mssql/server:2025-latest
```

| Part | Meaning |
|---|---|
| `--hostname sql1` | The name that SQL Server gives itself |
| `-p 127.0.0.1:1433:1433` | SQL Server listens on port 1433. Only your own computer can reach it. |
| `MSSQL_MEMORY_LIMIT_MB` | Without a limit, SQL Server may use 80% of the computer's memory |
| `-v sql1-data:/var/opt/mssql` | Keeps databases, logs, and settings in a Docker volume |

## Step 3: Check that it is ready

"Container is up" doesn't mean "SQL Server is ready". Look for the message in its log:

```bash
docker ps --filter name=sql1
docker logs sql1 2>&1 | grep "ready for client connections"
```

```text
... SQL Server is now ready for client connections. This is an informational message; no user action is required.
```

No line yet? Wait a few seconds and try again. If `docker ps` shows nothing, the container stopped. Find the reason with `docker logs sql1`: a weak password is the most common one.

## Step 4: Ask for its version

The image contains the command-line tool `sqlcmd`:

```bash
docker exec -it sql1 /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C
```

Enter the password from step 1. `-C` trusts the server's certificate. The next tutorial explains it.

At the `1>` prompt, type this. `GO` runs what you typed before it:

```sql
SELECT @@VERSION;
SELECT SERVERPROPERTY('Edition') AS edition, @@SERVERNAME AS server;
GO
```

You see SQL Server 2025, a Developer edition, and the name `sql1`. Make a small database to test with, then leave:

```sql
CREATE DATABASE KeepMe;
GO
QUIT
```

## Step 5: Replace the container, and keep the data

Delete the container:

```bash
docker rm -f sql1
```

Run the same `docker run` command from step 2 again, and wait for the ready message. Then check:

```bash
docker exec -it sql1 /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C \
  -Q "SELECT name FROM sys.databases"
```

`KeepMe` is still in the list, because it was in the volume. This is also how you install an update later: replace the container with a newer image, and keep the volume.

Remember one trap: the `sa` password is stored **in the volume** too. A different `MSSQL_SA_PASSWORD` for the second container has no effect.

Remove the test database:

```bash
docker exec -it sql1 /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C \
  -Q "DROP DATABASE KeepMe"
```

## Stop, start, or remove

```bash
docker stop sql1
docker start sql1
```

Keep the container, because the next tutorials use it. If you ever want to start again from nothing, these commands delete the container **and all its data**:

```bash
docker rm -f sql1
docker volume rm sql1-data
```

## Without a container

On RHEL, you install the `mssql-server` package and run `mssql-conf setup`. Follow the [RHEL quickstart](https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-red-hat). The later tutorials work there too, without `docker exec -it sql1`.

## What you learned

- SQL Server listens on port 1433, and its first administrator is `sa`.
- The files are in `/var/opt/mssql`. With a volume, they outlive the container.
- Check the log for "ready for client connections", not only the state of the container.

## Exercise

Start a second container named `sql-weak`, without `-p` and `-v`, and with the password `abc`. Find the message in its log that explains why it stopped, then remove it with `docker rm sql-weak`.

## Next steps

- Next tutorial: [Connect with sqlcmd](connect-with-sqlcmd.md)
- All tutorials for this stage: [Stage 1: First steps](README.md#stage-1-first-steps)
- Learning path: [Microsoft SQL Server](../../../learning-paths/sql-server.md#stage-1-first-steps), stage 1

## Sources

- [Run SQL Server Linux containers with Docker](https://learn.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker)
- [Configure containers](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-docker-container-configure), including volumes
- [Environment variables](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-configure-environment-variables)
- [Editions of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025)
