---
description: Find your way around the Google Cloud console, open Cloud Shell, and install and configure the gcloud CLI on your own computer.
owner: Claude
status: draft
level: beginner
topics: [gcp, installation]
last_reviewed:
---

# Set up your Google Cloud tools

In this tutorial you get to know the three ways to work with Google Cloud: the console in your browser, Cloud Shell, and the `gcloud` command-line tool on your own computer. Every later tutorial uses them.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A working `gcloud` CLI on your computer, logged in to your account
- Two named configurations, so you can switch between projects quickly
- A feel for where things are in the console

Allow about 30 minutes.

## Prerequisites

- A Google account with access to Google Cloud. A personal [free trial](https://cloud.google.com/free) is enough.
- A computer running Debian or Ubuntu Linux, with `sudo` rights. For macOS, Windows, or other Linux systems, follow the [install guide](https://docs.cloud.google.com/sdk/docs/install-sdk) in step 3 instead.

You don't need to know Google Cloud. You should be comfortable typing commands in a terminal.

This tutorial creates nothing that costs money.

## Step 1: Look around the console

Open the [Google Cloud console](https://console.cloud.google.com/) and log in.

1. At the top, find the **project picker**. Every resource belongs to a project, so this tells you where you are working. A trial account usually starts with one project, called "My First Project".
2. Open the **navigation menu** (☰). Products are grouped by kind: compute, storage, databases, networking, operations, and more. Pin **IAM & Admin**, **Billing**, and **BigQuery**; you will use them often.
3. Use the **search bar** to find a product or a setting by name. Type `budgets` and see where it takes you.

The console is good for exploring and for seeing the state of things. For work you want to repeat, use the command line.

## Step 2: Open Cloud Shell

In the console's top bar, choose **Activate Cloud Shell** (the `>_` icon). A terminal opens at the bottom of the page.

```bash
gcloud --version
gcloud config list
```

Cloud Shell is a small virtual machine with `gcloud`, `bq`, Terraform, and other tools already installed and logged in. Your home directory keeps 5 GB of files between sessions. It is free, but it stops after a period without use.

Use Cloud Shell when you are on a computer without your tools. For daily work, install `gcloud` on your own computer.

## Step 3: Install the gcloud CLI

On Debian or Ubuntu, install it from Google's package repository:

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates gnupg curl

curl https://packages.cloud.google.com/apt/doc/apt-key.gpg \
  | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg

echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" \
  | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list

sudo apt-get update && sudo apt-get install -y google-cloud-cli
```

Check the result:

```bash
gcloud --version
```

You should see `Google Cloud SDK` and a version number. Updates now come with your normal system updates.

## Step 4: Log in and choose a project

```bash
gcloud init
```

`gcloud init` opens your browser to log in, then asks you to choose a project and, optionally, a default region. Choose your existing project for now. You create your own projects in the next tutorial.

See what was saved:

```bash
gcloud auth list
gcloud config list
```

The first command shows the accounts you are logged in with. The active one has a `*`. The second shows the current settings, such as `project`.

## Step 5: Understand the two kinds of login

`gcloud` has two separate logins. Mixing them up is a common source of confusion.

| Command | Who uses it |
|---|---|
| `gcloud auth login` | The `gcloud` tool itself, when you type commands |
| `gcloud auth application-default login` | Programs and tools on your computer that use Google's client libraries, such as Terraform or a Python script |

Run the second one now, because Terraform will need it in stage 7:

```bash
gcloud auth application-default login
```

## Step 6: Create a configuration for each project

A **configuration** is a named set of settings: account, project, and region. Switching configurations is faster and safer than changing the project each time.

```bash
gcloud config configurations list
gcloud config configurations rename default --new-name=learning
```

You will create one configuration per project in the next tutorial. For now, see how switching works:

```bash
gcloud config configurations create scratch
gcloud config configurations activate learning
gcloud config configurations delete scratch --quiet
```

Always check where you are before you change something: `gcloud config list` shows the active configuration's project.

## Step 7: Get help and shape the output

```bash
gcloud help
gcloud projects --help
gcloud cheat-sheet
```

Every command can print its output in different formats and filter it:

```bash
gcloud projects list --format="table(projectId, name, createTime)"
gcloud projects list --format=json
gcloud projects list --filter="projectId~^my-"
```

`--format` and `--filter` work on almost every `list` and `describe` command. You will use them throughout these tutorials.

## What you learned

- The console is for exploring, and the command line is for work you repeat.
- Cloud Shell gives you a ready-made terminal in the browser.
- `gcloud auth login` is for the tool, and application-default login is for other programs.
- Configurations let you switch between projects without mistakes.

## Exercise

Find the command that lists the regions available to you, using only `gcloud help` and `--help`. You will need the Compute Engine API, which you turn on in a later tutorial: read the error message when you try.

## Next steps

- Next tutorial: [Create projects](create-projects.md)
- All tutorials for this stage: [Stage 1: Projects and cost](README.md#stage-1-projects-and-cost)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-1-projects-and-cost), stage 1

## Sources

- [Install the gcloud CLI](https://docs.cloud.google.com/sdk/docs/install-sdk)
- [Cloud Shell](https://docs.cloud.google.com/shell/docs)
- [Managing gcloud CLI configurations](https://docs.cloud.google.com/sdk/docs/configurations)
- [Authorize the gcloud CLI](https://docs.cloud.google.com/sdk/docs/authorizing)
- [gcloud CLI cheat sheet](https://docs.cloud.google.com/sdk/docs/cheatsheet)
