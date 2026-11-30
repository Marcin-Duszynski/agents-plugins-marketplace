---
name: brain-check
description: Run a non-mutating 5-point health audit across knowledge/ and projects/ (broken links, contradictions, uncited claims, index drift, stale projects) and report ranked findings.
---

# Brain Check

Inspect `knowledge/` and `projects/` for structural problems and hand the user a severity-ranked report. Never edit existing knowledge or project pages during a check.

Write the report in the language the brain uses.

## When to use

- Monthly maintenance check
- Before relying on the Digital Brain for an important decision
- When the user says "check my brain", "run brain-check", or "audit my notes"

## Workflow

### 1. Read the full state

Read:
- `knowledge/AGENTS.md`, `knowledge/index.md`, all area indexes, and topic pages recursively in `knowledge/`, including legacy root-level pages. Treat `AGENTS.md`, indexes, and logs as metadata, not factual topic pages.
- File listing of `system/raw/`
- `projects/index.md` and each active project's `brief.md` and top of `log.md`

If `knowledge/` and `projects/` are both empty, say so clearly and stop.

### 2. Run the 5 mechanical checks

| Check | Severity | What to inspect |
|---|---|---|
| 1. Broken links | `ERROR` | Any relative Markdown link `[Label](./target.md)` pointing to a missing file |
| 2. Contradictions | `ERROR` | Unresolved `> CONTRADICTION:` blocks, pages with `status: needs_update`, or two pages making conflicting claims |
| 3. Uncited claims & missing raw files | `ERROR` | Factual claims in `knowledge/` missing `[source: ...]`, or citations referencing a filename not present in `system/raw/` |
| 4. Index drift | `WARN` | Areas missing from the main knowledge index, topics missing from their area index, project folders missing from the project index, or index links with missing targets |
| 5. Stale projects & pages | `WARN` | Active projects with no `log.md` entry in over 30 days, or knowledge pages older than 6 months / orphan pages with zero incoming links |

Every finding must name the exact file path and a concrete next action.

### 3. Present the ranked report

Output the report in chat, grouped by `ERROR`, `WARN`, and `Suggested next` (top 3 fixes ranked by impact).

If the user explicitly asks to save the report, write it to `outputs/YYYY-MM-DD-brain-check.md` and append a `check` entry to `knowledge/log.md`. Otherwise keep the check chat-only.

### 4. State the `system/limits.md` caveat

Always end the report with this reminder (especially when zero errors are found):

> **Reminder (`system/limits.md`):** A clean health check verifies structure — links, citations, indexes, and freshness. It does **not** prove the facts or reasoning are right. Before high-stakes decisions, verify key claims against the original files in `system/raw/`.

## Hard constraints

- **Non-mutating:** Never edit files in `knowledge/`, `projects/`, or `system/raw/` during `brain-check`. Fixes happen only in a separate step after the user approves them.
- Never invent findings; if a check is clean, report zero issues for that check.
