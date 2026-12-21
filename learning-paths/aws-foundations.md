---
description: The shared starting point for working on AWS: accounts, access, networks, observability, security, and infrastructure as code.
owner: Claude
status: draft
level: beginner
topics: [aws]
last_reviewed:
---

# AWS foundations learning path

This path teaches the parts of Amazon Web Services (AWS) that every engineer uses, whatever they build: how accounts are organized, who can do what, how networks connect things, how to see what is happening, and how to create it all from code.

It is the first path in the AWS series. The role paths build on it and don't repeat it:

```mermaid
flowchart LR
    F[AWS foundations] --> DB[Database engineer]
    F --> DE[Data engineer]
    DE --> DA[Data architect]
    DB -.-> DA
```

## Who this is for

Engineers who are new to AWS: database engineers, data engineers, developers, and operators.

## Prerequisites

- Comfort with the Linux command line: stages 1 and 2 of the [PostgreSQL DBA learning path](postgresql-dba.md) cover enough
- Basic networking: IP addresses, subnets, ports, and DNS
- An AWS account for testing. The [Free Tier](https://aws.amazon.com/free/) covers much of this path.
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Organize accounts for a team, and control what they cost
- Grant access through roles with the least privilege needed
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

> **Cloud resources cost money while they exist, even when nobody uses them.** Use a test account, set a budget alert first, and delete everything at the end of each practice. NAT gateways and idle load balancers are common surprises on the bill.

## Stage 1: Accounts and cost

On AWS, the **account** is the main boundary for access, cost, and limits. Large companies use many accounts, grouped in an organization.

| Topic | What to learn | Resource |
|---|---|---|
| Overview | What AWS offers, and how it is organized | [What is AWS?](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html) |
| Organizations | The management account, organizational units (OUs), and member accounts | [AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) |
| Locations | Regions and Availability Zones, and why the choice matters for cost, speed, and law | [Regions and zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html) |
| Root user | Protect it with MFA, and never use it for daily work | [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html) |
| Tools | The console, CloudShell, and the `aws` CLI | [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html), [CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) |
| Budgets | Budgets and alerts. An alert warns you, but does not stop the spending. | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| Cost visibility | Cost Explorer, cost allocation tags, and detailed exports | [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html), [Cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) |

**Practice:** create an organization with two member accounts, one for development and one for production. Turn on MFA for the root user, tag resources with your team, and set a budget alert on each account.

**You are done when** you can find yesterday's cost of each account by tag, and explain what happens when a budget is exceeded.

## Stage 2: Identity and access

| Topic | What to learn | Resource |
|---|---|---|
| IAM | Users, groups, roles, and policies, and how a request is evaluated | [What is IAM?](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html), [Policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) |
| People | Sign in through IAM Identity Center with short-lived credentials, not IAM users | [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html) |
| Programs | Roles for EC2, Lambda, and other services, so no access keys are needed | [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) |
| No keys | Avoid long-lived access keys | [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Least privilege | Find unused access and public resources | [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) |
| Guardrails | Service control policies (SCPs), such as allowed regions | [SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) |

**Practice:** set up IAM Identity Center with a read-only permission set. Create a role that can only write objects to one S3 bucket, and assume it from your own login, without creating an access key.

**You are done when** the role can write to its bucket but not read another one, and you can explain which policy allows each action.

## Stage 3: Networking

| Topic | What to learn | Resource |
|---|---|---|
| VPC | Regional networks, subnets in each Availability Zone, and route tables | [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| Firewall | Security groups for instances, and network ACLs for subnets | [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) |
| Outbound traffic | Reach the internet from private subnets | [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) |
| AWS services | Reach S3 and other services without the internet | [VPC endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html) |
| Admin access | Log in to private instances without SSH keys, bastions, or open ports | [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| Shared networks | Connect many VPCs and accounts | [Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html), [VPC sharing](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html) |
| Name resolution | Private DNS zones | [Route 53 private hosted zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-private.html) |

**Practice:** build a VPC with private subnets in two Availability Zones. Add a NAT gateway, an S3 gateway endpoint, and a security group that allows no inbound traffic.

**You are done when** an instance without a public IP can install packages and you can log in to it through Session Manager, but it can't be reached from the internet.

## Stage 4: Compute and storage basics

You will not run applications in the role paths, but you need an instance to connect from, a bucket to keep files in, and a way to run small jobs.

| Topic | What to learn | Resource |
|---|---|---|
| Instances | Instance types, EBS volumes, AMIs, and instance profiles | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) |
| Object storage | Buckets, storage classes, and lifecycle rules | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html), [Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| Bucket access | Block Public Access, and why public buckets cause leaks | [Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Small jobs | Run code on demand or on a schedule | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html), [EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html) |
| Containers | When teams use ECS or Kubernetes, and what it changes | [Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html), [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) |

**Practice:** in the network from stage 3, create an instance that writes a file to a bucket every hour through its instance profile. Add a lifecycle rule that deletes files older than seven days. Then do the same with a Lambda function on a schedule.

**You are done when** files appear in the bucket from both, no access key exists anywhere, and you can say which one costs less and why.

## Stage 5: Logging and monitoring

| Topic | What to learn | Resource |
|---|---|---|
| Logs | Log groups, retention, and searching with Logs Insights | [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html), [Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html) |
| Audit | Who did what, and when. Create a trail to keep it longer than 90 days. | [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| Metrics | Built-in metrics, dashboards, and metrics from logs | [CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| Alerts | Alarms and notifications | [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html), [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Configuration history | Record how resources change, and check them against rules | [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) |

**Practice:** build a dashboard for the instance from stage 4 with CPU, disk, and network. Add an alarm that emails you when CPU stays above 80% for five minutes, and trigger it. Find the CloudTrail event that shows who created the instance.

**You are done when** the alarm reached you, and you can find any change in the account from the last week and say who made it.

## Stage 6: Security basics

| Topic | What to learn | Resource |
|---|---|---|
| Encryption | AWS managed keys compared with customer managed keys, and key policies | [AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |
| Secrets | Store passwords and tokens, and rotate them | [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) |
| Posture | Find misconfigurations against a standard | [AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) |
| Threats | Detect unusual activity in accounts and workloads | [Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) |
| Data perimeter | Allow access only from trusted identities, resources, and networks | [Data perimeters on AWS](https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/building-a-data-perimeter-on-aws.html) |
| Shared responsibility | What AWS secures, and what is still yours | [Shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) |

**Practice:** store a password in Secrets Manager, and read it from the Lambda function of stage 4 without putting it in the code or the function settings. Turn on Security Hub for your account, and fix one finding.

**You are done when** the function reads the secret, only its role can do so, and you can explain the difference between an AWS managed key and a customer managed key.

## Stage 7: Infrastructure as code

Everything in stages 1 to 6 was made by hand. In production, it is made from code that others review.

| Topic | What to learn | Resource |
|---|---|---|
| Terraform | Plan, apply, state, and modules | [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) |
| Provider | AWS resources in Terraform | [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) |
| State | Keep the state in S3, with locking, never in Git | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) |
| AWS's own tools | CloudFormation and the CDK, and when teams choose them | [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html), [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html) |
| Pipelines | Run `terraform plan` on every change and `apply` after approval | [CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html) |
| Foundations at scale | How large companies set up their organization | [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html), [Multi-account strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) |
| Design review | Check a design for reliability, security, cost, and operations | [Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

**Practice:** rebuild the network, instance, bucket, and secret from stages 3 to 6 with Terraform, with the state in S3. Change one setting through a pull request that shows the plan.

**You are done when** `terraform destroy` followed by `terraform apply` gives you the same result, and nothing was changed by hand.

## Final project

Build a small landing zone for a team, entirely with Terraform, and present it:

- A development and a production account in one organization, tagged and with budget alerts
- Sign-in through IAM Identity Center, with read-only, developer, and administrator permission sets
- A private network with NAT and Session Manager access, and no public IP addresses
- A role for an application, with a secret it can read, and no access keys
- An organization trail in a bucket with a retention of 90 days, a dashboard, and one alarm
- A one-page diagram, and a cost estimate for one month

Your mentor then asks for a change without warning, such as "add a third environment" or "the auditors need a year of audit logs". Make it through a pull request. Delete everything afterwards.

## Evidence of completion

Keep your work in a Git repository, **without passwords, keys, or account numbers**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: two accounts with budgets, and MFA on the root user
- [ ] Stage 2: Identity Center sign-in, and a role with least privilege, without access keys
- [ ] Stage 3: a private network reachable only through Session Manager
- [ ] Stage 4: an instance and a Lambda function writing to a bucket
- [ ] Stage 5: a dashboard, a tested alarm, and a CloudTrail search
- [ ] Stage 6: a secret read by a function, and one security finding fixed
- [ ] Stage 7: the same resources rebuilt from Terraform
- [ ] Final project: presented, the change made through review, and everything deleted

## Next steps

Choose a role path:

- [AWS for database engineers](aws-database-engineer.md): run RDS, Aurora, and DynamoDB
- [AWS for data engineers](aws-data-engineer.md): build pipelines on S3, Glue, and Redshift

Prepare for the [AWS Certified Solutions Architect – Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/) certification. It covers most of this path. Free courses are on [AWS Skill Builder](https://skillbuilder.aws/).

The same stages exist for [Google Cloud](gcp-foundations.md) and [Alibaba Cloud](alibaba-cloud-foundations.md).
