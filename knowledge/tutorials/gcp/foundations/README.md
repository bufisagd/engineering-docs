# Google Cloud foundations: tutorials

These tutorials belong to the [Google Cloud foundations learning path](../../../../learning-paths/gcp-foundations.md), and are grouped by its stages. Tutorials in a stage build on each other. Do them in order, unless the stage says otherwise. When you finish a stage, do its practice task in the learning path, and show the result to your mentor.

The [conventions](../README.md#conventions) apply to all Google Cloud tutorials.

## Stage 1: Projects and cost

Level: beginner.

**Before you start:**

- A Google account with access to Google Cloud. A personal [free trial](https://cloud.google.com/free) is enough.
- A computer with a terminal, or the browser-based Cloud Shell

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Set up your Google Cloud tools](set-up-your-tools.md) | Overview, Tools | 30 min | Find your way around the console, and install and configure `gcloud` |
| 2 | [Create projects](create-projects.md) | Resource hierarchy | 20 min | Create a dev and a prod project, and link them to billing |
| 3 | [Turn on APIs](turn-on-apis.md) | APIs | 15 min | Turn APIs on and off, and recognize the error when one is off |
| 4 | [Choose regions and zones](choose-regions-and-zones.md) | Locations | 20 min | Set defaults, and compare regional and multi-region resources |
| 5 | [Set a budget alert](set-a-budget-alert.md) | Billing | 15 min | Create budgets with alerts for both projects |
| 6 | [Track costs with labels](track-costs-with-labels.md) | Cost visibility | 30 min | Label resources, export billing data, and query cost by team |

**When you finish:**

- Keep the two projects. Stage 2 uses them.

## Stage 2: Identity and access

Level: beginner.

**Before you start:**

- The [stage 1 tutorials](#stage-1-projects-and-cost), with the dev and prod projects
- A **second Google account** to test access with, such as a second Gmail address. You grant roles to it and check what it can do.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Grant and remove roles](grant-and-remove-roles.md) | IAM, Roles | 30 min | Read a project's policy, grant a predefined role, and create a custom role |
| 2 | [Grant access to a group](grant-access-to-a-group.md) | Groups | 20 min | Create a group, grant it a role, and manage access by membership |
| 3 | [Create a service account](create-a-service-account.md) | Service accounts | 20 min | Create a service account and give it access to one bucket only |
| 4 | [Use a service account without keys](use-a-service-account-without-keys.md) | No keys | 25 min | Act as a service account through impersonation, with no key file |
| 5 | [Find out why access is allowed or denied](troubleshoot-access.md) | Least privilege | 20 min | Explain access with the Policy Troubleshooter, and read role recommendations |
| 6 | [Look at organization policies](look-at-organization-policies.md) | Guardrails | 20 min | Read the guardrails on a project, and set one if you have an organization |

**When you finish:**

- Keep the two projects, the service account, and the bucket from tutorial 3. Stage 4 uses them.

## Stage 3: Networking

Level: intermediate.

**Before you start:**

- The [stage 2 tutorials](#stage-2-identity-and-access), with the dev and prod projects
- Billing turned on in both projects. A small VM and Cloud NAT run for part of this stage, which costs a few US dollars at most if you clean up.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create a custom VPC](create-a-custom-vpc.md) | VPC | 25 min | Create a network with one subnet, and compare it with the default network |
| 2 | [Write firewall rules](write-firewall-rules.md) | Firewall | 25 min | Allow only the traffic you need, by network tag |
| 3 | [Log in to a private VM through IAP](log-in-through-iap.md) | Admin access | 25 min | Create a VM with no public IP and log in to it over SSH |
| 4 | [Turn on Private Google Access](turn-on-private-google-access.md) | Google services | 15 min | Let a private VM reach Cloud Storage without internet access |
| 5 | [Add Cloud NAT](add-cloud-nat.md) | Outbound traffic | 20 min | Let a private VM install packages, while it stays unreachable from the internet |
| 6 | [Connect managed services privately](connect-managed-services-privately.md) | Managed services | 20 min | Reserve a range for Google services such as Cloud SQL, and connect it to your network |
| 7 | [Create a private DNS zone](create-a-private-dns-zone.md) | Name resolution | 20 min | Give your VM a name that only your network can resolve |
| 8 | [Connect networks across projects](connect-networks-across-projects.md) | Shared networks | 30 min | Peer the dev and prod networks, and learn when to use Shared VPC instead |

**When you finish:**

- Delete the VM `learn-vm` and the prod network, as the last tutorial explains.
- Keep the dev network `learn-vpc`, its firewall rules, Cloud NAT, the private services range, and the DNS zone. Stage 4 and the [database engineer path](../../../../learning-paths/gcp-database-engineer.md) use them.

## Stage 4: Compute and storage basics

Level: beginner.

**Before you start:**

- The [stage 3 tutorials](#stage-3-networking), with the network `learn-vpc`, its firewall rules, and Cloud NAT
- The service account `file-writer` and the buckets `-uploads` and `-private` from [stage 2](#stage-2-identity-and-access)

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create a VM](create-a-vm.md) | VMs | 30 min | Create a private VM that runs as a service account, and writes a file to a bucket every hour |
| 2 | [Store files in Cloud Storage](store-files-in-cloud-storage.md) | Object storage | 25 min | Choose storage classes, and delete old files with a lifecycle rule |
| 3 | [Control bucket access](control-bucket-access.md) | Bucket access | 20 min | Use uniform access and public access prevention, so a bucket can't leak |
| 4 | [Run a scheduled job on Cloud Run](run-a-scheduled-job-on-cloud-run.md) | Small jobs, Containers | 35 min | Run the same task as a container on a schedule, and compare its cost with the VM |

**When you finish:**

- Keep the VM `file-vm`, the buckets, and the Cloud Run job `file-job`. Stages 5 and 6 use them.
- Stop the VM when you are not working on it: `gcloud compute instances stop file-vm --zone=europe-west1-b`.

## Stage 5: Logging and monitoring

Level: intermediate.

**Before you start:**

- The [stage 4 tutorials](#stage-4-compute-and-storage-basics), with the VM `file-vm` running and the Cloud Run job `file-job`
- An email address that can receive alerts

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Search logs](search-logs.md) | Logs | 25 min | Find and filter log entries with the logging query language |
| 2 | [Find who changed what](find-who-changed-what.md) | Audit logs | 25 min | Read admin activity logs, and turn on data access logs for Cloud Storage |
| 3 | [Route logs to a bucket](route-logs-to-a-bucket.md) | Log routing | 25 min | Keep audit logs for a year in a log bucket of your own |
| 4 | [Build a dashboard](build-a-dashboard.md) | Metrics | 35 min | Install the Ops Agent, build a VM dashboard, and create a metric from logs |
| 5 | [Create an alert](create-an-alert.md) | Alerts | 30 min | Get an email when CPU stays above 80%, and trigger it |
| 6 | [Set up an uptime check](set-up-an-uptime-check.md) | Uptime | 25 min | Check from outside Google Cloud that a web service answers |

**When you finish:**

- Keep the VM, the dashboard, the alert policy, the log bucket, and the sink. Stage 7 rebuilds some of them with Terraform.
- Turn off the data access logs for Cloud Storage if you no longer need them, as tutorial 2 explains.

## Stage 6: Security basics

Level: intermediate.

**Before you start:**

- The [stage 4 tutorials](#stage-4-compute-and-storage-basics), with the Cloud Run job `file-job` and the service account `file-writer`
- The [stage 5 tutorials](#stage-5-logging-and-monitoring), for audit logs

Tutorials 3 and 4 have parts that need an **organization**, which personal Gmail accounts don't have. Those parts are marked; the rest works without one.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Encrypt with your own key](encrypt-with-your-own-key.md) | Encryption | 30 min | Create a Cloud KMS key and use it as the default key of a bucket |
| 2 | [Store a secret](store-a-secret.md) | Secrets | 30 min | Keep a password in Secret Manager, and read it from the Cloud Run job |
| 3 | [Review security findings](review-security-findings.md) | Posture, Shared responsibility | 30 min | Check a project for common misconfigurations, and fix one |
| 4 | [Try VPC Service Controls](try-vpc-service-controls.md) | Perimeters | 25 min | Learn how a perimeter stops data from leaving, and test one in dry-run mode |

**When you finish:**

- Keep the secret `db-password` and the key ring. Stage 7 uses the secret. Key rings and keys can't be deleted, only their key versions.

## Stage 7: Infrastructure as code

Level: intermediate. Do them in order: each one adds to the same Terraform folder, `~/learn-terraform`.

**Before you start:**

- The [stage 3 tutorials](#stage-3-networking), with the network `learn-vpc`, which tutorial 4 imports
- Git installed, and basic Git knowledge, for the last tutorial

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Write your first Terraform](write-your-first-terraform.md) | Terraform, Provider | 30 min | Install Terraform, and create, change, and destroy a bucket from code |
| 2 | [Store Terraform state in a bucket](store-terraform-state-in-a-bucket.md) | State | 20 min | Move the state to Cloud Storage, with locking and versions |
| 3 | [Use modules and variables](use-modules-and-variables.md) | Terraform | 35 min | Write a network module, and use it with variables and outputs |
| 4 | [Import existing resources](import-existing-resources.md) | Terraform | 30 min | Bring a network made by hand under Terraform, and detect drift |
| 5 | [Run Terraform in Cloud Build](run-terraform-in-cloud-build.md) | Pipelines, Foundations at scale, Design review | 35 min | Run `plan` in a pipeline as a service account, and learn the review flow |

**When you finish:**

- Keep the state bucket. Destroy the resources the tutorials created, as tutorial 5 explains; `learn-vpc` stays, because tutorial 4 hands it back.
- You have finished the foundations path. Continue with the [database engineer](../database-engineer/README.md#stage-1-your-first-managed-database) or [data engineer](../data-engineer/README.md#stage-1-storage-and-the-data-lake) tutorials.
