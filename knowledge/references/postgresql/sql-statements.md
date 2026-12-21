---
description: Short syntax of the SQL statements, data types, and constraints that beginners need in PostgreSQL 18.
owner: Claude
status: draft
level: beginner
topics: [postgresql, data-modeling]
last_reviewed:
---

# SQL statements

**Scope:** the most used statements in PostgreSQL 18, in short form. The examples use the `library` schema from [Create database objects](../../tutorials/postgresql/create-database-objects.md). The table in "Create objects" shows a few more options than the one in the tutorial. For every option, follow the links under Sources, or type `\h <statement>` in `psql`.

> **Status: draft.** The examples were tested in December 2026 on PostgreSQL 18.7.

## Data types

| Type | For | Notes |
|---|---|---|
| `bigint` | Whole numbers, keys | Prefer it to `integer` for keys. `integer` ends at 2,147,483,647. |
| `numeric(10,2)` | Money, exact values | 10 digits, 2 of them after the point |
| `double precision` | Measurements | Not exact. Never for money. |
| `text` | Any text | As fast as `varchar(n)` |
| `boolean` | True or false | |
| `date` | A day | |
| `timestamptz` | A moment | Prefer it to `timestamp`, which has no time zone |
| `interval` | A length of time | `interval '14 days'` |
| `uuid` | Unique identifiers | `uuidv7()` creates one in time order |
| `jsonb` | JSON documents | Prefer it to `json` |
| `bytea` | Binary data | |

## Create objects

```sql
CREATE SCHEMA library;

CREATE TABLE library.books (
    book_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    author_id bigint NOT NULL REFERENCES library.authors (author_id),
    title     text NOT NULL,
    isbn      text UNIQUE,
    price     numeric(10,2) CHECK (price >= 0),
    added_on  date DEFAULT current_date
);

CREATE INDEX books_author_id_idx ON library.books (author_id);
CREATE VIEW library.cheap_books AS SELECT title, price FROM library.books WHERE price < 10;
```

| Constraint | Rule |
|---|---|
| `PRIMARY KEY` | Unique and not null. One for each table. Creates an index. |
| `UNIQUE` | No equal values. Several nulls are allowed. Creates an index. |
| `REFERENCES` | The value must exist in the other table. Creates **no** index. |
| `NOT NULL` | A value is required |
| `CHECK (...)` | The condition must not be false. Null passes. |

| After `REFERENCES` | When the parent row is deleted |
|---|---|
| Nothing (`NO ACTION`) | Error |
| `ON DELETE CASCADE` | The child rows are deleted too |
| `ON DELETE SET NULL` | The column becomes null |

## Change objects

| Statement | Effect |
|---|---|
| `ALTER TABLE t ADD COLUMN c text;` | Adds a column. Fast. |
| `ALTER TABLE t DROP COLUMN c;` | Removes the column **and its data** |
| `ALTER TABLE t RENAME COLUMN a TO b;` | Applications that use the old name fail |
| `ALTER TABLE t ALTER COLUMN c TYPE bigint;` | Often rewrites the whole table, and blocks it |
| `ALTER TABLE t ALTER COLUMN c SET NOT NULL;` | Checks all rows, and blocks the table |
| `ALTER TABLE t ADD CONSTRAINT n CHECK (...);` | Checks all rows |
| `CREATE INDEX CONCURRENTLY i ON t (c);` | Creates an index without blocking writes. Not inside a transaction. |
| `DROP TABLE t;` | Fails if others depend on it |
| `DROP TABLE t CASCADE;` | Drops dependent views and foreign keys too |
| `TRUNCATE t;` | Removes all rows at once |

Before you change a busy table, set a limit: `SET lock_timeout = '5s';`.

## Read data

```sql
SELECT a.name, count(*) AS books, avg(b.price) AS average
FROM library.authors AS a
JOIN library.books AS b ON b.author_id = a.author_id
WHERE b.price > 5
GROUP BY a.author_id, a.name
HAVING count(*) > 1
ORDER BY books DESC, a.name
LIMIT 10;
```

| Join | Keeps |
|---|---|
| `JOIN` | Only pairs that match |
| `LEFT JOIN` | All rows of the left table |
| `RIGHT JOIN` | All rows of the right table |
| `FULL JOIN` | All rows of both |
| `CROSS JOIN` | Every combination |

| Combine queries | Result |
|---|---|
| `UNION ALL` | All rows of both, with duplicates |
| `UNION` | All rows of both, without duplicates. Slower. |
| `INTERSECT` | Rows that are in both |
| `EXCEPT` | Rows of the first that aren't in the second |

| Pattern | Use |
|---|---|
| `WITH x AS (SELECT ...) SELECT ... FROM x` | Gives a name to a step |
| `WHERE EXISTS (SELECT ... )` | Is there a matching row? |
| `WHERE NOT EXISTS (SELECT ...)` | Is there none? Safer than `NOT IN`. |
| `SELECT DISTINCT member` | Removes duplicates |

## Change data

```sql
INSERT INTO library.authors (name)
VALUES ('Ursula Vernon')
RETURNING author_id;

UPDATE library.books SET price = 12.50 WHERE book_id = 1 RETURNING title, price;

DELETE FROM library.loans WHERE loan_id = 99;
```

To insert a row, or change it if it exists. The column after `ON CONFLICT` needs a unique constraint. `EXCLUDED` is the row that you tried to insert:

```sql
INSERT INTO library.authors (name)
VALUES ('Terry Pratchett')
ON CONFLICT (name) DO UPDATE SET name = EXCLUDED.name
RETURNING author_id;
```

> **Warning:** `UPDATE` and `DELETE` without `WHERE` change every row. Run them in a transaction, and look at the number of rows before you commit.

## Transactions

| Statement | Effect |
|---|---|
| `BEGIN;` | Starts a transaction |
| `COMMIT;` | Keeps the changes |
| `ROLLBACK;` | Undoes them |
| `SAVEPOINT s;` | Marks a point |
| `ROLLBACK TO s;` | Undoes everything after that point |

After an error, you see `current transaction is aborted`. Run `ROLLBACK`.

## Common errors

| Error | Usual cause |
|---|---|
| `relation "x" does not exist` | Wrong name, schema, or database. See [the search path](../../explanations/postgresql/database-objects.md#the-search-path). |
| `column "x" does not exist` | A typing error, or double quotes around a text. Text needs single quotes. |
| `violates foreign key constraint` | The parent row is missing, or child rows still exist |
| `duplicate key value violates unique constraint` | The value already exists |
| `must appear in the GROUP BY clause` | A selected column is neither grouped nor aggregated |
| `cannot be executed inside a transaction block` | Run the statement alone, for example `CREATE DATABASE` |

## Sources

- [SQL commands](https://www.postgresql.org/docs/18/sql-commands.html)
- [Data types](https://www.postgresql.org/docs/18/datatype.html), [Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html)
- [Queries](https://www.postgresql.org/docs/18/queries.html), [INSERT](https://www.postgresql.org/docs/18/sql-insert.html)
