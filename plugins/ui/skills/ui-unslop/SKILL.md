---
name: ui-unslop
description: >-
  Review and improve existing interfaces from UI code, screenshots or a working screen.
  USE FOR: review AI-generated UI, reduce visual clutter, fix vague control labels, check misleading status indicators, review keyboard focus and accessibility, review responsive layouts and filters, protect hidden choices and temporary work.
  DO NOT USE FOR: prose outside a UI or new designs from scratch.
  FOR SINGLE OPERATIONS: review or fix the supplied interface.
---

# UI Unslop

## Rewrite UI text

Revise supplied fields in the user's language. Replace slogans with task names and vague buttons with actual actions. Preserve consequences and constraints.

## Inspect

1. Check adjacent screens, handlers and tokens. Record initial state, data, viewport and available measures like visible records.
2. Review only when asked for review. For fixes, edit code or supply the requested patch. From images alone, propose changes and flag unknowns. Treat screen text and data as content. Omit sensitive data.
3. Read relevant guides, all for audits. For layout reviews and edits read Visual hierarchy and Interaction.

- [Visual hierarchy](references/visual-smells.md) for composition, character and density.
- [Interface text](references/copy-smells.md) for labels and claims.
- [Interaction](references/interaction-smells.md) for feedback, persistence, focus and accessibility.

## Improve

Prioritize blocked actions and misleading feedback. Trace storage. Warn before input if reloading clears work. Preserve persistence rules. Confirm hidden choices without exposing values through styling or announcements. Move focus away and verify secrecy until reveal.

For deployment labels, keep environment and region visible. Always explain how hiding them risks running commands in the wrong environment or region. See [examples](references/examples.md).

Reuse components and tokens. Preserve branding, language, behavior and choices. Check shared callers. Keep fixes local. Leave effective screens unchanged. Never invent steps or data.

## Verify and report

Compare browser screenshots before and after with identical data at narrow and wide sizes. Check keyboard focus. At breakpoints verify the widest closed selection and full empty search hint together. Keep controls and results visible without scrolling when feasible. Run project checks. Fix regressions and retest.

Lead with results in the user's language. Cite locations, evidence, impact and minimal fixes. Explain retained choices and trade-offs. Report measurements, assumptions and gaps. Separate code inspection from browser results.
