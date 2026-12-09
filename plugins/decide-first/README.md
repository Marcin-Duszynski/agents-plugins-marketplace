[English](README.md) | [Polski](README.pl.md)

# Decide First (`decide-first@agents-plugins-marketplace`)

Stop AI from making silent business decisions for you. This plugin separates facts from assumptions, limits clarifying questions to 5, writes a half-page brief with acceptance scenarios, and audits finished specs like a hostile contractor.

> **Data safety:** Never paste personal data, client names, or confidential rates into a free consumer chat. Use a business plan with zero data retention and a DPA for real data, or replace sensitive details with generic placeholders (for example, "a 6-person support team", "B2B contractor").

## What is an Agent Skill?

An Agent Skill is a reusable instruction folder (`SKILL.md` plus optional helper files in `references/`) that teaches an AI assistant a repeatable process. Instead of retyping long prompts, you install or attach the skill once and call it by name.

Treat these two skills as a **starting point**. Try them on the exercise below, see how they behave, and then adapt them to your own team's process.

## Skills in `decide-first`

| Skill | Use when |
|---|---|
| `requirements-clarifier` | Turning a short idea or request into a clear brief with owner decisions and 5 acceptance scenarios (`Situation -> Expected outcome`) |
| `hostile-contractor-review` | Auditing an existing spec, PRD, or vendor order for contradictions, ambiguous trap words, silent assumptions, and month-one failure risks |

Both skills are written in English and automatically **reply in the language of your input** (for example, Polish input gets Polish output).

---

## How to use it

> **Important for manual uploads (ChatGPT, Microsoft Copilot, Claude):** Each skill consists of **both** `SKILL.md` **and** its `references/` folder (`references/guide.md` or `references/red-flags.md`). Always upload **all files including the `references/` content** — skipping `references/` reduces output quality on longer specifications.

### Path A: VS Code / GitHub Copilot (recommended, 1-click install)

1. Open **VS Code** and open **Agent Customizations** (`Chat: Open Agent Customizations`).
2. Go to **Browse -> Configure Marketplaces -> Add Marketplace** and enter:

```text
Marcin-Duszynski/agents-plugins-marketplace
```

3. Find **decide-first** (`decide-first@agents-plugins-marketplace`) and click **Install**.
4. In Copilot Chat, call either skill directly (for example: *"Use requirements-clarifier on this brief: ..."*).

### Path B: ChatGPT (Projects)

1. Download the `plugins/decide-first/skills/` folder from this repository.
2. In ChatGPT, create a new **Project**, open the **Sources** tab -> **Add sources**, and upload **all 4 skill files (including `references/`)**:
   - `skills/requirements-clarifier/SKILL.md`
   - `skills/requirements-clarifier/references/guide.md`
   - `skills/hostile-contractor-review/SKILL.md`
   - `skills/hostile-contractor-review/references/red-flags.md`
   *(Note: when uploading the second `SKILL.md`, ChatGPT shows a **"File already exists"** dialog. Click **Upload anyway** — ChatGPT keeps and reads both files. Alternatively, rename them beforehand to `requirements-clarifier-SKILL.md` and `hostile-contractor-review-SKILL.md` so you can tell them apart in Sources.)*
3. Open **Project actions (`⋯`) -> Project settings -> Instructions**, paste the text below, and click **Save**:

```text
You are an assistant for business requirements, process descriptions, automations, and software specifications. Work strictly according to the skills uploaded in this project's files.

Rules:
1. Reply in the same language the user writes in.
2. Use plain business language. Avoid technical jargon unless the user uses it first.
3. Never jump straight to writing a full specification, architecture, or solution from a short request.
4. Do not invent features, tools, roles, or integrations the user did not state.
5. Keep replies short and clear, without long intros or summaries.

Selecting a skill from project files:
- When the user wants to clarify or write requirements, an automation brief, a process description, or a software spec (or explicitly names `requirements-clarifier`), read `requirements-clarifier` (`SKILL.md`) first and follow it step by step. Read `guide.md` from `references/` only for longer documents or when selecting questions and acceptance scenarios.
- When the user pastes a finished document and asks for a review, gap audit, contradiction check, or hostile contractor review (or explicitly names `hostile-contractor-review`), read `hostile-contractor-review` (`SKILL.md`) first and follow it without rewriting the document. Read `red-flags.md` from `references/` for longer specs or complex processes.
- If the user asks to inspect a skill, show its text unchanged.
```

### Path C: Microsoft Copilot or any other AI chat

- **With file upload:** Attach **all files of one skill at a time, including its `references/` folder** (`SKILL.md` + `references/guide.md` for `requirements-clarifier`, or `SKILL.md` + `references/red-flags.md` for `hostile-contractor-review`), then ask Copilot to follow the attached skill instructions.
  - **Important for Microsoft 365 Copilot:** Do **not** attach two files named `SKILL.md` in the same message — Copilot silently replaces the first one with no warning. Attach one skill at a time, or rename the files first (`requirements-clarifier-SKILL.md`, `hostile-contractor-review-SKILL.md`). Uploading from your device also saves a copy to your OneDrive.
- **Without file upload:** Use the plain 4-step copy-paste prompts in the [Step-by-Step Exercise](docs/step-by-step-exercise.md) — they work in any chat with zero setup.

---

## Hands-on exercise

Follow the [Step-by-Step Exercise](docs/step-by-step-exercise.md) (~15 minutes) to replay the 25-person leave-request example from the webinar and try the 4-step method on your own process.
