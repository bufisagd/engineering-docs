---
description: A specialization path for designing data platforms on AWS, from multi-account organization and storage strategy to governance, reliability, cost, and architecture decisions.
owner: Claude
status: draft
level: advanced
topics: [aws, architecture, analytics]
last_reviewed:
---

# AWS for data architects learning path

This path teaches you to design a data platform on AWS, not to build it. You already know how each service works. Here you learn to choose between them, to organize them for many teams, and to explain your choices so that others can question them and live with them.

It is the specialization at the end of the AWS series. It builds on [AWS foundations](aws-foundations.md) and [AWS for data engineers](aws-data-engineer.md), and doesn't repeat them.

## Who this is for

Experienced data engineers and database engineers who are moving into a data architect role.

## Prerequisites

- The [AWS for data engineers learning path](aws-data-engineer.md), or equal hands-on experience with S3, Redshift, pipelines, and Lake Formation
- Stage 6 of the [AWS for database engineers learning path](aws-database-engineer.md#stage-6-choosing-a-database-service), to know the databases a platform reads from
- An AWS organization for testing, or a mentor who can grant access to one. Some stages need several accounts and service control policies.
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Organize accounts, networks, and billing for a data platform used by many teams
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

> Most practices in this path are designs on paper, reviewed by your mentor. Build only what you need to test a decision, and delete it afterwards. Service control policies affect every account under them: try them in a test organizational unit only.

## Stage 1: Platform organization

The foundations path taught what organizations, SCPs, and shared networks are. This stage is about laying them out for a data platform with many teams, which is hard to change later.

| Topic | What to learn | Resource |
|---|---|---|
| Layout | Accounts per domain and environment, and separate accounts for producing and consuming data | [Organizing your AWS environment](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) |
| Data residency | Keep data in allowed regions with SCPs | [Deny access by region](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_examples_general.html) |
| Cross-account data | Share catalog tables between accounts | [Lake Formation cross-account sharing](https://docs.aws.amazon.com/lake-formation/latest/dg/cross-account-permissions.html) |
| Chargeback | Show each team what it costs, from tags and cost categories | [Cost categories](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-cost-categories.html) |
| Compute isolation | Separate workgroups for production, ad hoc analysis, and data science | [Redshift Serverless workgroups](https://docs.aws.amazon.com/redshift/latest/mgmt/serverless-workgroup-namespace.html), [Athena workgroups](https://docs.aws.amazon.com/athena/latest/ug/workgroups-manage-queries-control-costs.html) |

**Practice:** draw an account layout for a company with three domains (sales, finance, and marketing) and three environments. Show who can access which account, where the catalog lives, which regions data may use, and how compute is separated.

**You are done when** your mentor can point to any table in the drawing and you can say who can read it, who can change it, where it may be stored, and which budget pays for it.

## Stage 2: Storage strategy

| Topic | What to learn | Resource |
|---|---|---|
| Warehouse, lake, or lakehouse | When Redshift alone is enough, and when open formats in S3 pay off | [Modern data architecture on AWS](https://docs.aws.amazon.com/whitepapers/latest/derive-insights-from-aws-modern-data/modern-data-architecture.html) |
| Open formats | Iceberg tables shared by Athena, Redshift, EMR, and other engines | [S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html), [Iceberg on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/apache-iceberg-on-aws/introduction.html) |
| Modeling approach | Star schemas, wide tables, or Data Vault, and the trade-offs of each | [Kimball techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/) |
| Data lifecycle | From arrival to deletion: retention, archive, and legal holds | [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html), [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) |
| Storage cost | Storage classes, Intelligent-Tiering, and Redshift managed storage | [S3 Intelligent-Tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html) |

**Practice:** for a company that runs Spark jobs on EMR today and wants Redshift for reports, write a storage design: where each layer lives, in which format, how long it is kept, and how it is deleted.

**You are done when** the design says, for each layer, who reads it with which engine, and your mentor agrees that a simpler option was considered.

## Stage 3: Integration architecture

| Topic | What to learn | Resource |
|---|---|---|
| Choosing a pattern | Batch, streaming, or CDC per source, by freshness, volume, and change | [Data Analytics Lens](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html) |
| Event-driven design | Events as the record of what happened, shared by many consumers | [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html) |
| Data contracts | Schemas that producers promise to keep, and what happens when they change | [Glue Schema Registry](https://docs.aws.amazon.com/glue/latest/dg/schema-registry.html) |
| Hybrid | Data that stays on-premises or in another cloud | [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html), [Athena federated query](https://docs.aws.amazon.com/athena/latest/ug/connect-to-a-data-source.html) |
| Operational databases | Zero-ETL from Aurora, RDS, and DynamoDB, or your own pipelines | [Zero-ETL integrations](https://docs.aws.amazon.com/redshift/latest/mgmt/zero-etl-using.html) |

**Practice:** take ten sources from a real or invented company. For each, choose a pattern and a service, state the freshness it delivers, and estimate its monthly cost. Define a contract for one event stream.

**You are done when** every source has a pattern your mentor accepts, and you can say what happens to consumers when the contracted schema changes.

## Stage 4: Governance design

The data engineer path built the controls. This stage decides who owns them, how they scale, and how they are proven to an auditor.

| Topic | What to learn | Resource |
|---|---|---|
| Ownership model | A central team, or domain teams that own their data products (data mesh) | [Data mesh on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-data-mesh/welcome.html) |
| Catalog design | Business glossary, metadata forms, and who keeps descriptions correct | [Amazon SageMaker Catalog](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/working-with-business-catalog.html) |
| Tag-based access | Grant access by tags instead of table by table, so it scales | [Lake Formation tag-based access control](https://docs.aws.amazon.com/lake-formation/latest/dg/tag-based-access-control.html) |
| Data products | Share curated data across domains and companies | [Redshift data sharing](https://docs.aws.amazon.com/redshift/latest/dg/datashare-overview.html), [AWS Data Exchange](https://docs.aws.amazon.com/data-exchange/latest/userguide/what-is.html) |
| Perimeters | Allow data access only from your identities, resources, and networks | [Data perimeters on AWS](https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/building-a-data-perimeter-on-aws.html) |
| Keys and compliance | When customer managed keys are required, and how to show auditors who accessed what | [AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html), [CloudTrail data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html) |

**Practice:** write a governance design for the company from stage 1: the ownership model, the tags used for access, which datasets are shared as data products, and where the perimeters are. Test one tag-based grant across two accounts.

**You are done when** your mentor can name any sensitive column and you can say who may see it, who decided that, and where the proof is kept.

## Stage 5: Reliability and cost

| Topic | What to learn | Resource |
|---|---|---|
| Locations | Which regions, for cost, speed, and law | [Choosing a region](https://aws.amazon.com/blogs/architecture/what-to-consider-when-selecting-a-region-for-your-workloads/) |
| Regional failure | Copy data and warehouses to another region | [S3 Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html), [Redshift cross-region snapshots](https://docs.aws.amazon.com/redshift/latest/mgmt/cross-region-snapshot-copy.html) |
| Recovery strategies | Backup and restore, pilot light, warm standby, and active-active | [Disaster recovery on AWS](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html) |
| Capacity strategy | Serverless or provisioned, reserved nodes, and Savings Plans | [Redshift reserved nodes](https://docs.aws.amazon.com/redshift/latest/mgmt/purchase-reserved-node-instance.html), [Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html) |
| FinOps | Forecast, review, and own cloud costs as a team practice | [Cost Optimization pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html) |
| Estimates | Estimate a platform's monthly cost before it is built | [AWS Pricing Calculator](https://calculator.aws/) |

**Practice:** set recovery time and recovery point targets for three datasets of different importance, and design how each is met. Then estimate the platform's cost on Redshift Serverless and on provisioned nodes, from the usage of your data engineer project.

**You are done when** every target has a design and a monthly cost, and you can say at what level of use provisioned nodes become cheaper.

## Stage 6: Architecture decisions

An architect's main output is not a pipeline. It is a decision that others can understand, question, and live with.

| Topic | What to learn | Resource |
|---|---|---|
| Reference designs | AWS's own data designs, and their trade-offs | [AWS Architecture Center: analytics](https://aws.amazon.com/architecture/analytics-big-data/) |
| Design review | Review a design for reliability, security, cost, and operations | [Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [Data Analytics Lens](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/analytics-lens.html) |
| Decision records | Write down the context, the options, the choice, and its consequences | [ADR process](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html) |
| Diagrams | Diagrams for different readers, from executives to engineers | [C4 model](https://c4model.com/) |
| Communication | Present a trade-off to people who don't know the services | [AWS Prescriptive Guidance](https://aws.amazon.com/prescriptive-guidance/) |

**Practice:** write an ADR for one real choice, such as "a lakehouse with Iceberg tables, or Redshift only" or "a central data team, or data mesh". Compare at least two options on cost, skills needed, lock-in, and operational work. Present it to someone outside the data team.

**You are done when** a colleague who was not involved can read the ADR and explain the choice and its main risk back to you.

## Final project

Design a data platform for an invented company with three domains, and present it to the team:

- An account layout, with access, regions, and compute separation
- A storage design with layers, formats, and retention
- An integration plan for at least six sources, with patterns, freshness, and cost
- A governance design: ownership, access tags, data products, and perimeters
- Recovery targets and how they are met
- A cost estimate for one month, on two capacity models
- Context and container diagrams, and at least three ADRs

Build one small part of it to prove the riskiest decision works.

Your mentor then gives you a new requirement without warning, such as "the finance team needs the data within five minutes" or "this data must stay in the EU". Explain what changes in your design, what it costs, and record it as a new ADR.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: an account layout with access, residency, and budgets explained
- [ ] Stage 2: a storage design with lifecycle and formats
- [ ] Stage 3: an integration plan for ten sources, and one data contract
- [ ] Stage 4: a governance design, and a tag-based grant tested across accounts
- [ ] Stage 5: recovery targets with designs, and a cost comparison
- [ ] Stage 6: an ADR that a colleague can explain back
- [ ] Final project: presented, the new requirement answered in an ADR

## Next steps

- Prepare for the [AWS Certified Solutions Architect – Professional](https://aws.amazon.com/certification/certified-solutions-architect-professional/) certification
- Learn the database side in depth in the [database engineer path](aws-database-engineer.md)
- The same stages exist for [Google Cloud](gcp-data-architect.md) and [Alibaba Cloud](alibaba-cloud-data-architect.md)
