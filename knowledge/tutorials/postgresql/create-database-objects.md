---
description: Create a schema, tables, constraints, a view, and an index in PostgreSQL 18, and see how constraints refuse bad data.
owner: Claude
status: draft
level: beginner
topics: [postgresql, data-modeling]
last_reviewed:
---

# Create database objects

A database is more than tables. In this tutorial you build a small library with a schema, three tables, a view, and an index. Then you try to break the rules, and see how PostgreSQL protects the data.

> **Status: draft.** All SQL was run in December 2026 on PostgreSQL 18.7, on Ubuntu. The full sequence has not yet been run on RHEL.

## What you will have at the end

- A schema `library` with authors, books, and loans
- Rules that keep wrong data out
- A view that hides a join

Allow about 40 minutes.

## Prerequisites

- The server and the `shop` database from [Set up PostgreSQL on RHEL](setup-on-rhel.md)

## Step 1: Create a schema

```bash
psql -h localhost -U shop_user -d shop
```

A **schema** is a named group of objects inside a database, like a folder:

```sql
CREATE SCHEMA library;
```

`\dn` lists the schemas. You see `library` next to `public`, where your `orders` table is.

## Step 2: Create the tables

```sql
CREATE TABLE library.authors (
    author_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name      text NOT NULL UNIQUE
);

CREATE TABLE library.books (
    book_id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    author_id integer NOT NULL REFERENCES library.authors (author_id),
    title     text NOT NULL,
    published date,
    price     numeric(6,2) NOT NULL CHECK (price >= 0),
    details   jsonb NOT NULL DEFAULT '{}'
);

CREATE TABLE library.loans (
    loan_id     integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    book_id     integer NOT NULL REFERENCES library.books (book_id),
    member      text NOT NULL,
    loaned_on   date NOT NULL DEFAULT current_date,
    returned_on date,
    CHECK (returned_on >= loaned_on)
);
```

| Rule | Meaning |
|---|---|
| `PRIMARY KEY` | Identifies each row. Unique, and never empty. |
| `NOT NULL` | A value is required |
| `UNIQUE` | No two rows may have the same value |
| `REFERENCES` | A **foreign key**: the value must exist in the other table |
| `CHECK` | The condition must not be false |
| `DEFAULT` | Used when you don't give a value |
| `GENERATED ALWAYS AS IDENTITY` | PostgreSQL numbers the rows itself |

## Step 3: Find your tables without the prefix

```sql
SELECT * FROM books;
```

```text
ERROR:  relation "books" does not exist
```

The table exists, but PostgreSQL looks only in the schemas of the **search path**, which is normally `public`. Set it for your role in this database, and for the current session:

```sql
ALTER ROLE shop_user IN DATABASE shop SET search_path = library, public;
SET search_path = library, public;
SELECT * FROM books;
```

This time you get zero rows and no error. "Does not exist" for a table that you can see in `\dt library.*` is almost always the search path.

## Step 4: Add data

```sql
INSERT INTO authors (name) VALUES
    ('Ursula K. Le Guin'), ('Terry Pratchett'), ('Octavia E. Butler');

INSERT INTO books (author_id, title, published, price, details) VALUES
    (1, 'A Wizard of Earthsea', '1968-11-01',  9.50, '{"language": "en", "tags": ["fantasy", "classic"]}'),
    (1, 'The Dispossessed',     '1974-05-01', 12.00, '{"language": "en", "tags": ["science fiction"]}'),
    (2, 'Guards! Guards!',      '1989-11-01',  8.75, '{"language": "en", "tags": ["fantasy", "humour"]}'),
    (2, 'Mort',                 '1987-11-12',  8.25, '{"language": "en", "tags": ["fantasy", "humour"]}'),
    (3, 'Kindred',              '1979-06-01', 11.40, '{"language": "en"}');
```

You didn't give any numbers for `author_id` or `book_id`. PostgreSQL took them from a **sequence**, an object that hands out the next number. `\ds` shows the sequences.

## Step 5: Try to break the rules

Run these one at a time. **All of them fail**, and that is the goal:

```sql
INSERT INTO books (author_id, title, price) VALUES (99, 'Ghost', 5);
INSERT INTO books (author_id, title, price) VALUES (1, 'Free money', -5);
INSERT INTO books (author_id, title) VALUES (1, 'No price');
INSERT INTO authors (name) VALUES ('Terry Pratchett');
DELETE FROM authors WHERE author_id = 1;
```

| Error contains | Rule that stopped it |
|---|---|
| `violates foreign key constraint "books_author_id_fkey"` | There is no author 99 |
| `violates check constraint "books_price_check"` | A price can't be negative |
| `null value in column "price"` | `NOT NULL` |
| `duplicate key value violates unique constraint` | `UNIQUE` |
| `is still referenced from table "books"` | You can't delete an author who still has books |

Applications have bugs, and people make mistakes. A rule in the database applies to all of them.

Failed inserts also use up numbers, so your next `book_id` won't be 6. Gaps in a sequence are normal, and nothing is missing.

## Step 6: Look at a table

```sql
\d books
```

This is the command you will use most. It shows the columns, indexes, and constraints, and which tables refer to this one. Notice that the primary key created an index, `books_pkey`, but the foreign key on `author_id` didn't.

## Step 7: Add an index and a view

PostgreSQL doesn't create an index for a foreign key. Add one, because you will often look for the books of an author:

```sql
CREATE INDEX books_author_id_idx ON books (author_id);
```

A **view** is a saved query that you can use like a table:

```sql
CREATE VIEW book_list AS
SELECT b.book_id, b.title, a.name AS author, b.price
FROM books AS b
JOIN authors AS a ON a.author_id = b.author_id;

SELECT * FROM book_list ORDER BY title;
```

```text
 book_id |        title         |      author       | price
---------+----------------------+-------------------+-------
       1 | A Wizard of Earthsea | Ursula K. Le Guin |  9.50
       3 | Guards! Guards!      | Terry Pratchett   |  8.75
       5 | Kindred              | Octavia E. Butler | 11.40
       4 | Mort                 | Terry Pratchett   |  8.25
       2 | The Dispossessed     | Ursula K. Le Guin | 12.00
(5 rows)
```

The view stores no data. It runs the query each time.

## Step 8: Change a table, safely

```sql
ALTER TABLE books ADD COLUMN pages integer CHECK (pages > 0);
ALTER TABLE books DROP COLUMN pages;
```

In PostgreSQL, you can undo most changes to objects if you make them in a transaction:

```sql
BEGIN;
DROP TABLE loans;
ROLLBACK;
SELECT count(*) FROM loans;
```

The table is still there. Now try to drop a table that others need:

```sql
DROP TABLE books;
```

```text
ERROR:  cannot drop table books because other objects depend on it
DETAIL:  constraint loans_book_id_fkey on table loans depends on table books
view book_list depends on table books
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

Read such a list with care. `CASCADE` would also drop the view and the constraint, and it doesn't ask again.

## What you learned

- Objects live in schemas, and the search path decides where PostgreSQL looks.
- Constraints protect the data from every application.
- `\d` describes a table. A foreign key doesn't create an index.

## Exercise

Add a table `members` with a name and a unique email address. Which rules does it need? Then think about how you would change `loans` so that it refers to `members` instead of storing a name. You don't have to do it, because the next tutorials use `loans` as it is. When you finish, drop your table.

## Next steps

- Next tutorial: [Query data](query-data.md). Keep the schema `library`.
- Understand how the objects fit together: [Database objects](../../explanations/postgresql/database-objects.md)
- Look up the syntax: [SQL statements](../../references/postgresql/sql-statements.md)
- All tutorials for this stage: [Stage 2: PostgreSQL basics](README.md#stage-2-postgresql-basics)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-2-postgresql-basics), stage 2

## Sources

- [Data definition](https://www.postgresql.org/docs/18/ddl.html)
- [Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html), [Schemas](https://www.postgresql.org/docs/18/ddl-schemas.html)
