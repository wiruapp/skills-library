---
name: nextjs-ui-forms-state
description: Build responsive, accessible UI components, multi-field forms, loading skeletons, and URL/client state in Next.js. Use when creating dashboards, tables, modals, filters, or interactive flows.
---

# Next.js: UI, Forms & State

## Workflow
1. Keep shareable state (search, filters, pagination, sorting, tabs) in URL search params so links remain bookmarkable and SSR-friendly.
2. Separate server state from ephemeral UI state (modals, toggles, draft inputs).
3. Build forms with clear field-level validation, disabled/pending submit states, and accessible labels (`htmlFor`, `aria-invalid`, `aria-describedby`).
4. Handle all 4 UI states explicitly: **loading**, **empty**, **error (with retry)**, and **populated**.
5. Ensure keyboard navigation, visible focus states, and mobile-first responsive layouts.

## Rules
- Keep components focused and composable; extract repeated layout/logic instead of nesting deeply.
- Avoid layout shift (CLS): reserve dimensions for images (`next/image` with `width`/`height` or `fill` + aspect container) and skeletons.
- Do not add heavy client state libraries unless local state + URL params + Server Actions are clearly insufficient.

## Output Template
- **Component & State Placement**
- **UI States Covered**
- **Implementation Code**
- **Accessibility & Responsive Check**
