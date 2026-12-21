---
description: A step-by-step path from a first DynamoDB table to data modeling, recovery, and running it in production.
owner: Claude
status: draft
level: beginner
topics: [dynamodb, aws]
last_reviewed:
---

# DynamoDB learning path

Amazon DynamoDB is a managed key-value and document database on AWS. There are no servers to look after, so your work is design, access, cost, and recovery. It suits large workloads with a few well-known queries. It does not suit changing questions, joins, or reports.

## Who this is for

Database engineers who know SQL and are new to DynamoDB.

## Prerequisites

- Stages 1 and 2 of the [AWS foundations learning path](aws-foundations.md), including a budget alert
- An AWS account for testing. Stages 1 and 2 also work on your own computer with [DynamoDB local](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html).
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Design a table from its access patterns
- Choose keys that spread the load
- Choose a capacity mode, and estimate the cost
- Protect and restore data
- Explain the limits of global tables

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-data-modeling) | Data modeling | Intermediate |
| [3](#stage-3-consistency-and-changes) | Consistency and changes | Intermediate |
| [4](#stage-4-security-cost-and-recovery) | Security, cost, and recovery | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Cloud resources cost money.** Use a test account, keep tables small, and delete them after each practice. Never run load tests without a limit.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Concepts | Tables, items, partition keys, and sort keys | [Core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| Getting started | Create a table, and read and write items | [Getting started](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) |
| Query or scan | A query reads one partition. A scan reads, and charges for, the whole table. | [Querying and scanning](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-query-scan.html) |

**Practice:** create a table of orders with the customer as partition key and the date as sort key. Find one customer's orders with a query, then with a scan.

**You are done when** you can show how much capacity each one used, and explain the difference.

## Stage 2: Data modeling

List every question the application asks before you create a table. Changing the keys later means copying the data.

| Topic | What to learn | Resource |
|---|---|---|
| Design | Model from access patterns, not from entities | [Data modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling.html), [From relational to DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html) |
| Keys | Avoid hot partitions | [Partition key design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html) |
| Indexes | Global and local secondary indexes, and what they cost | [Secondary indexes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/SecondaryIndexes.html) |
| Design tool | Draw and test a model | [NoSQL Workbench](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/workbench.html) |

**Practice:** design a shop with at least six access patterns. Write down the key or index that answers each one.

**You are done when** no access pattern needs a scan, and your mentor finds no hot partition.

## Stage 3: Consistency and changes

| Topic | What to learn | Resource |
|---|---|---|
| Reads | Eventually or strongly consistent. Global secondary indexes are always eventually consistent. | [Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html) |
| Transactions | Change several items together | [Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html) |
| Streams | React to every change | [Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html) |
| Expiry | Delete old items automatically | [Time to live](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) |

**Practice:** sell the last item in stock from two scripts at the same time. Use a conditional write or a transaction, so that only one succeeds.

**You are done when** the stock never goes below zero, and you can explain why.

## Stage 4: Security, cost, and recovery

| Topic | What to learn | Resource |
|---|---|---|
| Access | Give each application only the actions and items it needs | [IAM for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/security-iam.html) |
| Encryption | Who controls the keys | [Encryption at rest](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html) |
| Capacity | On-demand or provisioned, and what each costs | [Throughput capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html) |
| Recovery | Restore to any second in a window of up to 35 days, always as a new table. It is off until you turn it on. | [Point-in-time recovery](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Point-in-time-recovery.html) |

**Practice:** create a role that can only read one table. Turn on point-in-time recovery, delete some items, and restore the table.

**You are done when** the role cannot write, the items are back, and you can list the settings you had to set again on the new table.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Hot keys | Find the keys that are used most | [Contributor Insights](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/contributorinsights.html) |
| Caching | When a cache helps, and when it does not | [DynamoDB Accelerator (DAX)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.html) |
| Several regions | Copies that all accept writes, and how conflicts are settled | [Global tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html) |

**Practice:** write to one key much more often than to the others, with a low capacity limit. Watch the requests being throttled, then fix the design.

**You are done when** you can show the hot key, and the same load runs without throttling after your change.

## Final project

Build a small production-like system, and present it to the team:

- A table design, with all its access patterns
- Everything created with Terraform or CloudFormation
- Point-in-time recovery, and a successful restore test
- Alerts for throttling and errors, and a cost estimate for one month

Your mentor then adds a new question that the design does not answer, and causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a query and a scan compared
- [ ] Stage 2: a design without scans
- [ ] Stage 3: a safe stock update
- [ ] Stage 4: a read-only role, and a restored table
- [ ] Stage 5: a hot key found and fixed
- [ ] Final project: presented, and the fault resolved

## Next steps

- Compare with [Cassandra](cassandra.md), which uses a similar design style but runs on your own servers
- Continue with the [AWS database engineer learning path](aws-database-engineer.md)
