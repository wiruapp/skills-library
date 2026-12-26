---
name: atomic-design-compose-layers
description: Enforce Atomic Design component boundaries (atoms, molecules, organisms, templates, screens) in Jetpack Compose so UI stays composable, previewable, and free of ViewModel/repo coupling. Use when creating or refactoring UI packages.
---

# Atomic Design: Compose Layers

## Workflow
1. Classify each composable before writing code:
   - **Atoms**: indivisible primitives (button, badge, text field, icon wrapper, divider) styled via Material 3 tokens with zero domain logic.
   - **Molecules**: small functional groups combining atoms (search bar, form field + error helper, stat chip, avatar + label).
   - **Organisms**: self-contained sections (top app bar, filter bar, release card, pedigree node card, bottom sheet content).
   - **Templates**: screen-skeleton layouts defining `Scaffold`, slots, grids, and adaptive panes without hardcoded production data.
   - **Screens (Pages)**: navigation route entry points wiring `ViewModel`, `UiState`, effects, and templates.
2. Enforce downward composition: screens -> templates -> organisms -> molecules -> atoms.
3. Keep `@Preview` functions working on atoms, molecules, organisms, and templates using lightweight fake data.

## Rules
- Never pass `ViewModel`, Hilt/Koin injection, or repository calls into atoms or molecules.
- Do not force artificial splitting when a helper only serves one organism; co-locate it until a second consumer appears.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Layer Assignment & Rationale**
- **Package / File Placement**
- **Preview & Boundary Notes**
