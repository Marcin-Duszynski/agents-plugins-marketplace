---
name: brain-query
description: Answer questions from knowledge/ with source citations, mark outside knowledge explicitly, and save substantial answers to outputs/ with What this is built on and Gaps sections.
---

# Brain Query

Answer questions using the compiled wiki in `knowledge/`, cite every claim, and name what the brain does not know.

Answer in the language the user asks in.

## When to use

- The user asks a question across their compiled notes in `knowledge/`
- The user wants a briefing, synthesis, or comparison built from ingested sources
- The user asks what their Digital Brain is missing on a topic

## Workflow

### 1. Read the map first

Read `knowledge/AGENTS.md`, then `knowledge/index.md` and relevant `knowledge/<area>/index.md` files to locate topic pages. Include any indexed legacy root-level pages. Read only the pages that bear on the question (plus any linked pages needed to check contradictions).

### 2. Draft a cited answer

- Apply the `unslop` skill so the answer is plain, active, and direct.
- Attach `[source: file-name.md]` to every claim drawn from `knowledge/`.
- Surface any `> CONTRADICTION:` markers found on the source pages instead of hiding them.
- **Outside knowledge:** If you add general context not present in `knowledge/`, label it explicitly as *Outside knowledge (not in your Digital Brain):*.
- If `knowledge/` has nothing relevant, say so clearly rather than inventing citations.

### 3. Save substantial answers to `outputs/`

For any non-trivial answer (briefing, comparison, cross-note synthesis, or decision support), save it to `outputs/YYYY-MM-DD-<kebab-case-slug>.md` with these required sections:

```markdown
# <Question or Title>

[Cited answer]

## What this is built on
- [Page Name](../knowledge/<area>/page-name.md) (`source-file.md`)

## Gaps
- [Specific questions, missing evidence, or unresolved contradictions the brain could not answer]
```

Never leave `## Gaps` blank; if there are no obvious gaps, state what assumptions remain unverified or only backed by a single source.

### 4. Offer opt-in file-back

If the query produced a useful new synthesis or comparison across multiple pages, ask:

> Want me to file this synthesis back into `knowledge/` as a new page or update an existing page?

Follow the area structure rules in `knowledge/AGENTS.md` and update affected indexes. Write back to `knowledge/` **only after the user explicitly agrees**, and log that write as an `update` in `knowledge/log.md`.

## Hard constraints

- Never invent a `[source: ...]` citation. Every citation must match a real source recorded in `knowledge/`.
- Never edit files in `system/raw/`.
- Leave `knowledge/log.md` unchanged for read-only queries. Append an `update` entry to `knowledge/log.md` only when the user approves writing synthesis back into `knowledge/`.
- Never file a query answer back into `knowledge/` without user approval.
