---
description: Find out which Oracle features need an extra license, and how to see which ones a database has used, on Oracle AI Database 26ai Free.
owner: Claude
status: draft
level: beginner
topics: [oracle]
last_reviewed:
---

# Check which features cost extra

Many Oracle features are installed and ready to use, but need a separate license. The database doesn't stop you or warn you, and it records what you use. In this tutorial you see how easy it is to use such a feature by accident, and how to check a database.

> **Status: draft.** Written in December 2026 from the Oracle AI Database 26ai documentation. **Not yet run on a server:** the outputs show what to expect, and yours may look a little different.

## What you will have at the end

- A list of features that need an extra license on Enterprise Edition
- A switch turned off, so that you don't use the paid performance packs by accident

Allow about 30 minutes.

## Prerequisites

- [Learn how Oracle SQL differs](learn-how-oracle-sql-differs.md), with the user `shop`

You can't break a license rule here. The Free edition includes every feature that you use in this tutorial. The habits are for the paid servers you will look after later.

> This tutorial isn't legal advice. Your company's contract with Oracle decides what you may use. Ask the person who manages it.

## Step 1: Find the edition

```bash
docker exec -it oracle-free sqlplus / as sysdba
```

```sql
set linesize 150 pagesize 50
select banner_full from v$version;
```

The answer names the edition: here, Free. It is the first thing to check on any server, because the same feature can be included in one edition, cost extra in another, and be missing in a third.

## Step 2: Learn the features to watch

These are common ones. The [Licensing manual](https://docs.oracle.com/en/database/oracle/oracle-database/26/dblic/Licensing-Information.html) has the full list.

| Feature | On Enterprise Edition | On Free | Easy to use by accident? |
|---|---|---|---|
| Diagnostics Pack: AWR, ADDM | Extra cost | Included | **Yes.** One query or report is enough. |
| Tuning Pack: SQL Tuning Advisor, SQL Profiles | Extra cost, and needs the Diagnostics Pack | Included | **Yes** |
| Partitioning | Extra cost | Included | **Yes.** One word in `create table`. |
| Advanced Compression | Extra cost | Included | Yes |
| Active Data Guard | Extra cost | Not included | Yes. For example, by reading from a standby. |

"Works on my Free edition" therefore says nothing about whether you may use it in production.

## Step 3: Use one without a warning

Work as `shop`. Open a second terminal, and create a partitioned table:

```bash
docker exec -it oracle-free sqlplus shop@//localhost:1521/FREEPDB1
```

```sql
create table visits (
  visited_on date not null,
  page       varchar2(100)
)
partition by range (visited_on) (
  partition p2026 values less than (date '2027-01-01'),
  partition p2027 values less than (date '2028-01-01')
);
select table_name, partitioned from user_tables order by table_name;
```

`VISITS` shows `YES`. The only message was `Table created.` On an Enterprise Edition server, this one command can mean that your company needs the Partitioning option.

```sql
drop table visits purge;
exit
```

## Step 4: See what is installed

Go back to the first terminal:

```sql
column parameter format a40
column value format a10
select parameter, value from v$option
where parameter in ('Partitioning', 'Advanced Compression',
                    'Active Data Guard', 'Real Application Clusters')
order by parameter;
```

`TRUE` means **installed**. It doesn't mean **licensed**. The database has no idea what your company bought.

## Step 5: See what was used

```sql
column name format a50
select name, detected_usages, currently_used, last_usage_date
from dba_feature_usage_statistics
where detected_usages > 0
order by name;
```

Oracle checks for used features only from time to time, so a new database may show few or no rows, and probably not your partitioned table. See when it last checked:

```sql
select max(last_sample_date) as last_check from dba_feature_usage_statistics;
```

Use this list as a starting point for questions, not as proof:

- Some names are features that cost nothing.
- Something used very recently may be missing.
- The record stays after you stop using the feature or drop the table.

## Step 6: Turn off the performance packs

One parameter controls the Diagnostics and Tuning Packs:

```sql
show parameter control_management_pack_access
```

```text
NAME                                 TYPE        VALUE
------------------------------------ ----------- ------------------------------
control_management_pack_access       string      DIAGNOSTIC+TUNING
```

`DIAGNOSTIC+TUNING` is the default on Enterprise Edition too, even if nobody bought the packs. Turn them off:

```sql
alter system set control_management_pack_access = 'NONE';
show parameter control_management_pack_access
exit
```

On a server without these licenses, `NONE` is the safer setting. On a shared server, agree on it with your team first, because monitoring tools may use the packs.

This parameter covers only the two packs. No similar switch protects you from a partitioned table.

## A checklist for a real server

Before you use a feature for the first time:

1. Which edition is this server?
2. What does the [Licensing manual](https://docs.oracle.com/en/database/oracle/oracle-database/26/dblic/Licensing-Information.html) say about the feature in that edition?
3. Did the company buy the option or pack? Ask the person who manages the contract.
4. Is there a free way? For example, `v$` views such as `v$sql` show what runs now, without the Diagnostics Pack.

## What you learned

- Installed, used, and licensed are three different things. Oracle shows you the first two.
- A single command can use a paid feature, and nothing warns you.
- `control_management_pack_access = NONE` turns off the Diagnostics and Tuning Packs.

## Exercise

Open the Licensing manual and look up **SQL Plan Management** and **Data Guard** without the word "Active". For each, write down whether Enterprise Edition includes it, or whether it costs extra.

## Next steps

- Do the practice task of [stage 1 in the learning path](../../../learning-paths/oracle-database.md#stage-1-first-steps), and explain the difference between a CDB and a PDB to your mentor
- Continue with stage 2 of the path. Keep the container for it.
- All tutorials for this stage: [Stage 1: First steps](README.md#stage-1-first-steps)
- Learning path: [Oracle Database](../../../learning-paths/oracle-database.md#stage-1-first-steps), stage 1

## Sources

- [Licensing information](https://docs.oracle.com/en/database/oracle/oracle-database/26/dblic/Licensing-Information.html)
- [DBA_FEATURE_USAGE_STATISTICS](https://docs.oracle.com/en/database/oracle/oracle-database/26/refrn/DBA_FEATURE_USAGE_STATISTICS.html), [V$OPTION](https://docs.oracle.com/en/database/oracle/oracle-database/26/refrn/V-OPTION.html)
- [CONTROL_MANAGEMENT_PACK_ACCESS](https://docs.oracle.com/en/database/oracle/oracle-database/26/refrn/CONTROL_MANAGEMENT_PACK_ACCESS.html)
