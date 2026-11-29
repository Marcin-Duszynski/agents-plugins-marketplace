# Projects Rules

Read `projects/index.md` first before starting or updating any project.

## Structure

Each project lives in `projects/<kebab-case-slug>/` with:
- `brief.md` — what the project is, who it is for, what done looks like, constraints, and open questions (owned by the user; show changes before saving)
- `log.md` — append-only log, newest entry at the top, recording **what changed** and **why**
- Dated artefacts (`YYYY-MM-DD-<slug>.md`) for decisions, notes, analyses, or updates

Keep it lightweight: do not create `rules.md` or empty subfolders unless the user asks for them.

## Frontmatter for project artefacts

```yaml
---
date: YYYY-MM-DD
status: for_review
project: <slug>
---
```

- Always start agent-drafted files with `status: for_review`. Never write `status: reviewed` — only the user sets that.
- Never edit or delete old entries in `log.md`. Add a new entry at the top instead.
- Refresh the project's row in `projects/index.md` after every update.
- Keep project outputs inside `projects/<slug>/`, not in `outputs/`.
