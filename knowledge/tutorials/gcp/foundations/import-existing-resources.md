---
description: Bring a Google Cloud VPC network and subnet made by hand under Terraform with import blocks and generated configuration, detect drift, and stop managing them without deleting them.
owner: Claude
status: draft
level: intermediate
topics: [gcp, automation, migration]
last_reviewed:
---

# Import existing resources

Most teams start Terraform with resources that already exist. You can't create them again, but you can **import** them: Terraform adds them to its state, and from then on manages them. In this tutorial you import the network from stage 3.

> **Status: draft.** Based on the Google Cloud documentation and the Terraform documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `learn-vpc` and `learn-subnet` imported, with configuration Terraform generated for you
- A hand change detected and undone by Terraform
- Both resources released from Terraform again, without being deleted, so the database engineer path can keep using them

Allow about 30 minutes.

## Prerequisites

- [Use modules and variables](use-modules-and-variables.md)
- `learn-vpc` from [Create a custom VPC](create-a-custom-vpc.md)

No new resources are created.

## Step 1: Write import blocks

Create `imports.tf` in `~/learn-terraform`. Replace the project ID:

```hcl
import {
  to = google_compute_network.learn_vpc
  id = "projects/jdoe-learn-dev-4821/global/networks/learn-vpc"
}

import {
  to = google_compute_subnetwork.learn_subnet
  id = "projects/jdoe-learn-dev-4821/regions/europe-west1/subnetworks/learn-subnet"
}
```

`to` is the address the resource will have in Terraform. `id` is how the provider finds it; each resource's page in the provider documentation lists the accepted formats under **Import**.

## Step 2: Generate the configuration

You could write the `resource` blocks by hand. Terraform can write a first draft instead:

```bash
cd ~/learn-terraform
terraform plan -generate-config-out=generated.tf
```

Open `generated.tf`. It has a block for each resource with every argument set to its current value. Tidy it up:

- Remove arguments that are only defaults or are computed, if `terraform plan` stays clean without them.
- Replace the network ID in the subnet with a reference: `network = google_compute_network.learn_vpc.id`.

Run `terraform plan` again. It should say `2 to import, 0 to add, 0 to change, 0 to destroy`. If it wants to change something, adjust the code until it doesn't. An import should never change the resource.

## Step 3: Apply the import

```bash
terraform apply
terraform state list
```

The two resources are now in the state. The import blocks have done their job; you may delete `imports.tf`.

## Step 4: Detect drift

Change the subnet by hand:

```bash
gcloud compute networks subnets update learn-subnet --region=europe-west1 \
  --no-enable-private-ip-google-access
terraform plan
```

The plan shows `private_ip_google_access` changing from `false` back to `true`. This difference is called **drift**. Running `terraform plan` on a schedule finds hand changes early. Apply to fix it:

```bash
terraform apply
```

## Step 5: Release the resources

Other paths use `learn-vpc`. So that a later `terraform destroy` in this folder can't delete it, stop managing both resources without destroying them. Replace their `resource` blocks in `generated.tf` with `removed` blocks:

```hcl
removed {
  from = google_compute_subnetwork.learn_subnet
  lifecycle {
    destroy = false
  }
}

removed {
  from = google_compute_network.learn_vpc
  lifecycle {
    destroy = false
  }
}
```

```bash
terraform plan
terraform apply
terraform state list
```

The plan says the resources will no longer be managed, and **not** destroyed. Afterwards, they are gone from the state and still exist in Google Cloud. Check with `gcloud compute networks describe learn-vpc`.

In real work, you would keep imported resources in Terraform. Here, the practice task rebuilds them in a separate folder.

## What you learned

- `import` blocks add existing resources to the state; `-generate-config-out` drafts their code.
- An import is done when `plan` shows no changes to the resource.
- `removed` blocks with `destroy = false` stop managing a resource without deleting it.

## Exercise

Import the secret `db-password` from stage 6 as `google_secret_manager_secret.db_password`, check that the plan shows no changes, then release it with a `removed` block. Does the state contain the secret's value? Why not?

## Next steps

- Next tutorial: [Run Terraform in Cloud Build](run-terraform-in-cloud-build.md)
- All tutorials for this stage: [Stage 7: Infrastructure as code](README.md#stage-7-infrastructure-as-code)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-7-infrastructure-as-code), stage 7

## Sources

- [Import](https://developer.hashicorp.com/terraform/language/import)
- [Generating configuration](https://developer.hashicorp.com/terraform/language/import/generating-configuration)
- [The removed block](https://developer.hashicorp.com/terraform/language/block/removed)
- [Import your Google Cloud resources into Terraform state](https://docs.cloud.google.com/docs/terraform/resource-management/import)
