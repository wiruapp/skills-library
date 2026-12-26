---
name: compose-styling-motion-a11y
description: Craft purposeful Jetpack Compose animations, haptic/ripple feedback, content descriptions, TalkBack semantics, and touch targets. Use for transitions, dialogs, drawers, buttons, and interactive lists.
---

# Compose Styling: Motion & Accessibility

## Workflow
1. Prefer lightweight state animations (`AnimatedVisibility`, `animateContentSize`, `animateColorAsState`, `Crossfade`) with short, crisp curves; avoid heavy per-frame allocations inside `drawBehind`/`Canvas`.
2. Ensure interactive touch targets meet minimum 48x48dp (`minimumInteractiveComponentSize()` / padding).
3. Provide meaningful `contentDescription` on informative icons/images and `null` on purely decorative ones; use `semantics(mergeDescendants = true)` on composite cards/rows.
4. Respect system animator duration scales / reduced motion preferences where custom loops or shimmer effects run.

## Rules
- Never leave clickable icon-only buttons without a `contentDescription`.
- Keep blur/elevation/shadow stacks lightweight on lower-end Android devices.

## Output Template
- **Animation & Timing Plan**
- **TalkBack & Touch-Target Rules**
- **Implementation Snippet**
