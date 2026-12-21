# Microsoft SQL Server tutorials

These tutorials teach the beginner stage of the [Microsoft SQL Server learning path](../../../learning-paths/sql-server.md), one topic at a time.

Stages 2 to 5 have no tutorials yet. Learn them through the resources and practice tasks in the path.

## Conventions

- Tutorials build on each other. Do them in order.
- When you finish a stage, do its practice task in the learning path, and show the result to your mentor.
- They use SQL Server 2025 Developer edition, in a Linux container on your own computer, with invented data only.
- The `sa` password is in `~/.mssql-learn.env`, outside Git. Never commit a password.
- Commands are written for a Linux or macOS shell, and Docker without `sudo`.
- Every tutorial is a draft until someone has run it end to end. Its first lines say what was checked.

## Stage 1: First steps

Level: beginner.

**Before you start:**

- Stages 1 and 2 of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md), or equal experience with Linux and SQL
- Docker, on a computer with at least 4 GB of memory

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Run SQL Server in a container](run-sql-server-in-a-container.md) | Installation | 30 min | Start SQL Server, and replace the container without losing data |
| 2 | [Connect with sqlcmd](connect-with-sqlcmd.md) | Tools | 25 min | Run queries by hand, as single commands, and from files |
| 3 | [Create a shop database](create-a-shop-database.md) | T-SQL | 45 min | Build a small database, and meet the surprises for PostgreSQL users |
| 4 | [Explore the system databases](explore-the-system-databases.md) | System databases | 30 min | Make `master`, `model`, `msdb`, and `tempdb` show what they do |

**When you finish:**

- Do the stage's practice task in the learning path, and tell your mentor what each system database does.
- Keep the container and the `Shop` database for stage 2.
