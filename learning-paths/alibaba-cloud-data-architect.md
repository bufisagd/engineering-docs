---
description: A specialization path for designing data platforms on Alibaba Cloud, from account organization and storage strategy to governance, reliability, cost, and architecture decisions.
owner: Claude
status: draft
level: advanced
topics: [alibaba-cloud, architecture, analytics]
last_reviewed:
---

# Alibaba Cloud for data architects learning path

This path teaches you to design a data platform on Alibaba Cloud, not to build it. You already know how each service works. Here you learn to choose between them, to organize them for many teams, and to explain your choices so that others can question them and live with them.

It is the specialization at the end of the Alibaba Cloud series. It builds on [Alibaba Cloud foundations](alibaba-cloud-foundations.md) and [Alibaba Cloud for data engineers](alibaba-cloud-data-engineer.md), and doesn't repeat them.

## Who this is for

Experienced data engineers and database engineers who are moving into a data architect role.

## Prerequisites

- The [Alibaba Cloud for data engineers learning path](alibaba-cloud-data-engineer.md), or equal hands-on experience with MaxCompute, DataWorks, and pipelines
- Stage 6 of the [Alibaba Cloud for database engineers learning path](alibaba-cloud-database-engineer.md#stage-6-choosing-a-database-service), to know the databases a platform reads from
- An Alibaba Cloud account with Resource Directory for testing, or a mentor who can grant access to one. Some stages need several accounts and control policies.
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Organize accounts, workspaces, and billing for a data platform used by many teams
- Decide between a warehouse, a lake, and a lakehouse, and plan data from arrival to deletion
- Choose an integration pattern for each source, and define contracts between teams
- Design governance that scales, from a central team or with data mesh
- Design for regional failure and for a predictable bill
- Write architecture decision records (ADRs) that compare options, costs, and risks

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-platform-organization) | Platform organization | Advanced |
| [2](#stage-2-storage-strategy) | Storage strategy | Advanced |
| [3](#stage-3-integration-architecture) | Integration architecture | Advanced |
| [4](#stage-4-governance-design) | Governance design | Advanced |
| [5](#stage-5-reliability-and-cost) | Reliability and cost | Advanced |
| [6](#stage-6-architecture-decisions) | Architecture decisions | Advanced |

> Most practices in this path are designs on paper, reviewed by your mentor. Build only what you need to test a decision, and release it afterwards. Control policies affect every account under them: try them in a test folder only.

## Stage 1: Platform organization

The foundations path taught what Resource Directory, control policies, and Cloud Enterprise Network are. This stage is about laying them out for a data platform with many teams, which is hard to change later.

| Topic | What to learn | Resource |
|---|---|---|
| Layout | Accounts per domain and environment, set up as a landing zone | [Cloud Governance Center](https://www.alibabacloud.com/help/en/cloud-governance-center/), [Resource Directory](https://www.alibabacloud.com/help/en/resource-management/resource-directory/) |
| Data residency | Which regions data may use. Data in the Chinese mainland has its own rules for leaving the country: involve your legal team. | [Regions and zones](https://www.alibabacloud.com/help/en/ecs/user-guide/regions-and-zones) |
| Workspaces | DataWorks workspaces and MaxCompute projects per domain and environment | [Basic and standard workspaces](https://www.alibabacloud.com/help/en/dataworks/user-guide/differences-between-workspaces-in-basic-mode-and-workspaces-in-standard-mode) |
| Chargeback | Show each team what it costs, from tags and resource groups | [Tags](https://www.alibabacloud.com/help/en/resource-management/tag/) |
| Compute isolation | Separate quota groups for production, ad hoc analysis, and data science | [MaxCompute](https://www.alibabacloud.com/help/en/maxcompute) |

**Practice:** draw an account and workspace layout for a company with three domains (sales, finance, and marketing) and three environments. Show who can access which workspace, which regions data may use, and how compute quotas are separated.

**You are done when** your mentor can point to any table in the drawing and you can say who can read it, who can change it, where it may be stored, and which budget pays for it.

## Stage 2: Storage strategy

| Topic | What to learn | Resource |
|---|---|---|
| Warehouse, lake, or lakehouse | When MaxCompute alone is enough, and when open formats in OSS pay off | [MaxCompute](https://www.alibabacloud.com/help/en/maxcompute) |
| Open formats | Paimon and Iceberg tables shared by MaxCompute, Flink, Spark, and Hologres | [Data Lake Formation](https://www.alibabacloud.com/help/en/dlf), [Apache Paimon](https://paimon.apache.org/docs/master/) |
| Modeling approach | Layered warehouse models, star schemas, or Data Vault, and the trade-offs of each | [DataWorks Data Modeling](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-modeling-overview), [Kimball techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| Data lifecycle | From arrival to deletion: table lifecycles, archive, and retention | [MaxCompute lifecycle](https://www.alibabacloud.com/help/en/maxcompute/user-guide/lifecycle), [Object Storage Service](https://www.alibabacloud.com/help/en/oss/) |
| Storage cost | Storage classes in OSS, and storage pricing in MaxCompute | [MaxCompute billable items](https://www.alibabacloud.com/help/en/maxcompute/product-overview/billable-items-and-billing-methods) |

**Practice:** for a company that runs Flink and Spark jobs today and wants MaxCompute for reports, write a storage design: where each layer lives, in which format, how long it is kept, and how it is deleted.

**You are done when** the design says, for each layer, who reads it with which engine, and your mentor agrees that a simpler option was considered.

## Stage 3: Integration architecture

| Topic | What to learn | Resource |
|---|---|---|
| Choosing a pattern | Batch, streaming, or CDC per source, by freshness, volume, and change | [DataWorks Data Integration](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-integration), [Realtime Compute for Apache Flink](https://www.alibabacloud.com/help/en/flink) |
| Event-driven design | Events as the record of what happened, shared by many consumers | [EventBridge](https://www.alibabacloud.com/help/en/eventbridge) |
| Data contracts | Schemas that producers promise to keep, and what happens when they change | [ApsaraMQ for Kafka](https://www.alibabacloud.com/help/en/apsaramq-for-kafka) |
| Hybrid | Data that stays on-premises or in another cloud | [Express Connect](https://www.alibabacloud.com/help/en/express-connect), [Data Transmission Service](https://www.alibabacloud.com/help/en/dts) |
| Operational databases | A copy in the warehouse, or reports on a real-time engine such as AnalyticDB | [AnalyticDB for MySQL](https://www.alibabacloud.com/help/en/analyticdb/analyticdb-for-mysql), [Hologres](https://www.alibabacloud.com/help/en/hologres) |

**Practice:** take ten sources from a real or invented company. For each, choose a pattern and a service, state the freshness it delivers, and estimate its monthly cost. Define a contract for one event stream.

**You are done when** every source has a pattern your mentor accepts, and you can say what happens to consumers when the contracted schema changes.

## Stage 4: Governance design

The data engineer path built the controls. This stage decides who owns them, how they scale, and how they are proven to an auditor.

| Topic | What to learn | Resource |
|---|---|---|
| Ownership model | A central team, or domain teams that own their data products (data mesh) | [Data mesh (Thoughtworks)](https://martinfowler.com/articles/data-mesh-principles.html) |
| Governance program | Scores, issues, and owners for data across workspaces | [Data Governance Center](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-governance-center) |
| Catalog design | Business descriptions, and who keeps them correct | [DataWorks Data Map](https://www.alibabacloud.com/help/en/dataworks/user-guide/data-map) |
| Sensitivity levels | One set of labels for the company, and who may change it | [Label-based access control](https://www.alibabacloud.com/help/en/maxcompute/user-guide/label-based-access-control), [Data Security Center](https://www.alibabacloud.com/help/en/dsc/) |
| Data products | Share curated data across domains as tables or APIs | [Packages for cross-project access](https://www.alibabacloud.com/help/en/maxcompute/user-guide/cross-project-resource-access-based-on-packages), [DataWorks](https://www.alibabacloud.com/help/en/dataworks) |
| Keys and compliance | When your own keys are required, and how to show auditors who accessed what | [Key Management Service](https://www.alibabacloud.com/help/en/kms/), [ActionTrail](https://www.alibabacloud.com/help/en/actiontrail/) |

**Practice:** write a governance design for the company from stage 1: the ownership model, the sensitivity labels, which tables are shared as data products, and how access is approved. Test one label-based rule across two projects.

**You are done when** your mentor can name any sensitive column and you can say who may see it, who decided that, and where the proof is kept.

## Stage 5: Reliability and cost

| Topic | What to learn | Resource |
|---|---|---|
| Locations | Which regions, for cost, speed, and law | [Regions and zones](https://www.alibabacloud.com/help/en/ecs/user-guide/regions-and-zones) |
| Regional failure | Copy data to another region, and restore it there | [OSS cross-region replication](https://www.alibabacloud.com/help/en/oss/user-guide/cross-region-replication-overview), [MaxCompute backup and restoration](https://www.alibabacloud.com/help/en/maxcompute/user-guide/backup-and-restoration) |
| Recovery design | Reliability principles and recovery targets | [Well-Architected Framework](https://www.alibabacloud.com/help/en/well-architected) |
| Capacity strategy | Pay-as-you-go or subscription compute units, and quota groups | [Billable items and billing methods](https://www.alibabacloud.com/help/en/maxcompute/product-overview/billable-items-and-billing-methods), [MaxCompute](https://www.alibabacloud.com/help/en/maxcompute) |
| FinOps | Forecast, review, and own cloud costs as a team practice | [MaxCompute cost management](https://www.alibabacloud.com/help/en/maxcompute/user-guide/cost-management) |
| Estimates | Estimate a platform's monthly cost before it is built | [Pricing calculator](https://www.alibabacloud.com/en/pricing-calculator) |

**Practice:** set recovery time and recovery point targets for three datasets of different importance, and design how each is met. Then estimate the platform's cost on pay-as-you-go and on subscription compute units, from the usage of your data engineer project.

**You are done when** every target has a design and a monthly cost, and you can say at what level of use subscription becomes cheaper.

## Stage 6: Architecture decisions

An architect's main output is not a pipeline. It is a decision that others can understand, question, and live with.

| Topic | What to learn | Resource |
|---|---|---|
| Reference designs | Alibaba Cloud's own architectures, and their trade-offs | [Architecture Center](https://www.alibabacloud.com/en/architecture/index) |
| Design review | Review a design for reliability, security, cost, and operations | [Well-Architected Framework](https://www.alibabacloud.com/help/en/well-architected) |
| Decision records | Write down the context, the options, the choice, and its consequences | [Architecture decision records](https://adr.github.io/) |
| Diagrams | Diagrams for different readers, from executives to engineers | [C4 model](https://c4model.com/) |

**Practice:** write an ADR for one real choice, such as "a lakehouse with Paimon tables, or MaxCompute only" or "a central data team, or data mesh". Compare at least two options on cost, skills needed, lock-in, and operational work. Present it to someone outside the data team.

**You are done when** a colleague who was not involved can read the ADR and explain the choice and its main risk back to you.

## Final project

Design a data platform for an invented company with three domains, and present it to the team:

- An account and workspace layout, with access, regions, and compute quotas
- A storage design with layers, formats, and retention
- An integration plan for at least six sources, with patterns, freshness, and cost
- A governance design: ownership, sensitivity labels, data products, and approvals
- Recovery targets and how they are met
- A cost estimate for one month, on two billing models
- Context and container diagrams, and at least three ADRs

Build one small part of it to prove the riskiest decision works.

Your mentor then gives you a new requirement without warning, such as "the finance team needs the data within five minutes" or "this data must stay in the Chinese mainland". Explain what changes in your design, what it costs, and record it as a new ADR.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: an account and workspace layout with access, residency, and budgets explained
- [ ] Stage 2: a storage design with lifecycle and formats
- [ ] Stage 3: an integration plan for ten sources, and one data contract
- [ ] Stage 4: a governance design, and a label-based rule tested across projects
- [ ] Stage 5: recovery targets with designs, and a cost comparison
- [ ] Stage 6: an ADR that a colleague can explain back
- [ ] Final project: presented, the new requirement answered in an ADR

## Next steps

- Prepare for a professional-level certification from [Alibaba Cloud Academy](https://edu.alibabacloud.com/certification)
- Learn the database side in depth in the [database engineer path](alibaba-cloud-database-engineer.md)
- The same stages exist for [Google Cloud](gcp-data-architect.md) and [AWS](aws-data-architect.md)
