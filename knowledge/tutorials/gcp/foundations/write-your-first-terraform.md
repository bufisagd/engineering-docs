---
description: Install Terraform, connect it to Google Cloud with Application Default Credentials, and create, change, and destroy a Cloud Storage bucket from code.
owner: Claude
status: draft
level: intermediate
topics: [gcp, automation]
last_reviewed:
---

# Write your first Terraform

Everything so far was made with commands that leave no record of what the result should be. **Terraform** describes the result in files. It compares them with what exists, shows you the difference, and makes the change. In this tutorial you manage one bucket with it.

> **Status: draft.** Based on the Google Cloud documentation and the Terraform documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Terraform installed, and a folder, `~/learn-terraform`, with your first configuration
- A bucket, `gs://$DEV_PROJECT-tf-demo`, that you created, changed, and destroyed with Terraform

Allow about 30 minutes.

## Prerequisites

- The [stage 6 tutorials](README.md#stage-6-security-basics)

Terraform is free. The bucket is empty.

## Step 1: Install Terraform

On Debian or Ubuntu:

```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install -y terraform
terraform version
```

On macOS: `brew tap hashicorp/tap && brew install hashicorp/tap/terraform`. Cloud Shell has Terraform already. This stage expects version 1.9 or later.

## Step 2: Give Terraform your credentials

Terraform uses **Application Default Credentials** (ADC), like other Google client libraries:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud auth application-default login
gcloud auth application-default set-quota-project $DEV_PROJECT
```

If you did this in stage 1, it is already done.

## Step 3: Write the configuration

```bash
mkdir -p ~/learn-terraform && cd ~/learn-terraform
```

Create `main.tf`. Replace the project ID with yours:

```hcl
terraform {
  required_version = ">= 1.9"
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 8.0"
    }
  }
}

provider "google" {
  project = "jdoe-learn-dev-4821"
  region  = "europe-west1"
}

resource "google_storage_bucket" "demo" {
  name                        = "jdoe-learn-dev-4821-tf-demo"
  location                    = "EUROPE-WEST1"
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"

  labels = {
    managed-by = "terraform"
  }
}
```

- The `terraform` block pins the Terraform and **provider** versions. The Google provider is the plugin that talks to Google Cloud APIs.
- A `resource` block has a type (`google_storage_bucket`), a local name (`demo`), and arguments.

## Step 4: Init, plan, apply

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

- `init` downloads the provider into `.terraform/`.
- `fmt` formats your files; `validate` checks them.
- `plan` shows what would change: `1 to add, 0 to change, 0 to destroy`.

Read the plan, then apply it:

```bash
terraform apply
```

Type `yes`. Check the bucket:

```bash
gcloud storage buckets describe gs://$DEV_PROJECT-tf-demo --format="yaml(labels,public_access_prevention)"
```

## Step 5: Look at the state

Terraform wrote `terraform.tfstate`. It maps `google_storage_bucket.demo` to the real bucket.

```bash
terraform state list
terraform state show google_storage_bucket.demo
```

The state can contain secrets, such as passwords set on resources. Never put it in Git. The next tutorial moves it to a bucket.

## Step 6: Change and destroy

Add a label, `team = "data"`, to `labels` in `main.tf`, and run:

```bash
terraform plan
```

The plan shows `~ update in-place` and the one changed label. Apply it with `terraform apply`.

Now change the bucket by hand and see Terraform notice:

```bash
gcloud storage buckets update gs://$DEV_PROJECT-tf-demo --update-labels=team=finance
terraform plan
```

The plan wants to set `team` back to `data`. The files are the truth; hand changes get undone. Apply it.

Finally, remove the bucket:

```bash
terraform destroy
```

## What you learned

- Terraform compares your files with real resources, and `plan` shows the difference before anything changes.
- The provider talks to Google Cloud with your Application Default Credentials.
- The state maps your code to real resources. Hand changes show up as differences.

## Exercise

Create the bucket again, and add a lifecycle rule that deletes objects older than seven days, with a `lifecycle_rule` block. Find the block's syntax in the provider documentation for `google_storage_bucket`. Keep the bucket for the next tutorial.

## Next steps

- Next tutorial: [Store Terraform state in a bucket](store-terraform-state-in-a-bucket.md)
- All tutorials for this stage: [Stage 7: Infrastructure as code](README.md#stage-7-infrastructure-as-code)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-7-infrastructure-as-code), stage 7

## Sources

- [Terraform on Google Cloud](https://docs.cloud.google.com/docs/terraform/terraform-overview)
- [Install Terraform](https://developer.hashicorp.com/terraform/install)
- [Google provider documentation](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [google_storage_bucket](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/storage_bucket)
