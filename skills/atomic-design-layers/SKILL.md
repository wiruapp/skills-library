---
name: atomic-design-layers
description: Enforce Atomic Design component boundaries (atoms, molecules, organisms, templates, pages) in Next.js/React so UI remains composable, predictable, and free of prop/fetch bloat. Use when creating new components, refactoring UI folders, or reviewing component PRs.
---

# Atomic Design: Component Layers

## Workflow
1. Classify each component before writing code:
   - **Atoms**: indivisible primitives (button, badge, input, icon wrapper, divider, label) with styling/accessibility variants and zero domain fetching.
   - **Molecules**: small functional groups combining atoms (search input + clear button, form field + error text, stat chip) with minimal local UI state.
   - **Organisms**: self-contained sections combining molecules/atoms (navbar, data table, modal drawer, filter bar, release card) owning section-level workflows.
   - **Templates**: page-skeleton layouts defining slots, grids, sidebars, and responsive regions without hardcoded production data.
   - **Pages**: route entry points (`page.tsx` / RSC) wiring real data, auth/session boundaries, metadata, and templates.
2. Enforce downward composition: pages -> templates -> organisms -> molecules -> atoms.
3. Keep domain/API/session coupling out of atoms and molecules; pass explicit props or typed callbacks instead.

## Rules
- Never put route-level data fetching or auth checks inside atoms or molecules.
- Do not force artificial splitting: if a molecule only exists for one organism and has no reuse value, keep it co-located until a second consumer appears.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Layer Assignment & Rationale**
- **Folder / File Placement**
- **Props & Boundary Notes**
