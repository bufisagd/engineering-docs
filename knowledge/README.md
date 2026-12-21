# Knowledge Base

The knowledge base helps engineers learn, understand, and look up technical information.

## The four documentation types

| Type | Reader's need | Example: Bash |
|---|---|---|
| [Tutorial](tutorials/README.md) | "Help me learn by doing." | Write your first Bash script |
| [How-to](how-to/README.md) | "I need to complete this task." | Find and inspect a process |
| [Explanation](explanations/README.md) | "Help me understand why/how." | How a shell expands variables and commands |
| [Reference](references/README.md) | "I need to look up exact information." | Bash parameter expansion quick reference |

### Tutorials

A tutorial is a guided learning experience. It should help a beginner complete a small, meaningful outcome. Explain prerequisites, provide steps in order, and show what success looks like.

### How-to guides

A how-to guide helps a reader accomplish a specific task. Assume the reader has some basic knowledge. Focus on the steps, decisions, and validation needed to complete the task.

### Explanations

An explanation builds understanding. Describe the context, mechanisms, design choices, trade-offs, and implications. It is not primarily a sequence of instructions.

### References

A reference is an accurate lookup resource. Prioritize completeness, precision, stable terminology, syntax, parameters, constraints, and examples. Avoid turning it into a long tutorial.

## Writing guidance: explain clearly

For learning-oriented and explanatory content, use these prompts:

- What is the thing?
- What problem does it solve?
- How does it work?
- What is a concrete example?
- What are its limits or common misunderstandings?

It is a writing aid, not a rigid template. A short reference page does not need to answer every question.

## Document metadata

Start every document, except `README.md` files, with this block:

```yaml
---
description: One sentence on what the document covers, including the product version.
owner: Name
status: draft
level: beginner
topics: [postgresql, architecture]
last_reviewed: 2026-01-31
---
```

| Field | Meaning |
|---|---|
| `description` | What the document covers, in one sentence. Name the product version if it matters. |
| `owner` | Who keeps the document correct. One name, not a team. |
| `status` | `draft`: not fully validated. `validated`: someone has confirmed it works. `deprecated`: do not use. |
| `level` | `beginner`: no knowledge of the topic needed. `intermediate`: knows the basics and uses the system. `advanced`: can operate it in production. |
| `topics` | Tags from the list below. |
| `last_reviewed` | Date (`YYYY-MM-DD`) when someone last confirmed that the content is correct. Leave it empty until then. Fixing a typo is not a review. |

Conventions:

- Put each document in the folder of its subject: `how-to/postgresql/`, `tutorials/supabase/`. Tutorials for a learning path also have a folder for each stage. List every new document in the `README.md` of its folder.
- Name files after the topic, without the subject or a version: `how-to/postgresql/tune-autovacuum.md`. Leave the version out of the title too, and state it in the description and the text.
- In a page with commands to run, add a visible note while it is a draft. Say what was tested, and on which version.
- In references, mark what is new or changed in a version with a tag such as **[18]**, and explain the tag at the top. Elsewhere, write "new in version 18".

Write each document for **one level**. If part of it needs much more knowledge than the rest, move that part to its own document and link to it.

Allowed topics: `ai`, `alibaba-cloud`, `analytics`, `architecture`, `automation`, `aws`, `cassandra`, `cloudnativepg`, `cockroachdb`, `configuration`, `couchdb`, `data-modeling`, `dynamodb`, `elasticsearch`, `gcp`, `geospatial`, `hbase`, `high-availability`, `installation`, `locking`, `migration`, `mongodb`, `monitoring`, `mysql`, `neo4j`, `neon`, `oracle`, `performance`, `postgresql`, `redis`, `replication`, `rhel`, `security`, `sql-server`, `storage`, `supabase`, `time-series`, `troubleshooting`, `vacuum`, `wal`. Reuse a tag where possible. If you need a new one, add it to this list in the same commit.

## Related content

Operationally approved procedures belong in [`../runbook/`](../runbook/README.md). Project-specific plans and outcomes belong in [`../projects/`](../projects/README.md). Link between them when useful; avoid maintaining two competing copies of the same instructions.
