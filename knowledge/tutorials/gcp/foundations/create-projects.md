---
description: Create a development and a production project in Google Cloud, link them to billing, and see where they sit in the resource hierarchy.
owner: Claude
status: draft
level: beginner
topics: [gcp]
last_reviewed:
---

# Create projects

In this tutorial you create two projects, one for development and one for production, and connect them to your billing account. You also see how projects fit into Google Cloud's resource hierarchy.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Two projects with labels, linked to your billing account
- A `gcloud` configuration for each project
- An understanding of organizations, folders, and projects

Allow about 20 minutes.

## Prerequisites

- [Set up your Google Cloud tools](set-up-your-tools.md)
- A billing account, which a free trial creates for you

Projects cost nothing by themselves. Keep both projects after this tutorial: the rest of this stage, and stage 2, use them.

## Step 1: Understand the hierarchy

Google Cloud arranges resources in a tree:

```mermaid
flowchart TD
    O[Organization<br/>example.com] --> F1[Folder: Sales]
    O --> F2[Folder: Finance]
    F1 --> P1[Project: sales-dev]
    F1 --> P2[Project: sales-prod]
    P1 --> R1[Bucket]
    P1 --> R2[Database]
```

| Level | What it is |
|---|---|
| Organization | The company, linked to its Google Workspace or Cloud Identity domain |
| Folder | A group of projects or other folders, such as a department |
| Project | The container for resources. Billing, APIs, and many settings are per project. |

Access and policies set on a higher level **flow down** to everything below it. That is why the layout matters.

Check whether you have an organization:

```bash
gcloud organizations list
```

With a personal Gmail account, the list is empty: your projects have no organization and no folders. That is fine for learning. Step 6 is for those who have an organization.

## Step 2: Choose project IDs

Every project has three names:

| Name | Example | Can change? |
|---|---|---|
| Project ID | `jdoe-learn-dev-4821` | No. Unique across all of Google Cloud, forever. |
| Project name | `Learning dev` | Yes. Only a label for people. |
| Project number | `123456789012` | No. Given by Google. |

Choose two IDs with 6 to 30 lowercase letters, digits, and hyphens. Add a few random digits, because common IDs are taken.

```bash
export DEV_PROJECT=jdoe-learn-dev-4821
export PROD_PROJECT=jdoe-learn-prod-4821
```

## Step 3: Create the projects

```bash
gcloud projects create $DEV_PROJECT  --name="Learning dev"  --labels=env=dev,team=learning
gcloud projects create $PROD_PROJECT --name="Learning prod" --labels=env=prod,team=learning
```

Labels are `key=value` pairs. You will use them to sort costs in [Track costs with labels](track-costs-with-labels.md). It is easiest to set them now: changing a project's labels later needs an alpha command or the console.

## Step 4: Link billing

A project without billing can use only a few free features. Find your billing account ID:

```bash
gcloud billing accounts list
```

The ID looks like `0X0X0X-0X0X0X-0X0X0X`. Link both projects:

```bash
export BILLING_ACCOUNT=0X0X0X-0X0X0X-0X0X0X
gcloud billing projects link $DEV_PROJECT  --billing-account=$BILLING_ACCOUNT
gcloud billing projects link $PROD_PROJECT --billing-account=$BILLING_ACCOUNT
```

If this fails with a quota error, your account has reached its limit of projects with billing. Unlink or delete an old project, or ask for a higher limit.

## Step 5: Look at what you created

```bash
gcloud projects list --format="table(projectId, name, projectNumber, labels)"
gcloud projects describe $DEV_PROJECT
gcloud projects get-ancestors $DEV_PROJECT
```

`describe` shows the project number, state, and parent. `get-ancestors` shows the path up the tree: just the project if you have no organization.

Create a `gcloud` configuration for each project, so you always know where a command runs:

```bash
gcloud config configurations create learn-dev
gcloud config set project $DEV_PROJECT

gcloud config configurations create learn-prod
gcloud config set project $PROD_PROJECT

gcloud config configurations activate learn-dev
```

Each new configuration needs a login. If a command complains, run `gcloud config set account you@example.com`.

## Step 6 (optional): Create folders

Only if `gcloud organizations list` showed an organization, and you have the Folder Creator role:

```bash
export ORG_ID=123456789012
gcloud resource-manager folders create --display-name="Learning" --organization=$ORG_ID
gcloud resource-manager folders list --organization=$ORG_ID
```

New projects can then go straight into the folder with `gcloud projects create ... --folder=FOLDER_ID`. Existing projects can be moved with `gcloud beta projects move`.

## Step 7: Know how deletion works

Don't run this now, because you will use the projects. When you are done with the learning path:

```bash
gcloud projects delete $DEV_PROJECT
```

A deleted project is kept for 30 days, during which you can restore it with `gcloud projects undelete`. Its resources stop at once, but **its ID can never be used again**.

## What you learned

- Organizations, folders, and projects form a tree, and access flows down it.
- The project ID is permanent and global, so choose it with care.
- A project needs a billing account to use most services.
- One `gcloud` configuration per project prevents changes in the wrong place.

## Exercise

Change the display name of the dev project to `Learning development` from the command line, then confirm the project ID did not change.

## Next steps

- Next tutorial: [Turn on APIs](turn-on-apis.md)
- All tutorials for this stage: [Stage 1: Projects and cost](README.md#stage-1-projects-and-cost)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-1-projects-and-cost), stage 1

## Sources

- [Resource hierarchy](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)
- [Creating and managing projects](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)
- [`gcloud projects create`](https://docs.cloud.google.com/sdk/gcloud/reference/projects/create)
- [`gcloud billing projects link`](https://docs.cloud.google.com/sdk/gcloud/reference/billing/projects/link)
- [Creating and managing folders](https://docs.cloud.google.com/resource-manager/docs/creating-managing-folders)
