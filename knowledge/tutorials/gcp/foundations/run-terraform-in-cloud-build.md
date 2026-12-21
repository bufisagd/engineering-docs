---
description: Run terraform plan in Cloud Build as a dedicated service account, learn the pull request review flow for infrastructure changes, and see how large companies set up Google Cloud.
owner: Claude
status: draft
level: intermediate
topics: [gcp, automation, architecture]
last_reviewed:
---

# Run Terraform in Cloud Build

On a team, no one runs `terraform apply` from a laptop. A pipeline runs `plan` on every proposed change, people review the plan, and the pipeline applies it after approval. In this tutorial you run Terraform in **Cloud Build** as its own service account.

> **Status: draft.** Based on the Google Cloud documentation and the Terraform documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A service account, `terraform-runner`, that runs Terraform in the pipeline
- A `cloudbuild.yaml` that runs `init`, `plan`, and `show`, and its output in Cloud Build
- An understanding of the plan-on-pull-request, apply-on-merge flow
- The resources from this stage destroyed

Allow about 35 minutes.

## Prerequisites

- [Import existing resources](import-existing-resources.md)

Cloud Build has a free allotment of build minutes each month. A Terraform plan takes about a minute.

## Step 1: Create the runner service account

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable cloudbuild.googleapis.com

gcloud iam service-accounts create terraform-runner --display-name="Runs Terraform in Cloud Build"
export RUNNER=terraform-runner@$DEV_PROJECT.iam.gserviceaccount.com

gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$RUNNER --role=roles/editor
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-tfstate \
  --member=serviceAccount:$RUNNER --role=roles/storage.objectAdmin
```

Editor is broad. It is used here to keep the tutorial short. In real work, grant the runner only the roles its configuration needs, such as Compute Network Admin, and make the runner the **only** identity with those rights, so all changes go through the pipeline.

## Step 2: Write the build file

In `~/learn-terraform`, create `cloudbuild.yaml`:

```yaml
steps:
  - id: init
    name: hashicorp/terraform:1.17
    args: ["init", "-input=false"]
  - id: plan
    name: hashicorp/terraform:1.17
    args: ["plan", "-input=false", "-out=tfplan"]
  - id: show
    name: hashicorp/terraform:1.17
    args: ["show", "-no-color", "tfplan"]
options:
  logging: CLOUD_LOGGING_ONLY
```

Each step runs in the official Terraform container. Steps share the `/workspace` folder, so `plan` sees what `init` downloaded. `CLOUD_LOGGING_ONLY` is needed when a build runs as your own service account.

Create `.gcloudignore`, so local plugins and state aren't uploaded:

```text
.terraform/
*.tfstate
*.tfstate.*
tfplan
.git/
```

## Step 3: Run the pipeline

```bash
cd ~/learn-terraform
gcloud builds submit \
  --region=europe-west1 \
  --config=cloudbuild.yaml \
  --service-account=projects/$DEV_PROJECT/serviceAccounts/$RUNNER \
  .
```

`gcloud` uploads the folder and streams the logs. The `show` step prints the plan: `No changes`, because your laptop and the pipeline share the state in the bucket.

Inside Cloud Build, Terraform authenticates as `terraform-runner` through the metadata server. No key file.

## Step 4: Learn the review flow

With the code in a Git repository connected to Cloud Build, a team uses two **triggers**:

| Trigger | Runs | On |
|---|---|---|
| Plan | `init`, `plan`, `show` | Every pull request. The plan is shown to reviewers. |
| Apply | `init`, `apply` | Every merge to `main`, after the plan was approved |

Set **Require approval** on the apply trigger, so a person must approve each run in the console. To connect a GitHub repository, open **Cloud Build > Repositories**, create a connection, and link your repository; then create the triggers in **Cloud Build > Triggers**.

The practice task asks you to change one setting this way.

## Step 5: Clean up the stage

Destroy what this stage created. `learn-vpc` is safe, because you released it in the last tutorial:

```bash
terraform plan -destroy
terraform destroy
```

Read the plan first: it should list only the demo bucket and the `tf-vpc` resources. Keep the state bucket and `terraform-runner` for the practice task.

## Foundations at scale

Large companies don't set up projects one by one. Google's **enterprise foundations blueprint** is a set of Terraform configurations that builds a whole organization: folders for environments, Shared VPC networks, central logging, organization policies, and pipelines like this one. Read its overview to see how the pieces of this path fit together at scale.

Before a design goes live, review it against the **Well-Architected Framework**: operational excellence, security, reliability, cost, and performance. The data architect path does this in depth.

## What you learned

- A pipeline runs Terraform as a dedicated service account, with the state in a shared bucket.
- Plan on every pull request, apply after merge and approval, and change nothing by hand.
- The enterprise foundations blueprint shows the same ideas for a whole organization.

## Exercise

Write `cloudbuild-apply.yaml` that runs `init` and `apply -input=false -auto-approve`. Explain why `-auto-approve` is acceptable in the pipeline, but not on a laptop.

## Next steps

- You have finished the foundations tutorials. Continue with the [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md) or [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md) path.
- All tutorials for this stage: [Stage 7: Infrastructure as code](README.md#stage-7-infrastructure-as-code)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-7-infrastructure-as-code), stage 7

## Sources

- [Managing infrastructure as code with Terraform, Cloud Build, and GitOps](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code)
- [Configure user-specified service accounts](https://docs.cloud.google.com/build/docs/securing-builds/configure-user-specified-service-accounts)
- [Gate builds on approval](https://docs.cloud.google.com/build/docs/securing-builds/gate-builds-on-approval)
- [Enterprise foundations blueprint](https://docs.cloud.google.com/architecture/security-foundations)
- [Well-Architected Framework](https://docs.cloud.google.com/architecture/framework)
