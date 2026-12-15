# Visual hierarchy

| Signal | Investigate | Change and verify |
|---|---|---|
| Small numbered labels above headings | Does the label identify a step, environment or record? | Remove repeated category names. Check that the user can still locate the current step. Keep identifiers useful for support or comparison. |
| Cards inside cards | Which boundaries group independent actions or selectable items? | Replace redundant frames with spacing or headings. Keep meaningful groups. Check that each action still belongs to the correct record. |
| Every block has equal weight | What must the user find first? Do they compare many rows or focus on one item? | Give the main task enough space. Align comparable values. Check how much useful data fits before scrolling. Keep dense views for expert work. |
| Purple glow, gradients or a cream background with editorial type | Compare the screen with the product palette, audience and adjacent screens. Does the treatment hide content or conflict with established styles? | Restore the relevant product tokens. Keep deliberate brand colors and type. Check text contrast and focus against the full background. |
| Repeated icons, emoji or animated decoration | Does each mark distinguish actions, show progress, express brand tone or compete for attention? | Keep useful cues and use the existing icon family. Remove distracting repetition. Check accessible names, reduced motion and recognition without color. |

## Visual character

Before styling, decide where the eye should land, what to read next and which detail belongs to this product. Use the existing design system. For a plain prototype, choose a visual direction from the task and audience.

- Give the primary interaction a distinctive shape, surface or typographic detail. Repeat that detail sparingly in a related state. For example, a sound editor can use the waveform shape on its selection handles. Keep secondary controls quiet.
- Build a clear type scale. Vary size and weight by role, align baselines and use tabular figures for comparable numbers. Check long titles and labels at phone width.
- Choose a coherent palette. Use contrast to separate the work area from its surroundings. Reserve strong accents for emphasis and keep status colors meaningful. Make hover, focus and disabled states distinct without revealing hidden information.
- Align related elements to shared edges. Use tighter spacing within groups and more space between them. On wide screens, use the space for related content. On phones, keep the primary action in reach.

Inspect the full screen at a glance, then check details at actual size. If every section competes, reduce secondary contrast. If the screen looks interchangeable with an unrelated app, refine the main interaction. Compare both initial and completed states. Keep task information, focus and results visible.

## Clipping and density

- Inspect the narrowest supported width and a typical phone width. Try long translations and zoom. Check hints and keep labels visible after typing.
- Size each select for its widest option in the actual font, plus padding and the arrow. For adjacent filters, reserve space for the full search hint and native clear button too. Let fields wrap when their minimum widths plus gaps no longer fit. At the narrowest two-column width, close the menu with the widest option selected and clear the search. Check the last character in both fields. Repeat just below the breakpoint. A page can fit while a native select cuts off text. Without a browser, allow intrinsic sizing and flag the check as pending.
- For short tasks, check the bottom edge of the last action before scrolling, both initially and after input. If controls drop below the viewport, group them with the input ahead of secondary content. Trim large headings and gaps before shrinking controls. Keep warnings visible and preserve the logical Tab order.
- For lists, count complete records above the fold and check whether the first action is fully visible. If fewer fit, remove excess spacing or repeated content first. Preserve readable text, usable targets and reading order. Keep necessary horizontal scrolling local to wide content such as data tables.
