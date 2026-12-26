---
name: web-styling-tailwind-css-hygiene
description: Maintain clean Tailwind/CSS cascade layers, component variants, class composition, and zero specificity wars in web codebases. Use when authoring utility classes, refactoring messy class strings, or reviewing style PRs.
---

# Web Styling: Tailwind & Cascade Hygiene

## Workflow
1. Respect `@layer` ordering (`base`, `components`, `utilities`); avoid unlayered resets or `!important` overrides outside documented utility fixes.
2. Extract repeated multi-state UI patterns into typed variant helpers (e.g., `cva` or small component primitives) instead of copy-pasting long class strings.
3. Merge conditional/override classes cleanly with a deterministic resolver (e.g., `clsx` + `tailwind-merge`) so conflicting utilities resolve predictably.
4. Keep component-specific overrides minimal and explicit via props/data attributes rather than deep descendant selectors.

## Rules
- Never construct dynamic Tailwind class names via string interpolation (`bg-${color}-500`); use explicit maps or CSS variables.
- Flag dead/conflicting utility pairs and overly nested overrides.

## Output Template
- **Variant & Class Structure**
- **Cascade / Conflict Fixes**
- **Refactored Component Styles**
