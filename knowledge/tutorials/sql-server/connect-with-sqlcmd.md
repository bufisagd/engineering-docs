---
description: Use sqlcmd with SQL Server 2025 to run queries by hand, from the command line, and from a file.
owner: Claude
status: draft
level: beginner
topics: [sql-server]
last_reviewed:
---

# Connect with sqlcmd

`sqlcmd` is for SQL Server what `psql` is for PostgreSQL. In this tutorial you use it in three ways: typing, single commands, and script files. You also make a shortcut, so that you don't type the password each time.

> **Status: draft.** Written in December 2026 from the SQL Server 2025 documentation. **Not yet run on a server:** the outputs show what to expect, and yours may look a little different.

## What you will have at the end

- A shell command `mssql` that connects to your server
- A script file that you can run again, and that reports errors

Allow about 25 minutes.

## Prerequisites

- [Run SQL Server in a container](run-sql-server-in-a-container.md), with the container running

## Step 1: Make a shortcut

`sqlcmd` can read the password from the variable `SQLCMDPASSWORD`. This is safer than `-P`, because other users of a computer can see the arguments of a running command.

```bash
cat > ~/.mssql-learn.sh <<'EOF'
source ~/.mssql-learn.env
mssql() {
  SQLCMDPASSWORD="$MSSQL_SA_PASSWORD" docker exec -it -e SQLCMDPASSWORD sql1 \
    /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C "$@"
}
EOF
source ~/.mssql-learn.sh
```

Run `source ~/.mssql-learn.sh` in every new terminal.

| Option | Meaning |
|---|---|
| `-S localhost` | The server |
| `-U sa` | The login |
| `-C` | Trust the server's certificate without checking it |

`sqlcmd` version 18 always encrypts, and checks the certificate. Your test server made its own certificate, which nobody signed, so the check would fail. `-C` is fine on your own computer. In production, install a real certificate instead.

## Step 2: Type a query

```bash
mssql
```

```sql
SELECT name FROM sys.databases;
```

Nothing happens, and the prompt changes to `2>`. In `psql`, the semicolon sends the query. Here, `GO` on its own line does:

```sql
GO
```

The four databases `master`, `tempdb`, `model`, and `msdb` are always there.

## Step 3: Understand batches

Everything before `GO` is one **batch**, sent to the server together. `GO` isn't SQL. It is an instruction to the tool, so an application must never send it.

Variables live only inside one batch:

```sql
DECLARE @city nvarchar(50) = N'Jakarta';
SELECT @city AS city;
GO
SELECT @city AS city;
GO
```

The first batch works. The second gives an error: you must declare the variable `@city`.

If you make a typing mistake, `RESET` clears the lines you have typed. Leave with `QUIT`:

```sql
QUIT
```

## Step 4: Run one command

`-Q` runs a query and exits. `-d` chooses the database, and `-W` removes the extra spaces:

```bash
mssql -W -Q "SELECT name, create_date FROM sys.databases"
mssql -d msdb -Q "SELECT DB_NAME() AS current_database"
```

The second command returns `msdb`. Without `-d`, a session of `sa` starts in `master`. Many people create tables in `master` by accident for this reason.

## Step 5: Run a file

Put real work in files, so that you can review it and keep it in Git:

```bash
cat > hello.sql <<'EOF'
PRINT 'Running in ' + DB_NAME();
GO
SELECT COUNT(*) AS databases FROM sys.databases;
GO
EOF
docker cp hello.sql sql1:/tmp/hello.sql
mssql -b -i /tmp/hello.sql
echo "Exit code: $?"
```

`docker cp` is needed because `sqlcmd` runs inside the container and can't see your files. The exit code is `0`, which means success.

## Step 6: Stop at the first error

`-b` in step 5 is important. See what happens without it:

```bash
cat > broken.sql <<'EOF'
SELECT * FROM no_such_table;
GO
PRINT 'I still ran';
GO
EOF
docker cp broken.sql sql1:/tmp/broken.sql
mssql -i /tmp/broken.sql;    echo "Exit code: $?"
mssql -b -i /tmp/broken.sql; echo "Exit code: $?"
```

| Run | Prints `I still ran`? | Exit code |
|---|---|---|
| Without `-b` | Yes | `0`, although there was an error |
| With `-b` | No | Not `0` |

Always use `-b` in scripts and scheduled jobs. It is similar to `ON_ERROR_STOP` in `psql`.

Remove the two files:

```bash
rm hello.sql broken.sql
```

## The tool with windows: SSMS

On Windows, most SQL Server DBAs use [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms) (SSMS). To try it, connect to `localhost,1433` with SQL Server authentication, the login `sa`, and "Trust server certificate" selected. Note the comma: SQL Server writes a port after a comma, not a colon. If SQL Server runs on another computer, the `127.0.0.1` in your `docker run` command blocks the connection.

## `psql` and `sqlcmd`

| Task | `psql` | `sqlcmd` |
|---|---|---|
| Send a query | `;` | `GO` |
| List databases | `\l` | `SELECT name FROM sys.databases;` |
| Change database | `\c shop` | `USE Shop;` |
| List tables | `\dt` | `SELECT name FROM sys.tables;` |
| Run a file | `-f file.sql` | `-i file.sql` |
| Stop at an error | `-v ON_ERROR_STOP=1` | `-b` |
| Leave | `\q` | `QUIT` |

## What you learned

- `GO` sends a batch. It belongs to the tool, not to the SQL language.
- `-Q` runs one command, `-i` runs a file, and `-b` makes errors visible to scripts.
- Without `-d` or `USE`, you usually work in `master`.

## Exercise

Write a script with one correct query and one wrong query in the **same** batch, for example a table that doesn't exist. Does the correct query run? Then put `GO` between them, and compare.

## Next steps

- Next tutorial: [Create a shop database](create-a-shop-database.md)
- All tutorials for this stage: [Stage 1: First steps](README.md#stage-1-first-steps)
- Learning path: [Microsoft SQL Server](../../../learning-paths/sql-server.md#stage-1-first-steps), stage 1

## Sources

- [sqlcmd utility](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility)
- [GO and other utility commands](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/sql-server-utilities-statements-go)
- [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms)
