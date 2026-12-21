# Oracle Database tutorials

These tutorials teach the beginner stage of the [Oracle Database learning path](../../../learning-paths/oracle-database.md), one topic at a time.

Stages 2 to 5 have no tutorials yet. Learn them through the resources and practice tasks in the path.

## Conventions

- Tutorials build on each other. Do them in order.
- When you finish a stage, do its practice task in the learning path, and show the result to your mentor.
- They use Oracle AI Database 26ai Free, in a container on your own computer, with invented data only.
- The administrator password is in `~/.oracle-learn.env`, outside Git. Never commit a password.
- Commands are written for a Linux or macOS shell, and Docker without `sudo`.
- Every tutorial is a draft until someone has run it end to end. Its first lines say what was checked.

## Stage 1: First steps

Level: beginner.

**Before you start:**

- Stages 1 and 2 of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md), or equal experience with Linux and SQL
- Docker, on a computer with 8 GB of memory and about 15 GB of free disk space

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Start the Free edition](start-the-free-edition.md) | Installation | 45 min | Start Oracle in a container, and connect to the CDB and a PDB |
| 2 | [Explore the instance and the database](explore-the-instance-and-database.md) | Concepts | 30 min | Start the server in three stages, and see an instance without a database |
| 3 | [Learn how Oracle SQL differs](learn-how-oracle-sql-differs.md) | SQL | 45 min | Create a user and two tables, and meet the surprises for PostgreSQL users |
| 4 | [Check which features cost extra](check-which-features-cost-extra.md) | Licensing | 30 min | Use a paid feature without a warning, and learn how to check a server |

**When you finish:**

- Do the stage's practice task in the learning path, and explain to your mentor how a pluggable database differs from the container database.
- Keep the container for stage 2.
