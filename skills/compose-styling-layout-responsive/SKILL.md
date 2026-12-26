---
name: compose-styling-layout-responsive
description: Build adaptive Jetpack Compose layouts using WindowSizeClass, Row/Column/Box/LazyGrid, weights, and WindowInsets without clipping or overflow on phones, foldables, and tablets. Use for responsive screens, cards, and sheets.
---

# Compose Styling: Layout & Responsiveness

## Workflow
1. Design compact-first (phone portrait) and adapt using `WindowSizeClass` (`Compact`, `Medium`, `Expanded`) for list-detail panes, navigation rails, or multi-column grids.
2. Apply edge-to-edge padding properly with `Scaffold` `innerPadding` and `WindowInsets` (`statusBars`, `navigationBars`, `ime`).
3. Use `weight(1f)` + `maxLines`/`TextOverflow.Ellipsis` on text inside `Row` so long localized strings never push action icons off-screen.
4. Use intrinsic sizing sparingly (`IntrinsicSize.Min`/`Max`) and avoid deeply nested scrolling containers in the same direction.

## Rules
- Avoid fixed `height(X.dp)` on text containers that clip when users enable large system fonts.
- Reserve aspect ratios (`aspectRatio(...)`) for async images to prevent layout jumps.

## Output Template
- **WindowSizeClass & Layout Strategy**
- **Insets & Overflow Handling**
- **Composable Implementation**
- **Font-Scale & Tablet Check**
