# Digital Brain — Agent Instructions

This workspace is a 5-folder Digital Brain. Read the system files before acting, and follow folder-specific rules when working in `projects/` or `knowledge/`.

## Progressive disclosure

Keep this root file short. Put project rules in `projects/AGENTS.md` and wiki rules in `knowledge/AGENTS.md`. Only read a folder's `AGENTS.md` when working in that folder.

## Read first

1. `system/about.md` — who the user is and how they prefer to work
2. `system/brain.md` — the 5-folder layout, workflows, and conventions
3. `system/limits.md` — where this method fails and data-safety rules

## Core rules

- Apply the `unslop` skill to prose written in `outputs/`, `projects/`, and `knowledge/` so text stays plain, direct, and free of AI clichés.
- Never edit or delete files in `system/raw/`. They are archived source records.
- Use relative Markdown links (`[Page Name](./page-name.md)`) between pages.
- Flag contradictions explicitly with `> CONTRADICTION:`. Never overwrite an existing claim silently.
- Before answering from memory, check `knowledge/index.md` (for general knowledge) or `projects/index.md` (for active project work).
- When unsure whether new material belongs in `knowledge/` or `projects/`, ask the user first.

## Review confirmation

The user decides whether a document is reviewed. The agent can record that decision.

- When the user says documents look correct, ask: "Shall I mark these documents as reviewed?" List the exact file paths. If the scope is unclear, ask which files they mean.
- Wait for explicit confirmation before setting `status: reviewed`. A direct request to mark named documents as reviewed is sufficient confirmation; do not ask twice.
- After confirmation, change only the status of the agreed documents. Add the frontmatter status if missing, preserving other fields and content. Do not mark unrelated files or a whole project as reviewed.
- Update existing review-status fields in affected indexes. Keep project lifecycle status, such as `active`, unchanged.
- Report which paths changed. If nothing can be changed, explain why.
- Keep raw sources unchanged. Leave append-only log entries intact and do not add document-review status to operational logs or indexes by default.
- Approval to save a draft is not review approval. After a later content change to a reviewed document, return it to its normal unreviewed status until the user reviews the new version.

## Folder guides

- Working in `projects/` -> read `projects/AGENTS.md`
- Working in `knowledge/` -> read `knowledge/AGENTS.md`
