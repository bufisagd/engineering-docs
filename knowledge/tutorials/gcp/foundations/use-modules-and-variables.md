---
description: Use Terraform variables, outputs, and a local module to build a Google Cloud VPC network with a subnet and an IAP firewall rule, and learn when to use registry modules.
owner: Claude
status: draft
level: intermediate
topics: [gcp, automation]
last_reviewed:
---

# Use modules and variables

Writing every value into `main.tf` doesn't scale. **Variables** let one configuration work for dev and prod. **Modules** package a group of resources, such as a network, so you write it once and use it many times. In this tutorial you build the stage 3 network as a module.

> **Status: draft.** Based on the Google Cloud documentation and the Terraform documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Variables for the project and region, set in `terraform.tfvars`
- A module, `modules/network`, that creates a VPC, a subnet, and an IAP SSH rule
- A network, `tf-vpc`, with the range `10.30.0.0/24`, made from that module, and its outputs

Allow about 35 minutes.

## Prerequisites

- [Store Terraform state in a bucket](store-terraform-state-in-a-bucket.md)

The network is free.

## Step 1: Add variables

Create `variables.tf` in `~/learn-terraform`:

```hcl
variable "project_id" {
  description = "The project to create resources in"
  type        = string
}

variable "region" {
  description = "The default region"
  type        = string
  default     = "europe-west1"
}
```

Create `terraform.tfvars` with your values:

```hcl
project_id = "jdoe-learn-dev-4821"
```

Change the `provider` block in `main.tf` to use them:

```hcl
provider "google" {
  project = var.project_id
  region  = var.region
}
```

Also change the demo bucket's name to `"${var.project_id}-tf-demo"`. Run `terraform plan`: it shows no changes, because the values are the same.

Terraform reads `terraform.tfvars` by itself. For prod, you would use another file: `terraform plan -var-file=prod.tfvars`.

## Step 2: Write the module

A module is a folder of `.tf` files. Create `modules/network/variables.tf`:

```hcl
variable "name" {
  type = string
}

variable "region" {
  type = string
}

variable "cidr" {
  description = "The range of the subnet, such as 10.30.0.0/24"
  type        = string
}
```

Create `modules/network/main.tf`:

```hcl
resource "google_compute_network" "this" {
  name                    = var.name
  auto_create_subnetworks = false
}

resource "google_compute_subnetwork" "this" {
  name                     = "${var.name}-subnet"
  network                  = google_compute_network.this.id
  region                   = var.region
  ip_cidr_range            = var.cidr
  private_ip_google_access = true
}

resource "google_compute_firewall" "ssh_from_iap" {
  name          = "${var.name}-allow-ssh-from-iap"
  network       = google_compute_network.this.id
  direction     = "INGRESS"
  source_ranges = ["35.235.240.0/20"]
  target_tags   = ["ssh-iap"]

  allow {
    protocol = "tcp"
    ports    = ["22"]
  }

  log_config {
    metadata = "INCLUDE_ALL_METADATA"
  }
}
```

`google_compute_network.this.id` is a **reference**. Terraform creates the network first, because the subnet depends on it.

Create `modules/network/outputs.tf`:

```hcl
output "network_id" {
  value = google_compute_network.this.id
}

output "subnet_name" {
  value = google_compute_subnetwork.this.name
}
```

## Step 3: Use the module

Add to `main.tf`:

```hcl
module "tf_network" {
  source = "./modules/network"
  name   = "tf-vpc"
  region = var.region
  cidr   = "10.30.0.0/24"
}
```

Create `outputs.tf` in the root folder:

```hcl
output "tf_network_id" {
  value = module.tf_network.network_id
}
```

Run:

```bash
cd ~/learn-terraform
terraform init
terraform plan
terraform apply
terraform output
```

`init` is needed again because you added a module. The plan creates three resources, named `module.tf_network.google_compute_network.this` and so on.

## Step 4: Use the module twice

Add a second network with another range:

```hcl
module "tf_network_2" {
  source = "./modules/network"
  name   = "tf-vpc-2"
  region = var.region
  cidr   = "10.31.0.0/24"
}
```

Run `terraform plan`: three more resources, with no new code in the module. Remove the block again before you apply, so you don't create it.

## Step 5: Know the registry modules

Google publishes tested modules in the Terraform Registry, such as `terraform-google-modules/network/google`. They cover many options, which makes them powerful but larger than you may need.

```hcl
module "vpc" {
  source  = "terraform-google-modules/network/google"
  version = "~> 18.0"
  # inputs as in the module's documentation
}
```

Always pin a `version`. Read a module's inputs and the resources it creates before you use it.

## What you learned

- Variables, with values in `.tfvars` files, let one configuration serve several environments.
- A module is a folder with inputs (variables) and outputs. Use it many times with different inputs.
- References between resources set the order Terraform creates them in.

## Exercise

Add a variable `enable_nat` of type `bool` to the module, default `false`. When it is `true`, the module creates a Cloud Router and a Cloud NAT gateway. Use `count = var.enable_nat ? 1 : 0` on both resources.

## Next steps

- Next tutorial: [Import existing resources](import-existing-resources.md)
- All tutorials for this stage: [Stage 7: Infrastructure as code](README.md#stage-7-infrastructure-as-code)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-7-infrastructure-as-code), stage 7

## Sources

- [Input variables](https://developer.hashicorp.com/terraform/language/values/variables)
- [Modules](https://developer.hashicorp.com/terraform/language/modules)
- [google_compute_network](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_network)
- [Terraform network module for Google Cloud](https://registry.terraform.io/modules/terraform-google-modules/network/google/latest)
- [Best practices for Terraform on Google Cloud](https://docs.cloud.google.com/docs/terraform/best-practices/general-style-structure)
