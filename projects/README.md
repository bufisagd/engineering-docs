# Projects

Project records tell the story of our work: what the situation was, what we decided and why, and what came of it.

They are not for managing projects. Keep tasks, schedules, and daily status in your project management tool.

## Why we keep them

- **Handover:** a new owner can understand the project without the original team.
- **Decision history:** anyone can find out why something was built the way it is.
- **Lessons learned:** the next project does not repeat the same mistakes.
- **Portfolio:** the team can show what it has achieved.

## Where records go

| Directory | Contains |
|---|---|
| [`active/`](active/README.md) | Projects that are running or paused |
| [`completed/`](completed/README.md) | Projects that have ended, including cancelled ones |

## What a record contains

Each project has **one** file, which grows with the project.

| When | Sections |
|---|---|
| At the start | Situation, problem, objectives and success criteria, scope, plan |
| During the project | Decisions, actions |
| At the end | Summary, results, lessons learned, handover |

## How to keep a record

1. Copy [the project template](../templates/project.md) to `active/`. Name it after the start year and the topic: `2026-billing-database-upgrade.md`.
2. Fill in the sections for the start, and add the project to the table in [`active/README.md`](active/README.md).
3. Record each important decision **when you make it**. Reasons are quickly forgotten.
4. When the project ends, fill in the remaining sections and set the status and end date.
5. Move the file to `completed/`, move its row to [`completed/README.md`](completed/README.md), and correct any links to the file.

## Metadata

| Field | Meaning |
|---|---|
| `description` | What the project does, in one sentence |
| `owner` | The person who keeps the record up to date |
| `status` | `active`, `paused`, `completed`, or `cancelled` |
| `started`, `ended` | Dates as `YYYY-MM-DD`. Leave `ended` empty until the project ends. |
| `topics` | Tags from the list in [`knowledge/`](../knowledge/README.md#document-metadata) |

## Authoring tips

- Write for someone who was not there.
- Give numbers where you can: "restore time fell from 4 hours to 35 minutes", not "restores are faster".
- Include what went wrong. It is often the most useful part.
- Do not change an old decision. Add a new one that replaces it, and link the two.
- Describe mistakes without blaming people.
- Leave out credentials, customer names, and confidential details. Check again before you share a record outside the team.
- Link to procedures and guides instead of copying them.
