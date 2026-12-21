---
description: The shared starting point for working on Google Cloud: projects, access, networks, observability, security, and infrastructure as code.
owner: Claude
status: draft
level: beginner
topics: [gcp]
last_reviewed:
---

# Google Cloud foundations learning path

This path teaches the parts of Google Cloud (GCP) that every engineer uses, whatever they build: how projects are organized, who can do what, how networks connect things, how to see what is happening, and how to create it all from code.

It is the first path in the Google Cloud series. The role paths build on it and don't repeat it:

```mermaid
flowchart LR
    F[Google Cloud foundations] --> DB[Database engineer]
    F --> DE[Data engineer]
    DE --> DA[Data architect]
    DB -.-> DA
```

## Who this is for

Engineers who are new to Google Cloud: database engineers, data engineers, developers, and operators.

## Prerequisites

- Comfort with the Linux command line: stages 1 and 2 of the [PostgreSQL DBA learning path](postgresql-dba.md) cover enough
- Basic networking: IP addresses, subnets, ports, and DNS
- A Google Cloud project for testing, with billing enabled. A personal [free trial](https://cloud.google.com/free) is enough.
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Organize projects for a team, and control what they cost
- Grant access to groups and service accounts with the least privilege needed
- Build a private network where services talk without public IP addresses
- Find logs, build dashboards, and get alerted when something is wrong
- Store secrets safely, and explain how data is encrypted
- Create and change all of this with Terraform, through review

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-projects-and-cost) | Projects and cost | Beginner |
| [2](#stage-2-identity-and-access) | Identity and access | Beginner |
| [3](#stage-3-networking) | Networking | Intermediate |
| [4](#stage-4-compute-and-storage-basics) | Compute and storage basics | Beginner |
| [5](#stage-5-logging-and-monitoring) | Logging and monitoring | Intermediate |
| [6](#stage-6-security-basics) | Security basics | Intermediate |
| [7](#stage-7-infrastructure-as-code) | Infrastructure as code | Intermediate |

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test project, set a budget alert first, and delete everything at the end of each practice.

## Stage 1: Projects and cost

| Topic | What to learn | Resource |
|---|---|---|
| Overview | What Google Cloud offers, and how it is organized | [Google Cloud overview](https://docs.cloud.google.com/docs/overview) |
| Resource hierarchy | Organization, folders, and projects. Policies and access flow down. | [Resource hierarchy](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy) |
| Locations | Regions, zones, and multi-regions, and why the choice matters for cost, speed, and law | [Geography and regions](https://docs.cloud.google.com/docs/geography-and-regions) |
| APIs | Each service must be turned on in a project before use | [Enable APIs](https://docs.cloud.google.com/apis/docs/getting-started) |
| Tools | The console, Cloud Shell, and the `gcloud` CLI | [Install the gcloud CLI](https://docs.cloud.google.com/sdk/docs/install-sdk), [Cloud Shell](https://docs.cloud.google.com/shell/docs) |
| Billing | Billing accounts, budgets, and alerts. An alert warns you, but does not stop the spending. | [Budgets](https://docs.cloud.google.com/billing/docs/how-to/budgets) |
| Cost visibility | Labels on resources, and exporting billing data to BigQuery | [Labels](https://docs.cloud.google.com/resource-manager/docs/labels-overview), [Billing export](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery) |

**Tutorials:** [Stage 1 tutorials](../knowledge/tutorials/gcp/foundations/README.md#stage-1-projects-and-cost) teach each topic step by step.

**Practice:** create two projects, one for development and one for production, with a label for your team. Set a budget alert on each, and turn on the billing export.

**You are done when** you can find yesterday's cost of each project, and explain what happens when a budget is exceeded.

## Stage 2: Identity and access

| Topic | What to learn | Resource |
|---|---|---|
| IAM | Principals, roles, and policies, and how they are inherited | [IAM overview](https://docs.cloud.google.com/iam/docs/overview) |
| Roles | Basic, predefined, and custom roles. Why Owner and Editor are too broad. | [Roles overview](https://docs.cloud.google.com/iam/docs/roles-overview) |
| Groups | Grant roles to groups, not to people | [Best practices for IAM](https://docs.cloud.google.com/iam/docs/using-iam-securely) |
| Service accounts | Identities for programs, and how a program uses one without a key file | [Service accounts](https://docs.cloud.google.com/iam/docs/service-account-overview) |
| No keys | Avoid service account keys. Use attached service accounts, impersonation, or workload identity federation. | [Best practices for service accounts](https://docs.cloud.google.com/iam/docs/best-practices-service-accounts) |
| Least privilege | Find roles that are granted but not used | [Role recommendations](https://docs.cloud.google.com/policy-intelligence/docs/role-recommendations-overview) |
| Guardrails | Organization policies, such as allowed regions or no service account keys | [Organization Policy](https://docs.cloud.google.com/resource-manager/docs/organization-policy/overview) |

**Tutorials:** [Stage 2 tutorials](../knowledge/tutorials/gcp/foundations/README.md#stage-2-identity-and-access) teach each topic step by step.

**Practice:** create a group that can only view resources, and a service account that can only write objects to one bucket. Use impersonation to act as the service account from your own login, without creating a key.

**You are done when** the service account can write to its bucket but not read another one, and you can explain where each permission comes from.

## Stage 3: Networking

| Topic | What to learn | Resource |
|---|---|---|
| VPC | Global networks, regional subnets, and routes | [VPC overview](https://docs.cloud.google.com/vpc/docs/overview) |
| Firewall | Rules and policies, by network tag or service account | [Firewall rules](https://docs.cloud.google.com/firewall/docs/firewalls) |
| Outbound traffic | Reach the internet from VMs without public IPs | [Cloud NAT](https://docs.cloud.google.com/nat/docs/overview) |
| Google services | Reach Google APIs from private VMs | [Private Google Access](https://docs.cloud.google.com/vpc/docs/private-google-access) |
| Managed services | How services such as Cloud SQL join your network | [Private services access](https://docs.cloud.google.com/vpc/docs/private-services-access), [Private Service Connect](https://docs.cloud.google.com/vpc/docs/private-service-connect) |
| Admin access | Log in to private VMs without a public IP or VPN | [IAP TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding) |
| Shared networks | One network used by many projects | [Shared VPC](https://docs.cloud.google.com/vpc/docs/shared-vpc) |
| Name resolution | Private DNS zones | [Cloud DNS](https://docs.cloud.google.com/dns/docs/overview) |

**Tutorials:** [Stage 3 tutorials](../knowledge/tutorials/gcp/foundations/README.md#stage-3-networking) teach each topic step by step.

**Practice:** build a custom VPC with one private subnet and no default firewall rules. Add Cloud NAT and a firewall rule that allows SSH only through IAP.

**You are done when** a VM without a public IP can install packages and you can log in to it, but it can't be reached from the internet.

## Stage 4: Compute and storage basics

You will not run applications in the role paths, but you need a VM to connect from, a bucket to keep files in, and a way to run small jobs.

| Topic | What to learn | Resource |
|---|---|---|
| VMs | Machine types, disks, images, and attached service accounts | [Compute Engine](https://docs.cloud.google.com/compute/docs/overview) |
| Object storage | Buckets, storage classes, and lifecycle rules | [Cloud Storage](https://docs.cloud.google.com/storage/docs/introduction) |
| Bucket access | Uniform bucket-level access, and why public buckets cause leaks | [Uniform bucket-level access](https://docs.cloud.google.com/storage/docs/uniform-bucket-level-access) |
| Small jobs | Run a container on demand or on a schedule | [Cloud Run](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run), [Cloud Scheduler](https://docs.cloud.google.com/scheduler/docs/overview) |
| Containers | When teams use Kubernetes, and what it changes | [GKE overview](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview) |

**Tutorials:** [Stage 4 tutorials](../knowledge/tutorials/gcp/foundations/README.md#stage-4-compute-and-storage-basics) teach each topic step by step.

**Practice:** in the network from stage 3, create a VM that writes a file to a bucket every hour through its service account. Add a lifecycle rule that deletes files older than seven days. Then do the same as a Cloud Run job on a schedule.

**You are done when** files appear in the bucket from both, no key file exists anywhere, and you can say which one costs less and why.

## Stage 5: Logging and monitoring

| Topic | What to learn | Resource |
|---|---|---|
| Logs | Find, filter, and route logs | [Cloud Logging](https://docs.cloud.google.com/logging/docs/overview), [Logging query language](https://docs.cloud.google.com/logging/docs/view/logging-query-language) |
| Audit logs | Who did what, and when. Admin activity is always on; data access logs must be turned on. | [Cloud Audit Logs](https://docs.cloud.google.com/logging/docs/audit) |
| Log routing | Keep logs longer, or send them to BigQuery | [Routing and storage](https://docs.cloud.google.com/logging/docs/routing/overview) |
| Metrics | Built-in metrics, dashboards, and metrics from logs | [Cloud Monitoring](https://docs.cloud.google.com/monitoring/docs/monitoring-overview) |
| Alerts | Alert policies and notification channels | [Alerting](https://docs.cloud.google.com/monitoring/alerts) |
| Uptime | Check from outside that a service answers | [Uptime checks](https://docs.cloud.google.com/monitoring/uptime-checks) |

**Tutorials:** [Stage 5 tutorials](../knowledge/tutorials/gcp/foundations/README.md#stage-5-logging-and-monitoring) teach each topic step by step.

**Practice:** build a dashboard for the VM from stage 4 with CPU, disk, and network. Add an alert that emails you when CPU stays above 80% for five minutes, and trigger it. Find the audit log entry that shows who created the VM.

**You are done when** the alert reached you, and you can find any change in the project from the last week and say who made it.

## Stage 6: Security basics

| Topic | What to learn | Resource |
|---|---|---|
| Encryption | Data is encrypted at rest by default. What customer-managed keys (CMEK) add. | [Default encryption](https://docs.cloud.google.com/docs/security/encryption/default-encryption), [Cloud KMS](https://docs.cloud.google.com/kms/docs/key-management-service) |
| Secrets | Store passwords and tokens, with versions and access control | [Secret Manager](https://docs.cloud.google.com/secret-manager/docs/overview) |
| Posture | Find misconfigurations, such as public buckets or open firewall rules | [Security Command Center](https://docs.cloud.google.com/security-command-center/docs/security-command-center-overview) |
| Perimeters | Stop data from leaving a set of projects, even with valid credentials | [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/overview) |
| Shared responsibility | What Google secures, and what is still yours | [Shared responsibility](https://docs.cloud.google.com/architecture/framework/security/shared-responsibility-shared-fate) |

**Tutorials:** [Stage 6 tutorials](../knowledge/tutorials/gcp/foundations/README.md#stage-6-security-basics) teach each topic step by step.

**Practice:** store a password in Secret Manager, and read it from the Cloud Run job of stage 4 without putting it in the code or the job settings. Review the findings in Security Command Center for your project, and fix one.

**You are done when** the job reads the secret, only its service account can do so, and you can explain the difference between default encryption and CMEK.

## Stage 7: Infrastructure as code

Everything in stages 1 to 6 was made by hand. In production, it is made from code that others review.

| Topic | What to learn | Resource |
|---|---|---|
| Terraform | Plan, apply, state, and modules | [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials), [Terraform on Google Cloud](https://docs.cloud.google.com/docs/terraform/terraform-overview) |
| Provider | Google resources in Terraform | [Google provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs) |
| State | Keep the state in a bucket, with locking, never in Git | [Store state in Cloud Storage](https://docs.cloud.google.com/docs/terraform/resource-management/store-state) |
| Pipelines | Run `terraform plan` on every change and `apply` after approval | [Cloud Build](https://docs.cloud.google.com/build/docs/overview) |
| Foundations at scale | How large companies set up their organization | [Enterprise foundations blueprint](https://docs.cloud.google.com/architecture/security-foundations) |
| Design review | Check a design for reliability, security, cost, and operations | [Well-Architected Framework](https://docs.cloud.google.com/architecture/framework) |

**Tutorials:** [Stage 7 tutorials](../knowledge/tutorials/gcp/foundations/README.md#stage-7-infrastructure-as-code) teach each topic step by step.

**Practice:** rebuild the network, VM, bucket, and secret from stages 3 to 6 with Terraform, with the state in a bucket. Change one setting through a pull request that shows the plan.

**You are done when** `terraform destroy` followed by `terraform apply` gives you the same result, and nothing was changed by hand.

## Final project

Build a small landing zone for a team, entirely with Terraform, and present it:

- A development and a production project, labeled and with budget alerts
- Groups for viewers, developers, and administrators, with predefined roles
- A private network with NAT and IAP access, and no public IP addresses
- A service account for an application, with a secret it can read, and no keys
- Logs routed to a bucket with a retention of 90 days, a dashboard, and one alert
- A one-page diagram, and a cost estimate for one month

Your mentor then asks for a change without warning, such as "add a third environment" or "the auditors need a year of audit logs". Make it through a pull request. Delete everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: two projects with budgets, and the billing export
- [ ] Stage 2: a group and a service account with least privilege, and no keys
- [ ] Stage 3: a private network reachable only through IAP
- [ ] Stage 4: a VM and a Cloud Run job writing to a bucket
- [ ] Stage 5: a dashboard, a tested alert, and an audit log search
- [ ] Stage 6: a secret read by a job, and one security finding fixed
- [ ] Stage 7: the same resources rebuilt from Terraform
- [ ] Final project: presented, the change made through review, and everything deleted

## Next steps

Choose a role path:

- [Google Cloud for database engineers](gcp-database-engineer.md): run Cloud SQL, AlloyDB, and Spanner
- [Google Cloud for data engineers](gcp-data-engineer.md): build pipelines and a warehouse in BigQuery

Prepare for the [Associate Cloud Engineer](https://cloud.google.com/learn/certification/cloud-engineer) certification. It covers most of this path.

The same stages exist for [AWS](aws-foundations.md) and [Alibaba Cloud](alibaba-cloud-foundations.md).
