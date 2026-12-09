[English](step-by-step-exercise.md) | [Polski](step-by-step-exercise.pl.md)

# Step-by-Step Exercise: Leave-Request Automation

This 15-minute exercise replays the live demo from the webinar *"AI Wrote the Requirements. Who Made the Decisions?"*. You can run it with the `decide-first` skills installed (VS Code Copilot, ChatGPT Project, or Microsoft Copilot) or with plain copy-paste prompts in any AI chat.

> **Data safety:** Use this fictional example first. When you try the method on your own company process, never paste personal data, client names, or confidential rates into a free chat.

---

## Part 1: The naive prompt ("Before")

Open a **fresh chat** without any skills attached and paste:

```text
We have 25 people in our company and we approve leave requests manually by email. Write a simple automation that approves leave requests automatically and keeps things tidy.
```

### What to notice
- AI produces a long, confident specification in seconds.
- Look closely for **silent decisions** you never made: tools you do not use (for example, Slack), approval rules that contradict each other, or ambiguous words like *"5 days"* (calendar or working days?) and *"employee"* (employment contract or B2B contractor?).

---

## Part 2: Clarify before building (`requirements-clarifier`)

Open a **new chat** with `decide-first` installed (or in your ChatGPT Project / Copilot with the skill files attached).

### Step 1: Stop AI and separate facts from questions

**With the skill:**
```text
Use requirements-clarifier on this brief:
"We have 25 people in our company and we approve leave requests manually by email. Write a simple automation that approves leave requests automatically and keeps things tidy."
```

**Without a skill (any chat):**
```text
Help me clarify this brief before work starts.
Do not write requirements or a solution design yet.

Brief:
"We have 25 people in our company and we approve leave requests manually by email. Write a simple automation that approves leave requests automatically and keeps things tidy."

Split your reply into three short sections:
1. Facts: only what is stated directly in the brief.
2. Assumptions you must not make without my approval.
3. At most 5 questions I must answer as the process owner before we write requirements.

Keep the whole reply under 15 lines, in plain business language, with no IT jargon.
```

### Step 2: Answer as the process owner

Reply with your own decisions (5 short points, including what is **out of scope**). Example answers:

```text
My decisions:
1. Auto-approve only requests up to 3 working days when at least 2 people remain in the department; everything else goes to the manager.
2. Covers planned annual leave for employees; sick leave and statutory leave are never blocked by the system.
3. B2B contractors log planned unavailability in the same calendar, with no approval needed.
4. Notifications go by email only (we do not use Slack).
5. Out of scope for this version: mobile app, payroll integration, and company-wide analytics.
```

### Step 3: Generate the half-page brief and 5 acceptance scenarios

- **With `requirements-clarifier`:** the skill produces the brief and 5 `Situation -> Expected outcome` scenarios automatically after Step 2.
- **Without a skill:** paste this prompt:

```text
Using only the given facts and my decisions, write a short brief for the contractor:
1. Goal in one sentence.
2. Business rules (short list).
3. Out of scope for this version.
4. Open questions that still need a decision.
5. 5 acceptance scenarios in `Situation -> Expected outcome` format (including at least 2 edge or conflict cases).

Fit sections 1 to 4 within half a page. Do not add new features or tools. Put anything missing under Open questions.
```

---

## Part 3: Audit like a hostile contractor (`hostile-contractor-review`)

Test the brief you just generated (or any real spec you already have).

**With the skill:**
```text
Use hostile-contractor-review on the brief above.
```

**Without a skill (any chat):**
```text
Read this document like a literal, hostile contractor.
List:
1. Contradictions between items or sections (quote both fragments).
2. Single ambiguous trap words (for example, "days", "leave", "employee", "automatically", "immediately") that can be read two ways, with one concrete clash example.
3. Silent assumptions (tools, roles, thresholds, or exceptions not stated explicitly).
4. 3 things that can break in the first month of operation.

Do not rewrite the document. Point out gaps and owner decisions only.
```

### What to check
- Did the review catch edge cases you missed (for example, public holidays, cancelling an already approved request, or two people submitting at the exact same minute)?
- Decide which gaps actually matter for v1, update the brief, and move the rest to **Out of scope**.

---

## Try it on your own work on Monday

Take one real request, ticket, or vendor brief you are about to send. Replace sensitive names/numbers with placeholders, run **Part 2** and **Part 3**, and compare the result with your original draft.
