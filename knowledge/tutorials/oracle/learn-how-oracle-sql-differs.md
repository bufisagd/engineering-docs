---
description: Create a user and two tables in Oracle AI Database 26ai, and see where Oracle SQL behaves differently from PostgreSQL.
owner: Claude
status: draft
level: beginner
topics: [oracle, postgresql]
last_reviewed:
---

# Learn how Oracle SQL differs

Most of your SQL works in Oracle without changes. The parts that differ often give no error, only a surprising result. In this tutorial you create a user with two tables, and meet the most common surprises.

> **Status: draft.** Written in December 2026 from the Oracle AI Database 26ai documentation. **Not yet run on a server:** the outputs show what to expect, and yours may look a little different.

## What you will have at the end

- A user `shop` with two related tables in `FREEPDB1`
- A list of Oracle habits that differ from PostgreSQL

Allow about 45 minutes.

## Prerequisites

- [Explore the instance and the database](explore-the-instance-and-database.md), with the container running

## Step 1: Make the classic mistake

Connect to the root, and try to create an application user there:

```bash
docker exec -it oracle-free sqlplus / as sysdba
```

```sql
create user shop identified by "choose-a-long-password";
```

It fails with `ORA-65096`, because users in the root need a name that starts with `C##`. If you see this error, you are almost always in the wrong container. Don't add `C##`. Move to the PDB instead:

```sql
alter session set container = freepdb1;
show con_name
```

## Step 2: Create the user

Tables are stored in a **tablespace**, a named group of data files. Check the default one:

```sql
column property_value format a20
select property_value from database_properties
where property_name = 'DEFAULT_PERMANENT_TABLESPACE';
```

The answer should be `USERS`. If it isn't, use that name in the next command. Choose your own password, and keep the double quotes, because they allow the `-` characters:

```sql
create user shop identified by "choose-a-long-password"
  default tablespace users
  quota 100m on users;
grant create session, create table to shop;
exit
```

| Part | Meaning |
|---|---|
| `quota` | How much space the user may fill. Without a quota, the user can create a table but not store rows. |
| `create session` | Permission to connect. A new user can't even do that. |

There is no `create schema` here. In Oracle, a user and its schema are the same thing: the tables of `shop` are in the schema `SHOP`.

## Step 3: Create two tables

Connect as the new user:

```bash
docker exec -it oracle-free sqlplus shop@//localhost:1521/FREEPDB1
```

```sql
create table customers (
  customer_id number generated always as identity primary key,
  name        varchar2(100) not null,
  phone       varchar2(20)
);

create table orders (
  order_id    number generated always as identity primary key,
  customer_id number not null references customers (customer_id),
  ordered_at  date default sysdate not null,
  amount      number(10,2) not null
);
```

`number` is used for whole numbers and decimals. `varchar2` is the normal text type.

```sql
select table_name from user_tables order by table_name;
```

```text
CUSTOMERS
ORDERS
```

The names are in capital letters. PostgreSQL changes names without quotes to lower case, Oracle to upper case. So `where table_name = 'customers'` finds nothing.

## Step 4: Meet the empty string

```sql
insert into customers (name, phone) values ('Ada', '555-0100');
insert into customers (name, phone) values ('Grace', '');
commit;
```

Look for customers with an empty phone number:

```sql
select name from customers where phone = '';
```

```text
no rows selected
```

```sql
select name from customers where phone is null;
```

This finds Grace. **Oracle stores an empty string as `NULL`**, and nothing is ever equal to `NULL`. For the same reason, a `not null` column refuses an empty string:

```sql
insert into customers (name) values ('');
```

It fails with `ORA-01400`, which says that you cannot insert `NULL`.

Joining text is different too:

```sql
select 'Hello ' || null as greeting from dual;
```

Oracle returns `Hello `. PostgreSQL returns `NULL`.

## Step 5: See that nothing is saved until you commit

SQL*Plus starts a transaction with your first change. There is no `begin`:

```sql
insert into orders (customer_id, amount)
  select customer_id, 49.90 from customers where name = 'Ada';
select count(*) from orders;
```

You see `1`. Leave this session open. In a **second terminal**, connect as `shop` in the same way, and run the same count. It shows `0`, because you haven't committed.

Go back to the first terminal:

```sql
rollback;
select count(*) from orders;
```

The order is gone. Insert it again, and keep it this time:

```sql
insert into orders (customer_id, amount)
  select customer_id, 49.90 from customers where name = 'Ada';
commit;
```

Two traps:

- `create`, `alter`, and `drop` commit for you, **before and after** they run. You cannot roll back a `drop table`, and a `create table` also saves the unfinished changes before it.
- `psql` saves each statement automatically, but SQL*Plus doesn't. An open transaction that you forget keeps its rows locked for other users.

## Step 6: Dates and first rows

An Oracle `date` also contains a time:

```sql
select to_char(ordered_at, 'YYYY-MM-DD HH24:MI:SS') as ordered_at from orders;
```

So `where ordered_at = date '2026-12-21'` finds only orders made exactly at midnight. Use a range instead:

```sql
select order_id from orders
where ordered_at >= trunc(sysdate)
  and ordered_at <  trunc(sysdate) + 1;
```

`trunc` removes the time, and `+ 1` adds one day.

Oracle has no `limit`. Use the standard form, which also works in PostgreSQL:

```sql
select name from customers order by name fetch first 1 row only;
exit
```

## The differences at a glance

| Topic | PostgreSQL | Oracle |
|---|---|---|
| Empty string | A normal value | `NULL` |
| `'a' \|\| null` | `NULL` | `'a'` |
| Names without quotes | Lower case | Upper case |
| `date` | Only the day | Day and time |
| First rows | `limit 10` | `fetch first 10 rows only` |
| `create table` in a transaction | Can be rolled back | Commits |
| Saving in the command-line tool | Automatic | You type `commit` |
| Query without a table | `select 1` | `select 1 from dual`. From version 23ai, `dual` is optional. |

## What you learned

- Application users and tables go in a PDB, and `ORA-65096` usually means that you are in the root.
- An empty string is `NULL`, and a `date` has a time.
- Oracle waits for your `commit`, but DDL commits without asking.

## Exercise

An application moves from Oracle to PostgreSQL. It uses `where phone is null` to find customers without a phone number. Write down why this can return fewer rows in PostgreSQL, and how you would fix the data or the query.

## Next steps

- Next tutorial: [Check which features cost extra](check-which-features-cost-extra.md)
- All tutorials for this stage: [Stage 1: First steps](README.md#stage-1-first-steps)
- Learning path: [Oracle Database](../../../learning-paths/oracle-database.md#stage-1-first-steps), stage 1

## Sources

- [Nulls](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/Nulls.html), [Concatenation operator](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/Concatenation-Operator.html)
- [CREATE USER](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/CREATE-USER.html), [COMMIT](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/COMMIT.html)
- [Data types](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/Data-Types.html), [SELECT](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/SELECT.html)
- [Selecting from the DUAL table](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/Selecting-from-the-DUAL-Table.html)
