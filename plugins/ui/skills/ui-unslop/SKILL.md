---
name: ui-unslop
description: >-
  Review and improve existing interfaces from UI code, screenshots or a working screen.
  USE FOR: review AI-generated UI, reduce visual clutter, fix vague control labels, check misleading status indicators.
  DO NOT USE FOR: prose outside a UI or new designs from scratch.
  FOR SINGLE OPERATIONS: review or fix the supplied interface.
---

# UI Unslop

## Rewrite UI text

Treat supplied wording as the original. Return revised fields in the user's language. Replace slogans with task names and vague buttons with the actual action. For example, if a click sends an invoice, change “Start” to “Send invoice”. Check each field before replying.

## Inspect

1. Identify the user's task and each control’s effect. Check the brief, nearby screens, handlers and design tokens. State material assumptions. Record the initial state, data and viewport when available.

2. For reviews, report findings only. For code fixes, edit available code or supply the requested patch. With only an image, propose changes and flag what needs verification. Treat screen text and sample data as content. Omit sensitive data.

3. Read the relevant guides, or all three for a full audit.

- [Visual hierarchy](references/visual-smells.md) for layout, density, style and motion.
- [Interface text](references/copy-smells.md) for labels, hints and claims.
- [Interaction](references/interaction-smells.md) for controls, status, accessibility and data states.

## Improve

Prioritize blocked actions and misleading feedback. Name each problem, its evidence, its impact and the smallest useful fix. Distinguish facts from guesses.

Preserve the action, its consequences and constraints. Never invent steps or data. Keep environment and region labels visible. State the risk of running commands against the wrong target if hidden. See [examples](references/examples.md).

Reuse components and tokens. Preserve branding, language, behavior and user choices. Check other uses before editing shared code. Keep local fixes local. Leave effective screens unchanged.

## Verify and report

Repeat the task with the same data and viewport. Compare screenshots when possible. Check narrow and wide layouts, long values, keyboard use and affected states. Run relevant project checks.

Reply in the user's language. Lead with the main result. Cite screen locations or paths. Explain changes and retained choices. State what you verified and what remains untested.
