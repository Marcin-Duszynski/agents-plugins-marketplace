---
name: brain-project
description: Start a new lightweight project or record an update in projects/ using brief.md, append-only log.md, dated artefacts, and projects/index.md, and archive processed inbox/ sources unchanged to system/raw/.
---

# Brain Project

Start a new project with a sharp brief, or record progress and decisions in an existing project so anyone can pick it up cold later.

Write in the language the user is using.

## When to use

- "Start a new project on X", "create a project folder"
- "Update project X", "here is what happened", "record this decision"
- A project-specific source file in `inbox/` is routed here directly or handed off from `brain-ingest`

## Mode A: Start a new project

### 1. Check the index and derive a slug

Read `projects/index.md` and `projects/AGENTS.md`. Derive a lowercase kebab-case slug (for example, `q4-launch`). If `projects/<slug>/` already exists, switch to **Mode B (Update)** instead of creating a duplicate.

### 2. Check existing knowledge

Check `knowledge/index.md` and relevant area indexes. If relevant pages already exist, mention them and offer to link them from the brief. Skip quietly if `knowledge/` is empty.

### 3. Run a focused brief interview

Ask one question at a time, pushing back once when an answer is too vague:

1. **In one sentence:** What is this project and for whom? *(Push back if it packs two separate projects into one.)*
2. **Who it is for:** Who specifically benefits or uses the output? *(Push back on "everyone".)*
3. **What done looks like:** What concrete outcome and target date mark it finished? *(Push back on vague directions with no finish line.)*
4. **Why now:** What triggered this project?
5. **Constraints:** What is genuinely fixed (budget, deadline, policy, people)?
6. **Open questions:** What do you still not know?

If the user says "I don't know yet", record that honestly under **Open questions** and move on.

### 4. Show draft `brief.md` and wait for approval

If starting from an `inbox/` file, run the pre-write archive check in **Inbox source archiving** below before writing, and cite the source with `[source: <original-file.md>]` in `brief.md`.

Show the full draft `projects/<slug>/brief.md` in chat. Write it **only after explicit confirmation**.

### 5. Create `log.md`, register in `projects/index.md`, and archive if from `inbox/`

1. Create `projects/<slug>/log.md` with the first entry at the top (`Type: start`, **What changed**, **Why**, **Next**, **Files**).
2. Add a new row to `projects/index.md` with status `active`, the one-sentence summary, and today's date.
3. Do **not** create `rules.md` or empty subfolders unless the user specifically asks for them.
4. If the brief came from an `inbox/` file, complete the post-write move and verification in **Inbox source archiving** below.

## Mode B: Update an existing project

### 1. Orient first

Read in order:
1. `projects/index.md` (confirm which project; if ambiguous, ask — never guess)
2. `projects/<slug>/brief.md`
3. Top five entries of `projects/<slug>/log.md`

### 2. Fill only the gaps

If the update is brief, ask only what is missing:
- What changed or was decided?
- Why?
- What is the next step?

### 3. Save a dated artefact

If updating from an `inbox/` file, run the pre-write archive check in **Inbox source archiving** below before writing.

Write the decision, note, or update inside `projects/<slug>/YYYY-MM-DD-<slug>.md` with YAML frontmatter:

```yaml
---
date: YYYY-MM-DD
status: for_review
project: <slug>
---
```

When the update draws from an `inbox/` file, cite it with `[source: <original-file.md>]`. Apply the `unslop` skill so the prose is plain and direct. Keep all project files inside `projects/<slug>/`, never in `outputs/`.

### 4. Prepend to `log.md`, refresh `projects/index.md`, and archive if from `inbox/`

1. Prepend a new entry at the **top** of `projects/<slug>/log.md` with **Type**, **What changed**, **Why**, **Next**, and **Files**. Never edit or delete old entries.
2. Refresh the project's row in `projects/index.md` with the latest date and headline (and status if it changed).
3. If the update came from an `inbox/` file, complete the post-write move and verification in **Inbox source archiving** below.
4. If an insight is reusable beyond this project, offer to promote it to `knowledge/` via `brain-ingest`.

## Inbox source archiving

Apply this section **only** when processing a file from `inbox/` (directly or handed off from `brain-ingest`). Do not archive updates supplied only in chat.

1. **Pre-write collision check:** Before writing `brief.md` or the dated artefact, check whether `system/raw/` already contains a file with the same filename. If it does, stop before writing, leave the source in `inbox/`, and ask the user how to resolve the collision. Never overwrite an existing file in `system/raw/`.
2. **Post-write move:** Only after `brief.md` or the dated artefact, `projects/<slug>/log.md`, and `projects/index.md` all succeed, move the original file unchanged from `inbox/` to `system/raw/`.
3. **Failure handling:** If any project write or the archive move fails, leave the source in `inbox/` and report which step failed.
4. **Verify:** Confirm the original file appears unchanged in `system/raw/`, no longer appears in `inbox/`, and is cited in the project record.

## Hard constraints

- Never save or change `brief.md` without showing the draft and getting user confirmation.
- Never edit or delete past entries in `log.md`.
- Never edit, delete, or overwrite files in `system/raw/`. Leave an `inbox/` source in place if a project write or archive move fails.
- Follow the root `AGENTS.md` review rules when the user approves documents. After explicit status confirmation, the agent may update `brief.md` review metadata without another content-draft approval.
- Keep project work inside `projects/<slug>/`.
