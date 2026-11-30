# Knowledge Wiki Rules

Read `knowledge/index.md` before every ingest or query.

## Area structure

- Store new topic pages in `knowledge/<area>/<topic>.md`. Use English lowercase kebab-case names for area folders.
- `knowledge/index.md` lists areas with relative links to their indexes and one-line summaries.
- Each area has an `index.md` that states its scope and lists its topic pages with type, status, source count, and summary.
- Read relevant area indexes before adding or querying topics. Reuse an existing area when it fits. Ask the user when placement is unclear.
- Create an area only when it has a topic to store. Keep one shared operations log at `knowledge/log.md`.
- Keep existing root-level pages readable and indexed. Propose moves separately and wait for approval. After an approved move, repair incoming links and index entries.

## Page format

- Use lowercase kebab-case filenames (`decision-making.md`) and standard relative Markdown links (`[Decision Making](./decision-making.md)`) in both directions.
- Every knowledge page starts with YAML frontmatter:

```yaml
---
title: Page Title
type: concept
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
source_count: 1
status: draft
sources:
  - source-file.md
---
```

- `type` is `concept` or `entity`. Keep reasoning on concept pages; keep entity pages short hubs.
- `status` is `draft`, `reviewed`, or `needs_update`. Follow the root `AGENTS.md` review rules. Use `draft` after ordinary edits to reviewed pages and `needs_update` when conflicts remain.

## Citations and contradictions

- Attach `[source: file-name.md]` to every claim.
- Never overwrite a conflicting claim silently. Keep both positions under a `> CONTRADICTION:` block with both source citations and set `status: needs_update`.
- Update affected area indexes and the main area index when their entries change. Append to `knowledge/log.md` after every ingest, update, or saved check. Leave `knowledge/log.md` unchanged for read-only queries.
