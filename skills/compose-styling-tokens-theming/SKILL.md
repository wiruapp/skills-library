---
name: compose-styling-tokens-theming
description: Structure Material 3 design tokens, ColorScheme, Typography, Shapes, spacing scales, and light/dark/dynamic theming in Jetpack Compose. Use when setting up app themes or unifying brand visuals.
---

# Compose Styling: Tokens & Material 3 Theming

## Workflow
1. Separate primitive palette values from semantic Material 3 roles (`primary`, `surface`, `onSurface`, `surfaceVariant`, `outlineVariant`, `error`) and custom `CompositionLocal` tokens (spacing, radii, semantic status colors).
2. Support light/dark themes cleanly via `isSystemInDarkTheme()` + user override preference; gate Android 12+ dynamic color intentionally to preserve brand consistency.
3. Define a clear `Typography` scale (`Display`, `Title`, `Body`, `Label`) respecting system font scaling (`sp` for text, `dp` for layout).
4. Keep icons/monograms crisp with vector drawables (`ImageVector`) tinted via `LocalContentColor` / semantic roles.

## Rules
- Never hardcode raw `Color(0xFF...)` inside feature composables when a theme token exists.
- Never rely on color alone to convey status (pair with icon, text label, or border).
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Token & ColorScheme Mapping**
- **Typography / Shape Scale**
- **Theme Implementation Snippet**
- **Contrast & Dark-Mode Check**
