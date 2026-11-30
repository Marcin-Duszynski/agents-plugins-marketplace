---
name: brain-ingest
description: Compile notes and sources from inbox/ into linked, cited pages in knowledge/, flag contradictions, update index and log, and archive originals to system/raw/.
---

# Brain Ingest

Turn unsorted notes in `inbox/` into linked, cited knowledge pages in `knowledge/`.

Write knowledge pages in the language of the source or the user's brain. Keep YAML keys and system paths in English.

## When to use

- The user dropped one or more files in `inbox/` and says "process my inbox", "ingest this", or "compile this note"
- The user wants to add general knowledge (not project-specific progress) to `knowledge/`

## Workflow

### 1. Read the source and map against the index

1. Read `knowledge/index.md`, `knowledge/AGENTS.md`, and relevant area indexes. Follow the area structure rules in `knowledge/AGENTS.md`.
2. Read the target file(s) in `inbox/`.
3. Identify every concept or entity the source touches, which existing pages in `knowledge/` should be updated, which new pages should be created, and whether any claim contradicts an existing page.
4. If the source looks like project-specific progress rather than reusable knowledge, stop and ask whether it belongs in `projects/`. If the user confirms it belongs to a project, pass the exact `inbox/<file>` path to `brain-project` and do not create a knowledge page for it.

### 2. Present the plan and pause for confirmation

Show a short plan before writing:
- **Source:** `inbox/<file>`
- **Areas and pages to create:** list full paths with one-line purpose, including any new area index
- **Pages to update:** list with what changes
- **Contradictions detected:** highlight any conflict with an existing claim (quote both sources)

Ask: *"Shall I go ahead with this plan?"* Wait for explicit approval before editing `knowledge/`.

**Explicit batch mode:** If the user explicitly asks to process multiple `inbox/` files in batch mode, process them sequentially without pausing on routine pages, **but still pause immediately** if a contradiction is detected, and present a complete summary of created/updated pages and archived files at the end.

### 3. Write and cross-link pages in `knowledge/`

- Store topic pages at `knowledge/<area>/<topic>.md` under the area structure rules. For example, `knowledge/event-planning/quarterly-offsite.md`.
- Start every page with YAML frontmatter:

```yaml
---
title: Page Title
type: concept
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
source_count: 1
status: draft
sources:
  - original-file.md
---
```

- Apply the `unslop` skill so prose is plain, direct, and easy to read.
- Attach `[source: original-file.md]` to every factual claim.
- Add bidirectional relative Markdown links between connected pages. Use `./related-page.md` within an area and `../other-area/related-page.md` across areas.
- **Contradictions:** Never overwrite an existing claim silently. Keep both claims under a `> CONTRADICTION:` callout citing both sources, and set `status: needs_update` on the affected page.

### 4. Update index and log

1. Update each affected `knowledge/<area>/index.md` with topic summaries, status, and source counts. Register new areas in `knowledge/index.md`.
2. Append an `ingest` entry to `knowledge/log.md` (never edit old entries).

### 5. Archive the original source

Move the processed file from `inbox/` to `system/raw/` without modifying its contents. Never overwrite an existing file in `system/raw/`. If a file with the same name already exists there, stop, leave the source in `inbox/`, and ask the user how to resolve the collision.

## Hard constraints

- Never edit or delete files in `system/raw/`. They are archived source records.
- Follow the root `AGENTS.md` review rules when the user approves pages; record `reviewed` only after explicit status confirmation.
- Never silently overwrite a conflicting claim. Always use `> CONTRADICTION:` and cite both sources.
- Always pause before writing in single-source mode, and always pause on contradictions even in batch mode.
