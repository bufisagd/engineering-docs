---
description: One sentence on what the project does.
owner: Name
status: active
started: YYYY-MM-DD
ended:
topics: [postgresql]
---

# Project name

<!--
One file for the whole project. Write for someone who was not there.
Short is fine: a few sentences per section are often enough.
Delete the hints when you have filled in a section.
-->

## Summary

<!-- WRITE THIS LAST, when the project has ended.
Three to five sentences: the problem, what the team did, and the main result with a number.
It must make sense on its own, so that it can be copied into a portfolio. -->

*To be written when the project ends.*

## Team

<!-- Who did what. Name the contribution, not only the job title. -->

| Name | Role and contribution |
|---|---|
| | |

<!-- ==================== PART 1: fill in at the start ==================== -->

## Situation

<!-- What did things look like before? Systems, versions, sizes, who uses them.
Only what a reader needs to understand the problem. -->

## Problem

<!-- What was wrong or missing? Who was affected, and how badly?
What would happen if nobody did anything? -->

## Objectives and success criteria

<!-- What should be better at the end, and how will you know?
Measure the starting point BEFORE the work begins.
Fill in the Result column when the project ends. -->

| Objective | Measure | Before | Target | Result |
|---|---|---|---|---|
| | | | | |

<!-- Example:
| Recover faster from a failure | Time to restore the database | 4 hours | Under 1 hour | 35 minutes: met |
-->

## Scope

**Included:**

-

**Not included:**

<!-- Things a reader might expect, and why they were left out. -->

-

**Constraints:**

<!-- Budget, deadlines, allowed downtime, rules you had to follow. -->

-

## Plan

<!-- The main phases, not a task list. Keep the original plan:
record changes under Actions, so that readers can see what turned out differently. -->

| Phase | Outcome |
|---|---|
| | |

**Main risks:**

| Risk | What we do about it |
|---|---|
| | |

<!-- ==================== PART 2: add to it during the project ==================== -->

## Decisions

<!-- Record a decision if it was hard to make, is hard to undo,
or if someone may later ask "why did they do it like this?"
Copy the block below for each one. Never rewrite an old decision:
add a new one, and set the old status to "replaced by D3". -->

### D1: Decision in one sentence

- **Date:** YYYY-MM-DD
- **Status:** accepted
- **Decided by:**
- **Context:** <!-- What made this decision necessary? -->
- **Options:** <!-- What did you consider? Include "do nothing" if it was possible. -->
- **Reason:** <!-- Why this one? Why not the others? -->
- **Consequences:** <!-- What becomes easier, what becomes harder, what do you accept? -->

<!-- Example:

### D1: Use logical replication to move the database

- **Date:** 2026-03-12
- **Status:** accepted
- **Decided by:** DBA team and application owner
- **Context:** The database is 2 TB, and may be offline for 15 minutes at most.
- **Options:** (1) dump and restore, (2) streaming replication, (3) logical replication
- **Reason:** Dump and restore took 6 hours in a test. Streaming replication does not work between
  major versions. Logical replication needed about 5 minutes of downtime.
- **Consequences:** Sequences and schema changes must be handled by hand. The schema is frozen for two weeks.
-->

## Actions

<!-- What was actually done: main steps, problems on the way, and changes to the plan.
Link to pull requests, procedures, and tickets instead of copying them. -->

| Date | What happened |
|---|---|
| | |

<!-- ==================== PART 3: fill in at the end ==================== -->

## Results

<!-- First complete the Result column under Objectives.
Then describe what changed for the users and the team.
Be honest about targets that were missed, and say why.
For a cancelled project: why was it stopped, and what can be reused? -->

## Lessons learned

<!-- Make each lesson something another team can act on.
Not "communication could be better", but "invite the network team to the first meeting:
opening the firewall took two weeks". -->

| What happened | What we would do next time |
|---|---|
| | |

## Handover

<!-- What the next owner needs. Refer to where secrets are kept, but never include them. -->

- **Owner of the result:**
- **Systems and repositories:**
- **Procedures and guides:**
- **Known problems and open work:**
- **Review or end-of-support dates:**
