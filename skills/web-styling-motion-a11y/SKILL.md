---
name: web-styling-motion-a11y
description: Craft subtle CSS transitions, focus indicators, hit targets, and reduced-motion fallbacks for accessible web interfaces. Use for menus, modals, drawers, buttons, and interactive feedback.
---

# Web Styling: Motion & Accessibility

## Workflow
1. Animate compositor-friendly properties (`transform`, `opacity`) with short, purposeful durations; avoid animating layout-triggering properties (`width`, `height`, `top`, `left`) on large trees.
2. Always provide `@media (prefers-reduced-motion: reduce)` fallbacks (disable non-essential travel/bounce while keeping state clarity).
3. Enforce accessible focus styles (`:focus-visible`) and adequate interactive hit targets (around 44x44px touch ergonomics where practical).
4. Guard pointer/hover-only effects so touch and keyboard users still get clear active/selected states.

## Rules
- Never remove focus outlines globally (`outline: none`) without a high-contrast `:focus-visible` replacement.
- Keep backdrop/blur and shadow stacks lightweight on lower-end mobile GPUs.

## Output Template
- **Interaction & Timing Plan**
- **A11y & Reduced-Motion Rules**
- **Implementation Snippet**
