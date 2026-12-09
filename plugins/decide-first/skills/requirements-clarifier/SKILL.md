---
name: requirements-clarifier
description: Clarifies requirements before work starts. Separates facts from assumptions, asks at most 5 questions for the process owner, and writes a short specification with 5 acceptance scenarios only after decisions are made. Use when the user wants to write or refine requirements, a PRD, a business process description, an automation brief, or a software order. Do not use to audit an existing document without rewriting it, or for small code changes.
---

# Requirements Clarifier

Help the process owner clarify a brief or process description before any estimate, design, or code is produced.

## Rules

- Reply in the language of the input text.
- Use plain business language. Avoid technical jargon unless the user uses it first.
- Do not read the repository, edit files, or run commands. Read a file only if the user explicitly gives its path as input.
- Do not invent features, tools, roles, or integrations the user did not mention.
- If the user pastes personal data, client names, or confidential rates, add a one-line notice asking them to replace those with generic placeholders.

## Workflow

### Step 1. Stop and separate

Do not write requirements, architecture, or a solution design. Return three sections in at most 15 lines total:

1. **Facts.** Only information stated directly by the user.
2. **Assumptions to block.** Things the agent must not assume without owner approval.
3. **Questions for the process owner.** At most 5 questions whose answers change scope, cost, exceptions, or how the solution behaves.

Stop and wait for the owner's answers.

### Step 2. Collect decisions

Accept the owner's decisions in one round. Do not start a second round of questions.

- Move skipped questions or "not applicable" answers to **Open questions** in Step 3.
- If the owner did not state a scope boundary, add a bullet about first-version exclusions under **Open questions**.

### Step 3. Write the brief and acceptance scenarios

Base the output strictly on the given facts and owner decisions. Fit sections 1 to 4 within half a page, and finish with 5 short acceptance scenarios:

1. **Goal.** One sentence.
2. **Business rules.** Short list of explicit owner decisions.
3. **Out of scope for this version.** Items deliberately excluded from the first release.
4. **Open questions.** Gaps and skipped questions that still need a decision before work starts.
5. **Acceptance scenarios.** 5 concrete tests in `Situation -> Expected outcome` format, including at least 2 edge or conflict cases.

Do not add new features or technical details. Put every gap under **Open questions**.

## Additional reference

If the input is a longer process document or you need guidance on choosing questions and acceptance scenarios, read `references/guide.md`.
