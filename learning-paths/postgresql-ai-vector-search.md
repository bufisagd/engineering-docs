---
description: A domain path for storing, searching, and operating AI embeddings in PostgreSQL 18 with pgvector.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, ai]
last_reviewed:
---

# AI and vector search on PostgreSQL learning path

An AI model can turn a text or an image into a list of numbers, called an embedding. Similar things get similar numbers, so a search can find meaning instead of exact words. This path teaches you to run such a search in PostgreSQL with the pgvector extension.

The biggest change for a DBA: results are approximate. A fast query can return the wrong rows without an error, so you must measure quality as well as speed.

## Who this is for

DBAs who support teams that build semantic search, recommendations, or chat assistants.

## Prerequisites

- Stages 1 to 5 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- Basic Python, to create embeddings
- A computer with 16 GB of memory
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Explain embeddings, distance, and recall
- Choose between exact search, HNSW, and IVFFlat
- Combine vector search with filters and text search
- Plan memory, index builds, and a change of model
- Protect private data in an AI application

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-search) | First search | Beginner |
| [2](#stage-2-indexes-and-quality) | Indexes and quality | Intermediate |
| [3](#stage-3-real-queries) | Real queries | Intermediate |
| [4](#stage-4-operations) | Operations | Advanced |

> **Practice only on your own computer or VMs**, with invented data, never on shared or production servers. Do not send company data to an outside AI service without permission. This path uses a model that runs on your own computer. AI tools change quickly, so check that a tool is still maintained before you depend on it.

## Stage 1: First search

| Topic | What to learn | Resource |
|---|---|---|
| Embeddings | What they are, and how to create them on your own computer | [Sentence Transformers](https://www.sbert.net/docs/quickstart.html) |
| pgvector | Install it, and store and query vectors | [Getting started](https://github.com/pgvector/pgvector#getting-started) |
| Distance | Use the measure that your model was made for | [Distances](https://github.com/pgvector/pgvector#distances) |

**Practice:** create embeddings for 1,000 short texts, for example product descriptions. Search with a question that uses different words from the texts.

**You are done when** you can show one good result that a word search misses, and one bad result.

## Stage 2: Indexes and quality

Without an index, pgvector checks every row and is always right. That is often fast enough for small tables, so start there.

| Topic | What to learn | Resource |
|---|---|---|
| Approximate indexes | HNSW: faster searches, slower builds, more memory. IVFFlat: the opposite. | [Indexing](https://github.com/pgvector/pgvector#indexing) |
| Recall | The share of the correct results that you really get. Compare with an exact search. | [Monitoring recall](https://github.com/pgvector/pgvector#monitoring), [ANN benchmarks](https://ann-benchmarks.com/) |
| Settings | Exchange speed for quality | [HNSW query options](https://github.com/pgvector/pgvector#query-options) |

**Practice:** load 500,000 vectors. Measure the speed and recall of an exact search and of an HNSW index with three different settings.

**You are done when** you have a table of speed and recall, and the application team has chosen the recall they need.

## Stage 3: Real queries

| Topic | What to learn | Resource |
|---|---|---|
| Filters | A filter together with an approximate index can return too few rows | [Filtering](https://github.com/pgvector/pgvector#filtering) |
| Hybrid search | Combine meaning with exact words, such as product codes | [Hybrid search](https://github.com/pgvector/pgvector#hybrid-search), [Full text search](https://www.postgresql.org/docs/18/textsearch.html) |
| Several customers | Keep their data apart, for safety and for quality | [Multitenancy](https://github.com/pgvector/pgvector#multitenancy), [Row security policies](https://www.postgresql.org/docs/18/ddl-rowsecurity.html) |
| Chat assistants | The database finds documents, and the model writes the answer. A user must never get an answer from a document that they may not read. | [RAG security](https://cheatsheetseries.owasp.org/cheatsheets/RAG_Security_Cheat_Sheet.html), [Prompt injection](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) |

**Practice:** add a category filter that matches 1% of the rows, and count the results. Fix the query if rows are missing. Then add row level security for two customers.

**You are done when** filtered searches return enough rows, and no search shows one customer the data of another.

## Stage 4: Operations

| Topic | What to learn | Resource |
|---|---|---|
| Memory | An index works best when it fits in memory. Smaller vector types save space. | [Scaling](https://github.com/pgvector/pgvector#scaling), [Size memory and connections](../knowledge/how-to/postgresql-size-memory-and-connections.md) |
| Builds | Faster builds, and how to follow them | [Index build time](https://github.com/pgvector/pgvector#index-build-time), [Progress reporting](https://www.postgresql.org/docs/18/progress-reporting.html) |
| Maintenance | Vacuum can be slow on HNSW indexes | [Vacuuming](https://github.com/pgvector/pgvector#vacuuming) |
| A new model | Embeddings from two models cannot be compared. You must create all of them again. | [Parallel change](https://martinfowler.com/bliki/ParallelChange.html) |
| Private data | An embedding can reveal its source text, so protect it in the same way | [Security path](postgresql-security.md) |

**Practice:** change to another embedding model while the search stays online: add a new column, fill it, build the index, compare quality, and switch over.

**You are done when** users noticed no interruption, and you can say how much disk, memory, and time the change needed.

## Final project

Build a small production-like system, and present it to the team:

- A search over at least 100,000 items, with a filter and hybrid search
- A fixed set of test questions, and a recall measured after every change
- Row level security that also protects the search
- A forecast of memory and disk use for ten times more data

Your mentor then makes the search worse without causing an error, for example by changing a setting or mixing two models. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a search by meaning
- [ ] Stage 2: a table of speed and recall
- [ ] Stage 3: filtered and separated results
- [ ] Stage 4: a model changed without an interruption
- [ ] Final project: presented, and the fault resolved

## Next steps

- Keep results fast with the [performance](postgresql-performance.md) path
- Learn to protect data in more depth in the [security and compliance](postgresql-security.md) path
