---
name: web-styling-layout-responsive
description: Build resilient responsive layouts using CSS Grid, Flexbox, container queries, logical properties, and intrinsic sizing without horizontal overflow or layout shift. Use for page shells, cards, tables, and mobile viewports.
---

# Web Styling: Layout & Responsiveness

## Workflow
1. Design mobile-first (360px-390px) up to desktop viewports; use logical properties (`inline-size`, `padding-inline`, `margin-block`) for RTL/LTR resilience.
2. Pick the right layout primitive: CSS Grid for 2D page/card matrices, Flexbox for 1D alignment/toolbars, container queries (`@container`) for reusable components.
3. Prevent overflow traps: set `min-width: 0` / `min-height: 0` on flex/grid children containing truncated text, code blocks, or tables.
4. Reserve space for async media, embeds, and skeletons (`aspect-ratio` or explicit dimensions) to keep CLS near zero.

## Rules
- Avoid fixed pixel heights on text containers that clip or overlap on larger font sizes.
- Put wide tables and `<pre>` blocks in dedicated horizontal scroll containers with clear visual cues.
- Do not use negative-margin hacks to patch broken parent padding when gap/alignment fixes the root cause.

## Output Template
- **Layout Primitives Chosen**
- **Breakpoint & Container Behavior**
- **CSS / Utility Implementation**
- **Overflow & CLS Checks**
