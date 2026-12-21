---
description: How databases, schemas, tables, constraints, indexes, views, and sequences in PostgreSQL 18 fit together.
owner: Claude
status: draft
level: beginner
topics: [postgresql, data-modeling]
last_reviewed:
---

# Database objects in PostgreSQL

Everything you create in PostgreSQL is an **object**: a table, an index, a view, a role. Each kind has a place and a job. Once you know them, you can read an unknown database quickly, and most "doesn't exist" and "can't drop" errors explain themselves.

> **Status: draft.** The behavior was checked on PostgreSQL 18.7. Not yet reviewed by a second person.

## Where objects live

```mermaid
flowchart TD
    C[Cluster: one server] --> R[Roles]
    C --> D1[Database shop]
    C --> D2[Database postgres]
    D1 --> S1[Schema public]
    D1 --> S2[Schema library]
    S2 --> T[Tables, views, sequences, indexes]
```

| Level | Think of it as | Important to know |
|---|---|---|
| Cluster | The building | One server, with several databases |
| Database | An apartment | You are always in exactly one. A query can't reach into another. |
| Schema | A room | One query can use several |
| Table | A cabinet | The full name is `schema.table` |

**Roles belong to the building**, not to an apartment. The same role works in all databases, and a dump of one database doesn't include it.

Should you make a new database or a new schema? If the data is ever used in one query, choose schemas. If the applications have nothing in common, choose databases.

## The search path

If you write `books` instead of `library.books`, PostgreSQL looks through a list of schemas, the **search path**. The normal list is a schema with your own name, and then `public`. It uses the first match.

This explains two puzzles:

- A table exists, but you get `relation "books" does not exist`: its schema isn't in your search path.
- The same query gives different results for two people: they have different search paths, and there are two tables called `books`.

In scripts, write the schema name. It is a few letters more, and never surprising.

## Constraints: rules that can't be forgotten

A **constraint** is a rule that every row must follow.

A primary key promises that you can find every row, and exactly once. A foreign key promises that there is no loan without a book. All kinds are in the [reference](../../references/postgresql/sql-statements.md#create-objects).

Applications check data too, so why do it twice? Because there is never only one application. There are scripts, imports, old versions, and people with `psql`. The database is the only place that sees every change.

One detail surprises many people: a `CHECK` accepts `NULL`, because the answer is "unknown" and not "false". If a value must be there, add `NOT NULL`.

## Indexes: faster reading, slower writing

An **index** is like the index of a book: a sorted list that says where to find something. Without one, PostgreSQL reads the whole table.

An index isn't free. It takes space, and every insert has to update it. So don't create one for each column "to be safe".

- Primary keys and unique constraints **get an index** automatically. They need it to find duplicates.
- Foreign keys **don't**. If you join on the column, or delete rows from the other table, you usually want to add one.

An index changes how fast a query is, never its result.

## Views and sequences

A **view** is a query with a name. It stores no rows, so it always shows current data, and isn't faster than the query itself. Use it to hide a complicated join, or to show only some columns. A **materialized view** does store its rows, and is only as fresh as its last refresh.

A **sequence** hands out numbers for identity columns. It never gives the same number to two sessions, and it never takes one back. If an insert fails or is rolled back, its number is lost. So gaps are normal, and you can't use such numbers to prove that nothing was deleted.

## Objects depend on each other

A view needs its tables, and a foreign key needs the table that it points to. PostgreSQL remembers this and refuses to drop something that others need. `CASCADE` answers "drop those too". On a real system, first run `DROP` without it, and read the list.

You can protect yourself further, because in PostgreSQL most changes to objects can be rolled back: `BEGIN`, `DROP TABLE`, look, `ROLLBACK`. Creating or dropping a whole **database** is an exception.

## Common misunderstandings

- **"Schema means the design of my tables."** People do use the word that way. In PostgreSQL it also has the exact meaning of a named group of objects.
- **"Each customer needs a database."** Hundreds of databases are hard to upgrade, monitor, and back up. Look at schemas, or a column with row level security, first.
- **"Names are case-sensitive."** Without quotes, PostgreSQL turns names into lower case. `"Books"` in quotes is a different table, and you must then always write the quotes. Use lower case names.

## Related

- Try it: [Create database objects](../../tutorials/postgresql/create-database-objects.md)
- Look up the syntax: [SQL statements](../../references/postgresql/sql-statements.md)
- See how tables are stored (advanced): [Storage internals](storage-internals.md)

## Sources

- [Data definition](https://www.postgresql.org/docs/18/ddl.html)
- [Schemas and the search path](https://www.postgresql.org/docs/18/ddl-schemas.html)
- [Dependency tracking](https://www.postgresql.org/docs/18/ddl-depend.html)
