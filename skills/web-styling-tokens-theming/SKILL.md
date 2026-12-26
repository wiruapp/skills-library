---
name: web-styling-tokens-theming
description: Structure design tokens, CSS custom properties, semantic color roles, dark/light themes, and typography scales for web apps. Use when setting up Tailwind/CSS themes, avoiding hydration theme flicker, or unifying brand styling.
---

# Web Styling: Tokens & Theming

## Workflow
1. Separate primitive values (palette, spacing, radii) from semantic tokens (`--bg-surface`, `--text-primary`, `--border-subtle`, `--accent-primary`).
2. Support light/dark/system themes via CSS variables and a single `data-theme` or class attribute; prevent flash-of-wrong-theme (FOUC) on SSR.
3. Define fluid/consistent typography scales (`rem`, `clamp()`, tabular numerals for counters/tables) and explicit z-index layers.
4. Keep brand/monogram assets crisp across surfaces (flat geometric marks, proper `currentColor` handling for monochrome icons, clean contrast).

## Rules
- Avoid hardcoding raw hex values inside feature components when a semantic token exists.
- Never rely on color alone to convey status (pair with icon, label, or border).
- Verify contrast ratios for text, focus rings, and disabled states before finishing.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Token Mapping**
- **Theme & Hydration Notes**
- **Stylesheet / Config Snippet**
- **Contrast & Surface Check**
