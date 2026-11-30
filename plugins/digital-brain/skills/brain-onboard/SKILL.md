---
name: brain-onboard
description: Set up a new 5-folder Digital Brain workspace, configure AGENTS.md and VS Code nested instructions, create or update system/about.md, and optionally run a 2-minute guided first win.
---

# Brain Onboard

Turn an empty or existing folder into a working 5-folder Digital Brain in under 10 minutes.

Run the conversation in the language the user writes in. Keep folder names and system files in English.

## When to use

- Setting up a new Digital Brain in an empty folder
- Adding Digital Brain scaffolding to an existing folder
- Updating `system/about.md` when the user's role, preferences, or goals change

## Workflow

### Step 1: Inspect the workspace

Check the current workspace root before creating or editing anything. Classify it into one of three cases:

1. **Empty folder:** Proceed directly to Step 2.
2. **Non-empty folder with no `system/about.md`:** Tell the user what is already in the folder, confirm they want to add the Digital Brain folders alongside existing files, and promise not to overwrite any existing files. Wait for confirmation before proceeding.
3. **Existing Digital Brain (`system/about.md` already exists):** Do not overwrite existing notes. Ensure any missing Digital Brain folders or starter files exist, check `.vscode/settings.json`, and jump to **Re-run mode** in Step 5.

### Step 2: Scaffold the 5-folder brain and AGENTS.md

Using the starter templates in `references/templates/`, create only the folders and files that do not already exist:

- `inbox/`
- `projects/index.md` and `projects/AGENTS.md`
- `knowledge/index.md`, `knowledge/log.md`, and `knowledge/AGENTS.md`. Leave area creation to the first ingest. On re-runs, preserve existing pages and folders; propose any migration separately for approval.
- `outputs/`
- `system/brain.md`, `system/limits.md`, and `system/raw/`
- Root `AGENTS.md` (short global rules, progressive disclosure rule, `unslop` rule, and pointers to `system/`, `projects/AGENTS.md`, and `knowledge/AGENTS.md`)

### Step 3: Configure `.vscode/settings.json` non-destructively

- If `.vscode/settings.json` does **not** exist, create it from `references/templates/.vscode/settings.json` with `"chat.useNestedAgentsMdFiles": true`.
- If `.vscode/settings.json` **already exists**, read it and merge `"chat.useNestedAgentsMdFiles": true` while preserving all other user settings untouched. Never overwrite unrelated keys.

### Step 4: Data-safety notice (mandatory before profile questions)

Before asking any personal or work questions, show this short reminder:

> **Quick data-safety check:** `system/about.md` stays in this local folder, and your chat messages are sent to your configured Copilot model. Only share details your organisation allows with this AI tool — skip confidential client names, sensitive personal data, or secrets.

### Step 5: Create or update `system/about.md`

#### First-time setup: Pick a path

Offer two paths:

- **Path A — Paste an existing assessment:** The user pastes results from any personality or strengths assessment. Extract only 5–8 operational bullets (strengths, blind spots, communication style, decision framing) — never copy the full report. Then ask only a short role/context question (Q1) and their current goal (Q4) from `references/questions.md`.
- **Path B — Short interview (5 minutes):** Ask the questions in `references/questions.md` in order: Q1 (one block), Q2.1–Q2.5 (one at a time), Q3 (pick 2–3), Q4 (one open question).

#### Confirmation gate (required)

Before writing `system/about.md`, display the full proposed file in chat:

```markdown
# About me

## Context
[Role, collaborators, information tracked, main friction]

## How to work with me
- [5-8 operational bullets covering communication style, challenge level, and focus areas]

## Current goal
[User's 3-6 month goal in their own words]

---
## History
- YYYY-MM-DD: Profile created (Path A: assessment / Path B: interview)
```

Ask: *"Does this look right? Say 'save' or tell me what to adjust."* Write `system/about.md` **only after explicit confirmation**.

#### Re-run mode (when `system/about.md` already exists)

1. Read `system/about.md` and summarize it in 3–4 lines.
2. Ask: *"What changed?"*
3. Draft only the requested delta and show the updated section for confirmation.
4. After confirmation, save the change and append a dated bullet to the `## History` section of `system/about.md`.

### Step 6: Optional 2-minute guided first win

After saving `system/about.md`, offer:

> Your Digital Brain is ready. Want a 2-minute guided first win? I can drop two short sample notes into `inbox/` so you can try `brain-ingest` (including contradiction detection) and `brain-query` right away.

If the user says yes:
1. Copy `references/samples/sample-meeting-notes-kickoff.md` and `references/samples/sample-email-venue-update.md` into `inbox/`.
2. Guide the user to run `brain-ingest` on the two notes so they see the pre-write plan, citations, relative Markdown links, and the date contradiction (14 October vs. 21 October).
3. Guide the user to run one cross-note `brain-query` (for example: *"What is the current plan and what is still unresolved for the quarterly offsite?"*) so they see cited answers and `## Gaps`.

## Hard constraints

- Never overwrite existing user notes or unrelated keys in `.vscode/settings.json`.
- Never write `system/about.md` without showing the full proposal and getting explicit confirmation.
- Never copy an entire personality assessment into `system/about.md` — extract operational bullets only.
- Always display the data-safety notice before collecting profile information.
