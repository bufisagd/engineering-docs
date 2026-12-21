---
description: A specialization path for designing data platforms on Google Cloud, from platform organization and storage strategy to governance, reliability, cost, and architecture decisions.
owner: Claude
status: draft
level: advanced
topics: [gcp, architecture, analytics]
last_reviewed:
---

# Google Cloud for data architects learning path

This path teaches you to design a data platform on Google Cloud, not to build it. You already know how each service works. Here you learn to choose between them, to organize them for many teams, and to explain your choices so that others can question them and live with them.

It is the specialization at the end of the Google Cloud series. It builds on [Google Cloud foundations](gcp-foundations.md) and [Google Cloud for data engineers](gcp-data-engineer.md), and doesn't repeat them.

## Who this is for

Experienced data engineers and database engineers who are moving into a data architect role.

## Prerequisites

- The [Google Cloud for data engineers learning path](gcp-data-engineer.md), or equal hands-on experience with BigQuery, pipelines, and governance controls
- Stage 6 of the [Google Cloud for database engineers learning path](gcp-database-engineer.md#stage-6-choosing-a-database-service), to know the databases a platform reads from
- A Google Cloud organization for testing, or a mentor who can grant access to one. Some stages need folders and organization policies.
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Organize projects, networks, and billing for a data platform used by many teams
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

> Most practices in this path are designs on paper, reviewed by your mentor. Build only what you need to test a decision, and delete it afterwards. Organization policies and VPC Service Controls affect every project under them: try them in a test folder only.

## Stage 1: Platform organization

The foundations path taught what folders, Shared VPC, and organization policies are. This stage is about laying them out for a data platform with many teams, which is hard to change later.

| Topic | What to learn | Resource |
|---|---|---|
| Layout | One project per domain and environment, and why storage and compute projects are often split | [Enterprise foundations blueprint](https://docs.cloud.google.com/architecture/security-foundations) |
| Data residency | Keep data in allowed regions with organization policies | [Resource locations constraint](https://docs.cloud.google.com/resource-manager/docs/organization-policy/defining-locations) |
| Shared network | One network for many data projects | [Shared VPC](https://docs.cloud.google.com/vpc/docs/shared-vpc) |
| Chargeback | Show each team what it costs, from labels and the billing export | [Billing export](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery) |
| Compute isolation | Separate slot reservations for production, ad hoc analysis, and data science | [Workload management](https://docs.cloud.google.com/bigquery/docs/reservations-intro) |

**Practice:** draw a folder and project layout for a company with three domains (sales, finance, and marketing) and three environments. Show which groups get which roles, where the network lives, which regions data may use, and how reservations are assigned.

**You are done when** your mentor can point to any dataset in the drawing and you can say who can read it, who can change it, where it may be stored, and which budget pays for it.

## Stage 2: Storage strategy

| Topic | What to learn | Resource |
|---|---|---|
| Warehouse, lake, or lakehouse | When BigQuery native tables are enough, and when open formats pay off | [Data lakehouse on Google Cloud](https://docs.cloud.google.com/architecture/big-data-analytics) |
| Open formats | Iceberg tables shared by BigQuery, Spark, and other engines | [BigQuery tables for Apache Iceberg](https://docs.cloud.google.com/bigquery/docs/iceberg-tables), [BigLake metastore](https://docs.cloud.google.com/bigquery/docs/about-blms) |
| Modeling approach | Star schemas, wide tables, or Data Vault, and the trade-offs of each | [Kimball techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| Data lifecycle | From arrival to deletion: retention, archive, and legal holds | [Data lifecycle on Google Cloud](https://docs.cloud.google.com/architecture/data-lifecycle-cloud-platform) |
| Storage cost | Logical or physical billing, long-term storage, and time travel | [Storage pricing](https://cloud.google.com/bigquery/pricing#storage) |

**Practice:** for a company that runs Spark jobs today and wants BigQuery for reports, write a storage design: where each layer lives, in which format, how long it is kept, and how it is deleted.

**You are done when** the design says, for each layer, who reads it with which engine, and your mentor agrees that a simpler option was considered.

## Stage 3: Integration architecture

| Topic | What to learn | Resource |
|---|---|---|
| Choosing a pattern | Batch, streaming, or CDC per source, by freshness, volume, and change | [Data analytics architectures](https://docs.cloud.google.com/architecture/big-data-analytics) |
| Event-driven design | Events as the record of what happened, shared by many consumers | [Event-driven architectures](https://docs.cloud.google.com/eventarc/docs/event-driven-architectures) |
| Data contracts | Schemas that producers promise to keep, and what happens when they change | [Pub/Sub schemas](https://docs.cloud.google.com/pubsub/docs/schemas) |
| Hybrid and multi-cloud | Data that stays on-premises or in another cloud | [BigQuery Omni](https://docs.cloud.google.com/bigquery/docs/omni-introduction) |
| Operational databases | Reports on live data in AlloyDB, or a copy in BigQuery | [AlloyDB columnar engine](https://docs.cloud.google.com/alloydb/docs/columnar-engine/about), [Datastream](https://docs.cloud.google.com/datastream/docs/overview) |

**Practice:** take ten sources from a real or invented company. For each, choose a pattern and a service, state the freshness it delivers, and estimate its monthly cost. Define a contract for one event stream.

**You are done when** every source has a pattern your mentor accepts, and you can say what happens to consumers when the contracted schema changes.

## Stage 4: Governance design

The data engineer path built the controls. This stage decides who owns them, how they scale, and how they are proven to an auditor.

| Topic | What to learn | Resource |
|---|---|---|
| Ownership model | A central team, or domain teams that own their data products (data mesh) | [Data mesh on Google Cloud](https://docs.cloud.google.com/architecture/data-mesh) |
| Catalog design | Business glossary, aspects, and who keeps descriptions correct | [Dataplex Universal Catalog](https://docs.cloud.google.com/dataplex/docs/catalog-overview) |
| Taxonomy | One set of policy tags for the company, and who may change it | [Policy tags best practices](https://docs.cloud.google.com/bigquery/docs/best-practices-policy-tags) |
| Data products | Share curated data across domains and companies | [BigQuery sharing](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction) |
| Perimeters | Which projects go inside VPC Service Controls, and how pipelines cross them | [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/overview) |
| Keys and compliance | When CMEK is required, and how to show auditors who accessed what | [CMEK in BigQuery](https://docs.cloud.google.com/bigquery/docs/customer-managed-encryption), [Cloud Audit Logs](https://docs.cloud.google.com/logging/docs/audit) |

**Practice:** write a governance design for the company from stage 1: the ownership model, the policy tag taxonomy, which datasets are shared as data products, and where the perimeters are. Test one perimeter in dry-run mode in a test folder.

**You are done when** your mentor can name any sensitive column and you can say who may see it, who decided that, and where the proof is kept.

## Stage 5: Reliability and cost

| Topic | What to learn | Resource |
|---|---|---|
| Locations | Regions compared with multi-regions, for cost, speed, and law | [BigQuery locations](https://docs.cloud.google.com/bigquery/docs/locations) |
| Regional failure | Replicate datasets and fail over to another region | [Managed disaster recovery](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery) |
| Pipeline recovery | What a lost region means for streams, Composer, and Datastream | [Disaster recovery planning](https://docs.cloud.google.com/architecture/dr-scenarios-planning-guide) |
| Capacity strategy | On-demand or editions, baseline and autoscaling slots, commitments | [Editions](https://docs.cloud.google.com/bigquery/docs/editions-intro), [Slot autoscaling](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro) |
| FinOps | Forecast, review, and own cloud costs as a team practice | [Cost optimization pillar](https://docs.cloud.google.com/architecture/framework/cost-optimization) |
| Estimates | Estimate a platform's monthly cost before it is built | [Pricing calculator](https://cloud.google.com/products/calculator) |

**Practice:** set recovery time and recovery point targets for three datasets of different importance, and design how each is met. Then estimate the platform's cost on on-demand pricing and on an edition, from the job history of your data engineer project.

**You are done when** every target has a design and a monthly cost, and you can say at what level of use the edition becomes cheaper.

## Stage 6: Architecture decisions

An architect's main output is not a pipeline. It is a decision that others can understand, question, and live with.

| Topic | What to learn | Resource |
|---|---|---|
| Reference designs | Google's own data designs, and their trade-offs | [Big data and analytics resources](https://docs.cloud.google.com/architecture/big-data-analytics) |
| Design review | Review a design for reliability, security, cost, and operations | [Well-Architected Framework](https://docs.cloud.google.com/architecture/framework) |
| Decision records | Write down the context, the options, the choice, and its consequences | [Architecture decision records](https://adr.github.io/) |
| Diagrams | Diagrams for different readers, from executives to engineers | [C4 model](https://c4model.com/) |
| Communication | Present a trade-off to people who don't know the services | [Architecture Center](https://docs.cloud.google.com/architecture) |

**Practice:** write an ADR for one real choice, such as "a lakehouse with Iceberg tables, or BigQuery native tables only" or "a central data team, or data mesh". Compare at least two options on cost, skills needed, lock-in, and operational work. Present it to someone outside the data team.

**You are done when** a colleague who was not involved can read the ADR and explain the choice and its main risk back to you.

## Final project

Design a data platform for an invented company with three domains, and present it to the team:

- A folder and project layout, with access, regions, and reservations
- A storage design with layers, formats, and retention
- An integration plan for at least six sources, with patterns, freshness, and cost
- A governance design: ownership, taxonomy, data products, and perimeters
- Recovery targets and how they are met
- A cost estimate for one month, on two pricing models
- Context and container diagrams, and at least three ADRs

Build one small part of it to prove the riskiest decision works.

Your mentor then gives you a new requirement without warning, such as "the finance team needs the data within five minutes" or "this data must stay in the EU". Explain what changes in your design, what it costs, and record it as a new ADR.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a platform layout with access, residency, and budgets explained
- [ ] Stage 2: a storage design with lifecycle and formats
- [ ] Stage 3: an integration plan for ten sources, and one data contract
- [ ] Stage 4: a governance design, and a perimeter tested in dry-run mode
- [ ] Stage 5: recovery targets with designs, and a cost comparison
- [ ] Stage 6: an ADR that a colleague can explain back
- [ ] Final project: presented, the new requirement answered in an ADR

## Next steps

- Prepare for the [Professional Cloud Architect](https://cloud.google.com/learn/certification/cloud-architect) certification
- Learn the database side in depth in the [database engineer path](gcp-database-engineer.md)
- The same stages exist for [AWS](aws-data-architect.md) and [Alibaba Cloud](alibaba-cloud-data-architect.md)
