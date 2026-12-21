---
description: Create a Google group, grant it a role in a Google Cloud project, and manage access by changing group membership.
owner: Claude
status: draft
level: beginner
topics: [gcp, security]
last_reviewed:
---

# Grant access to a group

Granting roles to people one by one works for two people and fails for twenty. In this tutorial you grant a role to a **group** once, and then give or take away access by changing who is in the group.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A group with read-only access to your dev project
- Access for the tester account that comes and goes with group membership

Allow about 20 minutes.

## Prerequisites

- [Grant and remove roles](grant-and-remove-roles.md)
- The second Google account, `tester@gmail.com`

Groups are free.

## Step 1: Know where groups come from

| Your account | Where to create groups | Group address |
|---|---|---|
| Company Google Workspace or Cloud Identity | Admin console, or your IT team | `team@example.com` |
| Personal Gmail | [Google Groups](https://groups.google.com/) | `name@googlegroups.com` |

Both work in IAM. In a company, groups are usually managed by IT and synced from the company directory, so you ask for one instead of creating it.

## Step 2: Create a group

With a personal account, go to [Google Groups](https://groups.google.com/) and choose **Create group**:

- Name: `learn-viewers`
- Email: something unique, such as `jdoe-learn-viewers@googlegroups.com`
- Privacy: who can join is **Only invited users**

Add `tester@gmail.com` as a member. Check that the tester has accepted, or add them directly as a member if the option is offered.

## Step 3: Grant a role to the group

```bash
export DEV_PROJECT=$(gcloud config get-value project)
export GROUP=jdoe-learn-viewers@googlegroups.com

gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=group:$GROUP --role=roles/viewer
```

This tutorial uses the basic Viewer role so the effect is easy to see. In real work, choose narrower predefined roles.

Check the policy:

```bash
gcloud projects get-iam-policy $DEV_PROJECT \
  --flatten="bindings[].members" \
  --filter="bindings.members:group:$GROUP" \
  --format="table(bindings.role, bindings.members)"
```

## Step 4: Test as a member

As `tester@gmail.com`, in a private window, open the dev project in the console. The tester can see resources across the project, but can't change them.

The tester has no role of their own. Access comes only through the group.

## Step 5: Remove a member

In Google Groups, remove `tester@gmail.com` from `learn-viewers`. Wait a few minutes, and refresh the tester's window. Access is gone, and you didn't touch the IAM policy.

This is the main benefit: when someone joins or leaves a team, you change one group, and every project that trusts the group follows.

## Step 6: Clean up

```bash
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=group:$GROUP --role=roles/viewer
```

Keep the group if you want to use it in the stage's practice task.

## What you learned

- Grant roles to groups, and manage people through group membership.
- Personal accounts can use Google Groups; companies use Workspace or Cloud Identity groups.
- An IAM policy that names only groups is short and easy to review.

## Exercise

Design the groups for a team with analysts, engineers, and one administrator, across a dev and a prod project. Write down each group, its role, and the project, before you create anything.

## Next steps

- Next tutorial: [Create a service account](create-a-service-account.md)
- All tutorials for this stage: [Stage 2: Identity and access](README.md#stage-2-identity-and-access)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-2-identity-and-access), stage 2

## Sources

- [Principals in IAM](https://docs.cloud.google.com/iam/docs/principals-overview)
- [Best practices for IAM](https://docs.cloud.google.com/iam/docs/using-iam-securely)
- [Google Groups help](https://support.google.com/groups/)
