[English](step-by-step-lab.md) | [Polski](step-by-step-lab.pl.md)

# Step-by-Step Lab: Using the Second Brain Plugin

This self-serve lab walks you through all six skills in `second-brain@agents-plugins-marketplace` in about 25 minutes. No terminal commands or coding experience are needed.

## What you will practice

| Step | Skill | What you do | Time |
|---|---|---|---:|
| 1 | `brain-onboard` | Scaffold the 5 folders, set up `system/about.md`, and load 2 sample notes | 8 min |
| 2 | `brain-ingest` | Compile both notes into `knowledge/` and catch a date contradiction | 5 min |
| 3 | `brain-query` | Ask a cross-note question and inspect citations and `## Gaps` | 5 min |
| 4 | `brain-project` | Start a lightweight project and record one decision update | 5 min |
| 5 | `brain-check` | Run a non-mutating health check across `knowledge/` and `projects/` | 2 min |
| 6 | `unslop` | Rewrite a buzzword-heavy update into plain, direct prose | 2 min |

## Before you start

- VS Code is open with GitHub Copilot Chat signed in.
- You have installed `second-brain@agents-plugins-marketplace` (see [README.md](../README.md)).
- **Data-safety rule:** Only use fictional notes or information your organisation allows with your configured Copilot model. Never paste confidential client data, sensitive personal data, or secrets.

---

## Step 1: Set up your folder with `brain-onboard`

1. In VS Code, choose **File -> Open Folder...** and open a brand-new empty folder (for example, `my-second-brain`).
2. Open **Copilot Chat** and paste:

```text
Run brain-onboard to set up my Second Brain.
```

3. Read the data-safety notice Copilot displays before answering any profile questions.
4. Pick **Path B (Short interview)** (or paste an existing strengths/personality assessment for Path A) and answer Q1 through Q4.
5. Review the full proposed `system/about.md`. Type `save` only when it looks right.
6. When Copilot offers the **2-minute guided first win**, say **yes**.

### Check your folder in VS Code Explorer

You should now see:
- `AGENTS.md` (root instructions)
- `.vscode/settings.json` containing `"chat.useNestedAgentsMdFiles": true`
- `inbox/` containing two sample files:
  - `sample-meeting-notes-kickoff.md`
  - `sample-email-venue-update.md`
- `projects/index.md` and `projects/AGENTS.md`
- `knowledge/index.md`, `knowledge/log.md`, and `knowledge/AGENTS.md`
- `outputs/`
- `system/about.md`, `system/brain.md`, `system/limits.md`, and `system/raw/`

---

## Step 2: Compile your inbox with `brain-ingest`

1. In **Copilot Chat**, paste:

```text
Run brain-ingest on the sample notes in inbox/.
```

2. **Pause and read the plan.** Copilot will list which pages it wants to create or update in `knowledge/` and highlight the date conflict between the two notes:
   - Kickoff notes: **Tuesday of next calendar week** (budget $4,500)
   - Venue email update: **Thursday of the same week**, proposed instead of Tuesday (quote $4,200). `brain-onboard` calculates the full dates on the day you run the exercise.
3. Reply `yes` to approve the plan.

### What to check after ingest

- Open the new topic pages in `knowledge/<area>/`:
  - YAML frontmatter has `status: draft`, `last_updated`, and `sources`.
  - Claims include inline `[source: ...]` citations.
  - The date conflict is marked with a `> CONTRADICTION:` callout citing both files rather than silently overwritten.
  - Links to other pages use standard relative Markdown links (`[Page Name](./page-name.md)`) you can Ctrl/Cmd-click in VS Code.
- Open `knowledge/index.md`, the selected area index, and `knowledge/log.md`. The indexes link to the new area and topics; the log records the ingest.
- Open `inbox/` (now empty) and `system/raw/` (now holds the two original untouched files).

---

## Step 3: Ask across your notes with `brain-query`

1. In **Copilot Chat**, paste:

```text
Run brain-query: What is the current plan and budget for the quarterly offsite, where do my notes disagree, and what is still unresolved?
```

2. Read the answer in chat, then open the newly created Markdown file in `outputs/YYYY-MM-DD-...md`.

### What to check after query

- Every factual statement cites its source with `[source: ...]`.
- The file ends with two required sections:
  - `## What this is built on` — links back to the `knowledge/` pages and raw sources.
  - `## Gaps` — explicitly lists open questions (for example, dietary requirements and whether remote attendees join afternoon workshops) instead of guessing.
- `knowledge/log.md` stays unchanged for a read-only query. An `update` entry is added only if you approve filing synthesis back into `knowledge/`.
- Copilot asks before filing any new synthesis back into `knowledge/` — you decide yes or no.

---

## Step 4: Start and update a project with `brain-project`

Now track the offsite as an active project in `projects/`.

### 4a. Start the project

1. Paste:

```text
Run brain-project to start a new project called Quarterly Offsite.
```

2. Answer the short brief questions one at a time. Notice that if an answer is vague, Copilot pushes back once (or records *"I don't know yet"* under **Open questions**).
3. Review the draft `projects/quarterly-offsite/brief.md` and reply `save`.

### 4b. Record one update

1. Paste:

```text
Run brain-project to update Quarterly Offsite: Operations confirmed the proposed Thursday date in the sample venue email is final and vegetarian catering is booked. We still need to decide on hybrid streaming by Friday.
```

### Confirm document review

After reading the brief or dated update, say "The documents look correct." Copilot should list the document paths and ask whether to mark them as `reviewed`. Confirm to let Copilot change the status. It should leave raw notes and past log entries unchanged. You do not need to edit YAML by hand.

### What to check after project update

- `projects/quarterly-offsite/` contains `brief.md`, `log.md`, and a dated note `YYYY-MM-DD-....md` with `status: for_review`, or `status: reviewed` after you explicitly confirm the review-status change.
- `projects/quarterly-offsite/log.md` has the newest entry at the **top**, recording both **What changed** and **Why** (without editing the earlier entry).
- `projects/index.md` shows the updated date and headline.

---

## Step 5: Audit your brain with `brain-check`

1. Paste:

```text
Run brain-check across my Second Brain.
```

### What to check

- The report groups findings by `ERROR`, `WARN`, and `Suggested next`.
- It flags the unresolved `> CONTRADICTION:` in `knowledge/` without editing any file in `knowledge/` or `projects/`.
- It ends with the `system/limits.md` reminder: a clean structural check does **not** prove the facts are right — verify important claims directly in `system/raw/`.

---

## Step 6: Test `unslop` on a rough draft

`unslop` applies automatically when drafting notes in `outputs/`, `projects/`, and `knowledge/`. You can also invoke it directly on any text.

1. Paste:

```text
Use unslop to rewrite this stakeholder update in plain English:
"In today's fast-paced environment, it is important to note that we are leveraging holistic synergies to seamlessly streamline our quarterly offsite paradigm. Not only have we elevated venue alignment, but we are also fostering transformative outcomes across the broader landscape."
```

### What to check

- The rewrite leads with the real point, drops buzzwords (*leveraging, holistic, seamlessly, paradigm, landscape*), and keeps the tone clear and direct.

---

## Troubleshooting

- **Copilot does not recognize `brain-onboard`:** Open **Agent Customizations -> Installed** in VS Code and confirm `second-brain` is installed and enabled. Restart the Chat session if you just installed it.
- **Nested `AGENTS.md` rules are ignored:** Check `.vscode/settings.json` and confirm `"chat.useNestedAgentsMdFiles": true` is present.
- **Want to refresh your profile later?** Run `brain-onboard` again in the same folder. It checks for outdated template rules, summarizes `system/about.md`, and updates only what you approve.
- **Updated the plugin in an existing Second Brain?** Run `brain-onboard` again in that folder. It compares your instruction and system files against the latest templates and asks for approval before applying targeted updates.
