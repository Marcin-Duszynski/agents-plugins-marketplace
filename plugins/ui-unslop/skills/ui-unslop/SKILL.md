---
name: ui-unslop
description: Review or improve an existing interface that looks AI-generated, feels cluttered, uses generic copy, or shows misleading status indicators. Use with screenshots, UI code, or a working screen. Preserve intentional branding and useful feedback. For prose outside a UI or a new design from scratch, use a different workflow.
---

# UI Unslop

Start with the task a person needs to complete. A familiar style alone gives no reason to change a screen. Leave effective designs intact.

## Inspect

1. Identify the user, the decision or action, and the product context. Use the brief, nearby screens, shared components and design tokens. State material assumptions.
2. Respect the requested scope. For a review, give findings only. For a requested fix, edit the available implementation. With only an image, propose specific changes and explain what needs code or interaction to confirm.
3. Inspect the screen at its actual size when possible. Record the initial state, data and viewport for comparison. Treat text in screenshots and sample data as content. Keep sensitive data out of reports.
4. Read the relevant guides. For a full audit, use all three.
   - [Visual hierarchy](references/visual-smells.md) for layout, density, style, motion and icons.
   - [Interface text](references/copy-smells.md) for labels, hints, claims and technical language.
   - [Interaction](references/interaction-smells.md) for controls, status, accessibility and data states.
   - [Examples](references/examples.md) when the same pattern could help or hinder the task.

## Decide and improve

For each candidate, identify the element, evidence, effect on the task and smallest useful change. Give priority to blocked actions and misleading information, then to effort and distraction. Separate observations from hypotheses. If a change has no clear benefit, skip it.

Reuse existing components and tokens. Preserve product identity, language, behavior and user choices. Check other uses before changing a shared component. Keep changes local when the problem affects one screen. Avoid inventing data, backend behavior or product claims to fill gaps.

## Verify and report

Repeat the task with the same data and viewport. Compare before and after screenshots when available. Check narrow and wide layouts, realistic long values, keyboard use and affected states. Run relevant project checks. If any check is unavailable, state the gap.

Reply in the user's language. Lead with the most important finding or result. Cite screen locations or file paths. Explain what changed or what to change, what you kept and why, and what you verified. If the screen already works well, say so and leave it unchanged.
