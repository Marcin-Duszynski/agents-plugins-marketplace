# Knowledge Wiki Rules

Read `knowledge/index.md` before every ingest or query.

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
- `status` is `draft`, `reviewed`, or `needs_update`. Only the user marks a page `reviewed`.

## Citations and contradictions

- Attach `[source: file-name.md]` to every claim.
- Never overwrite a conflicting claim silently. Keep both positions under a `> CONTRADICTION:` block with both source citations and set `status: needs_update`.
- Update `knowledge/index.md` (one-line summary per page) and append to `knowledge/log.md` after every ingest, query, or update.
