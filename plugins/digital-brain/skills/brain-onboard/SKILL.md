---
name: brain-onboard
description: Set up a new 5-folder Digital Brain workspace, configure AGENTS.md and VS Code nested instructions, create or update system/about.md, check existing workspaces for outdated template rules, and optionally run a 2-minute guided first win.
---

# Brain Onboard

Turn an empty or existing folder into a working 5-folder Digital Brain in under 10 minutes.

Run the conversation in the language the user writes in. Keep folder names and system files in English.

## When to use

- Setting up a new Digital Brain in an empty folder
- Adding Digital Brain scaffolding to an existing folder
- Updating `system/about.md` when the user's role, preferences, or goals change
- Updating an existing Digital Brain's instruction or system files after a plugin update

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

1. **Check workspace rules against current templates:** Read existing `AGENTS.md`, `projects/AGENTS.md`, `knowledge/AGENTS.md`, `system/brain.md`, `system/limits.md`, and the top description line of `knowledge/log.md`. Compare them with `references/templates/` for outdated plugin rules, such as manual-only review status edits, missing area-index rules, read-only query logging, or inbox archiving for projects.
   - If any files have outdated rules, show the exact proposed changes file by file and wait for explicit approval before editing.
   - Preserve user customizations and never edit or delete past entries in `knowledge/log.md` (update only its top description line if outdated).
   - If existing files already match current rules, say so briefly.
2. **Update `system/about.md` (if needed):** Read `system/about.md`, summarize it in 3–4 lines, and ask: *"Anything in your profile you want to update?"*
3. If the user asks for profile changes, draft only the requested delta and show the updated section for confirmation.
4. After confirmation, save the change and append a dated bullet to the `## History` section of `system/about.md`.

### Step 6: Optional 2-minute guided first win

After saving `system/about.md`, offer:

> Your Digital Brain is ready. Want a 2-minute guided first win? I can drop two short sample notes into `inbox/` so you can try `brain-ingest` (including contradiction detection) and `brain-query` right away.

If the user says yes:
1. Render the two templates in `references/samples/` into new files in `inbox/`, using the date rules below. Keep the sample filenames. If either target exists, ask before generating another pair. Never overwrite or re-date existing notes or archived sources.
2. Guide the user to run `brain-ingest` on the two notes so they see the pre-write plan, citations, relative Markdown links, and the date contradiction, Tuesday versus Thursday of next week.
3. Guide the user to run one cross-note `brain-query` (for example: *"What is the current plan and what is still unresolved for the quarterly offsite?"*) so they see cited answers and `## Gaps`.

### Sample date rules

Apply these rules only when the user accepts the guided first win.

- Read the user's current local date from the available environment. If the date or local time zone is unavailable or unclear, ask the user. Do not infer it from sample files, repository history, or model knowledge.
- Calculate all dates once for the pair. Next week is the next Monday-to-Sunday calendar week. If today is Monday, next Monday is seven days later.
- Find next Monday by adding `7 - weekday` days to today, where Monday is 0 and Sunday is 6. Use calendar-date arithmetic, not fixed 24-hour durations.
- Replace `{{GENERATED_DATE}}` with today in ISO `YYYY-MM-DD` format in both notes.
- Replace `{{VENUE_OPTIONS_DATE}}` with next Monday, `{{ORIGINAL_EVENT_DATE}}` with next Tuesday, and `{{UPDATED_EVENT_DATE}}` with next Thursday. Write these event and action dates as `D Month YYYY`, including the year in every occurrence.
- Use the same original date in both notes. Keep the same event, location, budget, and unresolved questions. The second note proposes the new date; it does not confirm a final decision.
- Before saving, check that all dates are valid, the event dates differ, and both event dates fall in next week. Check that the action deadline is before both event dates and after today. Verify that no template markers remain.
- Show the generated original and proposed dates to the user. Generate files only; do not modify the bundled templates.

## Hard constraints

- Never overwrite existing user notes or unrelated keys in `.vscode/settings.json`.
- Never silently overwrite existing instruction or system files. Show proposed template-rule updates and wait for explicit approval, and never edit or delete past entries in `knowledge/log.md`.
- Never write `system/about.md` without showing the full proposal and getting explicit confirmation.
- Never copy an entire personality assessment into `system/about.md` — extract operational bullets only.
- Always display the data-safety notice before collecting profile information.
