---
description: Create a small shop database with T-SQL on SQL Server 2025, and see where T-SQL behaves differently from PostgreSQL.
owner: Claude
status: draft
level: beginner
topics: [sql-server, postgresql]
last_reviewed:
---

# Create a shop database

T-SQL is the SQL dialect of SQL Server. In this tutorial you build a small shop database from a script, then try the parts that surprise PostgreSQL users. The biggest one is what happens after an error inside a transaction.

> **Status: draft.** Written in December 2026 from the SQL Server 2025 documentation. **Not yet run on a server:** the outputs show what to expect, and yours may look a little different.

## What you will have at the end

- A database `Shop` with three tables and some data
- A script that creates it again at any time

Allow about 45 minutes.

## Prerequisites

- [Connect with sqlcmd](connect-with-sqlcmd.md), with the `mssql` shortcut loaded: `source ~/.mssql-learn.sh`

## Step 1: Write the script

Save this as `shop.sql`:

```sql
CREATE DATABASE Shop;
GO
USE Shop;
GO
CREATE TABLE dbo.Customers (
    CustomerId int IDENTITY(1,1) PRIMARY KEY,
    Name       nvarchar(100) NOT NULL,
    Phone      varchar(20)   NULL
);
CREATE TABLE dbo.Products (
    ProductId int IDENTITY(1,1) PRIMARY KEY,
    Name      nvarchar(100) NOT NULL,
    Price     decimal(10,2) NOT NULL CHECK (Price >= 0)
);
CREATE TABLE dbo.Orders (
    OrderId    int IDENTITY(1,1) PRIMARY KEY,
    CustomerId int NOT NULL REFERENCES dbo.Customers (CustomerId),
    ProductId  int NOT NULL REFERENCES dbo.Products (ProductId),
    Quantity   int NOT NULL CHECK (Quantity > 0),
    OrderedAt  datetime2 NOT NULL DEFAULT SYSUTCDATETIME()
);
GO
INSERT INTO dbo.Customers (Name, Phone) VALUES (N'Ada', '555-0100'), (N'Grace', '');
INSERT INTO dbo.Products (Name, Price) VALUES (N'Coffee', 4.50), (N'Tea', 3.00), (N'Cake', 5.25);
INSERT INTO dbo.Orders (CustomerId, ProductId, Quantity) VALUES (1, 1, 2), (1, 3, 1), (2, 2, 4);
GO
```

| Part | Meaning |
|---|---|
| `IDENTITY(1,1)` | Numbers the rows: start at 1, add 1. Similar to `generated always as identity`. |
| `dbo` | The default schema, like `public` in PostgreSQL |
| `nvarchar`, `N'...'` | Text in any language. Step 3 shows why the `N` matters. |
| `datetime2` | Date and time. `SYSUTCDATETIME()` is the current time in UTC. |

## Step 2: Run it, and query the data

```bash
docker cp shop.sql sql1:/tmp/shop.sql
mssql -b -i /tmp/shop.sql
mssql -d Shop -W
```

```sql
SELECT c.Name AS Customer, SUM(o.Quantity * p.Price) AS Total
FROM dbo.Orders AS o
JOIN dbo.Customers AS c ON c.CustomerId = o.CustomerId
JOIN dbo.Products  AS p ON p.ProductId  = o.ProductId
GROUP BY c.Name
ORDER BY Total DESC;
GO
```

```text
Customer Total
-------- -----
Ada 14.25
Grace 12.00
```

Stay in this session for the next steps.

## Step 3: Meet the text surprises

**Upper and lower case are usually the same.** The default collation ignores the difference:

```sql
SELECT Name FROM dbo.Customers WHERE Name = N'ADA';
GO
```

This finds Ada. PostgreSQL would find nothing.

**Text without `N` can be damaged.** With the default collation, `varchar` can't store most of the world's letters:

```sql
SELECT CAST(N'日本' AS varchar(10)) AS damaged, N'日本' AS correct;
GO
```

The first column shows `??`, without an error, and the letters are lost forever if you store this. Use `nvarchar` columns and `N'...'` for names and other text that people write.

**An empty string is a normal value**, as in PostgreSQL. So Grace's phone number is empty, but not `NULL`:

```sql
SELECT Name FROM dbo.Customers WHERE Phone = '';
SELECT Name FROM dbo.Customers WHERE Phone IS NULL;
GO
```

The first query finds Grace, and the second finds nobody.

## Step 4: Get the first rows, and the new number

```sql
SELECT TOP (2) Name, Price FROM dbo.Products ORDER BY Price DESC;
GO
```

This returns Cake and Coffee. `TOP` replaces `LIMIT`.

`OUTPUT` returns values from the rows you changed, like `RETURNING` in PostgreSQL:

```sql
INSERT INTO dbo.Products (Name, Price)
OUTPUT inserted.ProductId, inserted.Name
VALUES (N'Juice', 3.75);
GO
```

## Step 5: See the most dangerous difference

Each statement saves itself unless you start a transaction. That is the same as in `psql`. But look at what happens after an error. The second insert uses customer 999, who doesn't exist:

```sql
BEGIN TRANSACTION;
INSERT INTO dbo.Orders (CustomerId, ProductId, Quantity) VALUES (1, 1, 10);
INSERT INTO dbo.Orders (CustomerId, ProductId, Quantity) VALUES (999, 1, 10);
COMMIT;
GO
SELECT COUNT(*) AS SavedOrders FROM dbo.Orders WHERE Quantity = 10;
GO
```

You see a foreign key error, and then the count is **`1`**. Half of the transaction was saved.

In PostgreSQL, an error makes the whole transaction fail. In SQL Server, many errors cancel only their own statement. The transaction continues, and `COMMIT` saves the rest.

Remove the row, and try again with one extra line:

```sql
DELETE FROM dbo.Orders WHERE Quantity = 10;
GO
SET XACT_ABORT ON;
BEGIN TRANSACTION;
INSERT INTO dbo.Orders (CustomerId, ProductId, Quantity) VALUES (1, 1, 10);
INSERT INTO dbo.Orders (CustomerId, ProductId, Quantity) VALUES (999, 1, 10);
COMMIT;
GO
SELECT COUNT(*) AS SavedOrders FROM dbo.Orders WHERE Quantity = 10;
GO
```

Now the count is `0`. With `XACT_ABORT ON`, the error stops the batch and rolls back everything. Put it at the start of every script that changes several things.

## Step 6: Roll back a table

As in PostgreSQL, you can undo most DDL:

```sql
BEGIN TRANSACTION;
DROP TABLE dbo.Orders;
ROLLBACK;
SELECT COUNT(*) AS Orders FROM dbo.Orders;
GO
QUIT
```

The table is back with its three orders. Don't leave such a transaction open on a shared server: others can't use the table until you finish.

## The differences at a glance

| Topic | PostgreSQL | SQL Server |
|---|---|---|
| First rows | `LIMIT 10` | `TOP (10)` |
| Values from changed rows | `RETURNING` | `OUTPUT` |
| Current time | `now()` | `SYSUTCDATETIME()`, or `SYSDATETIME()` for local time |
| Joining text | <code>&#124;&#124;</code> | `+`, or `CONCAT()` |
| Names with spaces | `"Order Date"` | `[Order Date]` |
| `'ADA' = 'ada'` | False | True, with the default collation |
| Error in a transaction | Everything fails | Often only that statement, unless `XACT_ABORT` is on |

## What you learned

- `CREATE DATABASE`, `IDENTITY`, `TOP`, and `OUTPUT` cover most of the new words you need.
- Use `nvarchar` and `N'...'` for text that people write.
- An error doesn't always end a transaction. Start your scripts with `SET XACT_ABORT ON`.

## Exercise

Add a table `dbo.Payments` that belongs to an order, and insert one payment. Write it as a script that uses `SET XACT_ABORT ON` and a transaction, and run it with `mssql -b -d Shop -i`. Then make the script fail on purpose, and prove that nothing was saved.

## Next steps

- Next tutorial: [Explore the system databases](explore-the-system-databases.md)
- All tutorials for this stage: [Stage 1: First steps](README.md#stage-1-first-steps)
- Learning path: [Microsoft SQL Server](../../../learning-paths/sql-server.md#stage-1-first-steps), stage 1

## Sources

- [Tutorial: write Transact-SQL statements](https://learn.microsoft.com/en-us/sql/t-sql/tutorial-writing-transact-sql-statements)
- [IDENTITY](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql-identity-property), [TOP](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql), [OUTPUT](https://learn.microsoft.com/en-us/sql/t-sql/queries/output-clause-transact-sql)
- [nchar and nvarchar](https://learn.microsoft.com/en-us/sql/t-sql/data-types/nchar-and-nvarchar-transact-sql)
- [BEGIN TRANSACTION](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/begin-transaction-transact-sql), [SET XACT_ABORT](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-xact-abort-transact-sql)
