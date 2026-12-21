---
description: The shared starting point for working on Alibaba Cloud: accounts, access, networks, observability, security, and infrastructure as code.
owner: Claude
status: draft
level: beginner
topics: [alibaba-cloud]
last_reviewed:
---

# Alibaba Cloud foundations learning path

This path teaches the parts of Alibaba Cloud that every engineer uses, whatever they build: how accounts are organized, who can do what, how networks connect things, how to see what is happening, and how to create it all from code.

It is the first path in the Alibaba Cloud series. The role paths build on it and don't repeat it:

```mermaid
flowchart LR
    F[Alibaba Cloud foundations] --> DB[Database engineer]
    F --> DE[Data engineer]
    DE --> DA[Data architect]
    DB -.-> DA
```

## Who this is for

Engineers who are new to Alibaba Cloud: database engineers, data engineers, developers, and operators.

## Prerequisites

- Comfort with the Linux command line: stages 1 and 2 of the [PostgreSQL DBA learning path](postgresql-dba.md) cover enough
- Basic networking: IP addresses, subnets, ports, and DNS
- An Alibaba Cloud account for testing, with real-name verification done if your region requires it
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Organize accounts for a team, and control what they cost
- Grant access through RAM users and roles with the least privilege needed
- Build a private network where services talk without public IP addresses
- Find logs, build dashboards, and get alerted when something is wrong
- Store secrets safely, and explain how data is encrypted
- Create and change all of this with Terraform, through review

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-accounts-and-cost) | Accounts and cost | Beginner |
| [2](#stage-2-identity-and-access) | Identity and access | Beginner |
| [3](#stage-3-networking) | Networking | Intermediate |
| [4](#stage-4-compute-and-storage-basics) | Compute and storage basics | Beginner |
| [5](#stage-5-logging-and-monitoring) | Logging and monitoring | Intermediate |
| [6](#stage-6-security-basics) | Security basics | Intermediate |
| [7](#stage-7-infrastructure-as-code) | Infrastructure as code | Intermediate |

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test account, set a budget alert first, and delete everything at the end of each practice. Pay-as-you-go resources are billed by the hour, and subscription resources are paid in advance: choose pay-as-you-go for practice.

## Stage 1: Accounts and cost

On Alibaba Cloud, the **account** is the main boundary for billing and access. Large companies group many accounts with Resource Directory, and group resources inside an account with resource groups.

| Topic | What to learn | Resource |
|---|---|---|
| Overview | What Alibaba Cloud offers, and how it is organized | [Alibaba Cloud documentation](https://www.alibabacloud.com/help/en/) |
| Resource Directory | The management account, folders, and member accounts | [Resource Directory](https://www.alibabacloud.com/help/en/resource-management/resource-directory/) |
| Resource groups | Group resources inside one account by project or team | [Resource groups](https://www.alibabacloud.com/help/en/resource-management/resource-group/) |
| Locations | Regions and zones, and why the choice matters for cost, speed, and law. Regions in the Chinese mainland have their own rules. | [Regions and zones](https://www.alibabacloud.com/help/en/ecs/user-guide/regions-and-zones) |
| Tools | The console, Cloud Shell, and the `aliyun` CLI | [Alibaba Cloud CLI](https://www.alibabacloud.com/help/en/cli/), [Cloud Shell](https://www.alibabacloud.com/help/en/cloud-shell/) |
| Budgets | Budgets and alerts. Figures can arrive late, so also check the bill yourself. | [Manage budgets](https://www.alibabacloud.com/help/en/user-center/how-to-manage-a-budget) |
| Cost visibility | Tags on resources, and cost allocation by tag | [Tags](https://www.alibabacloud.com/help/en/resource-management/tag/) |

**Practice:** set up Resource Directory with two member accounts, one for development and one for production. Tag resources with your team, and set a budget alert on each account.

**You are done when** you can find yesterday's cost of each account by tag, and explain what happens when a budget is exceeded.

## Stage 2: Identity and access

| Topic | What to learn | Resource |
|---|---|---|
| RAM | Users, groups, roles, and policies, and how a request is evaluated. Don't use the Alibaba Cloud account itself for daily work. | [What is RAM?](https://www.alibabacloud.com/help/en/ram/product-overview/what-is-ram) |
| People | Sign in once for many accounts, with short-lived credentials | [CloudSSO](https://www.alibabacloud.com/help/en/cloudsso/) |
| Programs | RAM roles for ECS instances and services, so no AccessKey pair is needed | [Instance RAM roles](https://www.alibabacloud.com/help/en/ecs/user-guide/attach-an-instance-ram-role-to-an-ecs-instance) |
| No keys | Avoid long-lived AccessKey pairs, and use STS tokens instead | [Security Token Service](https://www.alibabacloud.com/help/en/ram/product-overview/what-is-sts) |
| Least privilege | Write custom policies, and review unused permissions | [Policy elements](https://www.alibabacloud.com/help/en/ram/user-guide/policy-elements) |
| Guardrails | Control policies in Resource Directory, such as allowed regions | [Control policies in Resource Directory](https://www.alibabacloud.com/help/en/resource-management/resource-directory/) |

**Practice:** set up CloudSSO with a read-only access configuration. Create a RAM role that can only write objects to one OSS bucket, and assume it from your own login, without creating an AccessKey pair.

**You are done when** the role can write to its bucket but not read another one, and you can explain which policy allows each action.

## Stage 3: Networking

| Topic | What to learn | Resource |
|---|---|---|
| VPC | Regional networks, vSwitches in each zone, and route tables | [What is a VPC?](https://www.alibabacloud.com/help/en/vpc/what-is-vpc) |
| Firewall | Security groups for instances, and network ACLs for vSwitches | [Security groups](https://www.alibabacloud.com/help/en/ecs/user-guide/overview-44) |
| Outbound traffic | Reach the internet from private vSwitches | [NAT Gateway](https://www.alibabacloud.com/help/en/nat-gateway/) |
| Cloud services | Reach services privately, without the internet | [PrivateLink](https://www.alibabacloud.com/help/en/privatelink/) |
| Admin access | Log in to private instances without public IPs or open ports | [Session Manager](https://www.alibabacloud.com/help/en/ecs/user-guide/session-manager) |
| Shared networks | Connect many VPCs, accounts, and regions | [Cloud Enterprise Network](https://www.alibabacloud.com/help/en/cen/) |
| Name resolution | Private DNS zones | [PrivateZone](https://www.alibabacloud.com/help/en/dns/privatezone/) |

**Practice:** build a VPC with vSwitches in two zones. Add a NAT gateway and a security group that allows no inbound traffic.

**You are done when** an instance without a public IP can install packages and you can log in to it through Session Manager, but it can't be reached from the internet.

## Stage 4: Compute and storage basics

You will not run applications in the role paths, but you need an instance to connect from, a bucket to keep files in, and a way to run small jobs.

| Topic | What to learn | Resource |
|---|---|---|
| Instances | Instance types, disks, images, and instance RAM roles | [Elastic Compute Service](https://www.alibabacloud.com/help/en/ecs/) |
| Object storage | Buckets, storage classes, and lifecycle rules | [Object Storage Service](https://www.alibabacloud.com/help/en/oss/), [Lifecycle rules](https://www.alibabacloud.com/help/en/oss/user-guide/overview-54) |
| Bucket access | Block public access, and why public buckets cause leaks | [Block public access](https://www.alibabacloud.com/help/en/oss/user-guide/block-public-access) |
| Small jobs | Run code on demand or on a schedule | [Function Compute](https://www.alibabacloud.com/help/en/functioncompute/) |
| Containers | When teams use Kubernetes, and what it changes | [Container Service for Kubernetes](https://www.alibabacloud.com/help/en/ack/) |

**Practice:** in the network from stage 3, create an instance that writes a file to an OSS bucket every hour through its instance RAM role. Add a lifecycle rule that deletes files older than seven days. Then do the same with a function on a timer.

**You are done when** files appear in the bucket from both, no AccessKey pair exists anywhere, and you can say which one costs less and why.

## Stage 5: Logging and monitoring

| Topic | What to learn | Resource |
|---|---|---|
| Logs | Projects, Logstores, retention, and queries | [Simple Log Service](https://www.alibabacloud.com/help/en/sls/) |
| Audit | Who did what, and when. Create a trail to keep it longer than 90 days. | [ActionTrail](https://www.alibabacloud.com/help/en/actiontrail/) |
| Metrics and alerts | Built-in metrics, dashboards, and alert rules | [CloudMonitor](https://www.alibabacloud.com/help/en/cms/) |
| Configuration history | Record how resources change, and check them against rules | [Cloud Config](https://www.alibabacloud.com/help/en/cloud-config/) |

**Practice:** build a dashboard for the instance from stage 4 with CPU, disk, and network. Add an alert rule that notifies you when CPU stays above 80% for five minutes, and trigger it. Find the ActionTrail event that shows who created the instance.

**You are done when** the alert reached you, and you can find any change in the account from the last week and say who made it.

## Stage 6: Security basics

| Topic | What to learn | Resource |
|---|---|---|
| Encryption | Service keys compared with your own keys in KMS | [Key Management Service](https://www.alibabacloud.com/help/en/kms/) |
| Secrets | Store passwords and tokens in KMS, and rotate them | [Secrets Manager](https://www.alibabacloud.com/help/en/kms/key-management-service/user-guide/secrets) |
| Posture and threats | Find misconfigurations and unusual activity | [Security Center](https://www.alibabacloud.com/help/en/security-center/) |
| Sensitive data | Find and classify sensitive data in storage and databases | [Data Security Center](https://www.alibabacloud.com/help/en/dsc/) |
| Shared responsibility | What Alibaba Cloud secures, and what is still yours | [Alibaba Cloud Trust Center](https://www.alibabacloud.com/en/trust-center) |

**Practice:** store a password in KMS Secrets Manager, and read it from the function of stage 4 without putting it in the code or the function settings. Review the findings in Security Center for your account, and fix one.

**You are done when** the function reads the secret, only its role can do so, and you can explain the difference between a service key and your own key.

## Stage 7: Infrastructure as code

Everything in stages 1 to 6 was made by hand. In production, it is made from code that others review.

| Topic | What to learn | Resource |
|---|---|---|
| Terraform | Plan, apply, state, and modules | [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials), [Terraform on Alibaba Cloud](https://www.alibabacloud.com/help/en/terraform/) |
| Provider | Alibaba Cloud resources in Terraform | [Alibaba Cloud provider](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs) |
| State | Keep the state in OSS, with locking in Tablestore, never in Git | [OSS backend](https://developer.hashicorp.com/terraform/language/backend/oss) |
| Alibaba Cloud's own tool | Resource Orchestration Service, and when teams choose it | [ROS](https://www.alibabacloud.com/help/en/ros/) |
| Foundations at scale | How large companies set up their accounts | [Cloud Governance Center](https://www.alibabacloud.com/help/en/cloud-governance-center/) |
| Design review | Check a design for reliability, security, cost, and operations | [Well-Architected Framework](https://www.alibabacloud.com/help/en/well-architected/) |

**Practice:** rebuild the network, instance, bucket, and secret from stages 3 to 6 with Terraform, with the state in OSS. Change one setting through a pull request that shows the plan.

**You are done when** `terraform destroy` followed by `terraform apply` gives you the same result, and nothing was changed by hand.

## Final project

Build a small landing zone for a team, entirely with Terraform, and present it:

- A development and a production account in Resource Directory, tagged and with budget alerts
- Sign-in through CloudSSO, with read-only, developer, and administrator access
- A private network with NAT and Session Manager access, and no public IP addresses
- A RAM role for an application, with a secret it can read, and no AccessKey pairs
- A trail delivered to Simple Log Service with a retention of 90 days, a dashboard, and one alert
- A one-page diagram, and a cost estimate for one month

Your mentor then asks for a change without warning, such as "add a third environment" or "the auditors need a year of audit logs". Make it through a pull request. Delete everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: two accounts with budgets, and costs found by tag
- [ ] Stage 2: CloudSSO sign-in, and a role with least privilege, without AccessKey pairs
- [ ] Stage 3: a private network reachable only through Session Manager
- [ ] Stage 4: an instance and a function writing to a bucket
- [ ] Stage 5: a dashboard, a tested alert, and an ActionTrail search
- [ ] Stage 6: a secret read by a function, and one security finding fixed
- [ ] Stage 7: the same resources rebuilt from Terraform
- [ ] Final project: presented, the change made through review, and everything deleted

## Next steps

Choose a role path:

- [Alibaba Cloud for database engineers](alibaba-cloud-database-engineer.md): run ApsaraDB RDS and PolarDB
- [Alibaba Cloud for data engineers](alibaba-cloud-data-engineer.md): build pipelines on MaxCompute and DataWorks

Prepare for an associate-level cloud computing certification from [Alibaba Cloud Academy](https://edu.alibabacloud.com/certification).

The same stages exist for [Google Cloud](gcp-foundations.md) and [AWS](aws-foundations.md).
