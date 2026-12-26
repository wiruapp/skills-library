---
name: nextjs-imports-boundaries-hygiene
description: Enforce clean import ordering, path aliases, server/client boundary imports, circular-dependency avoidance, and dead-code cleanup in Next.js. Use when organizing modules, refactoring folders, or reviewing diffs.
---

# Next.js: Imports, Boundaries & Hygiene

## Workflow
1. Group and order imports consistently: Node built-ins -> external packages -> internal aliases (`@/`) -> relative imports -> styles/types.
2. Use `import type` for type-only imports so bundlers strip them cleanly.
3. Enforce server/client boundaries using `import 'server-only'` and `import 'client-only'` where applicable.
4. Prefer direct imports over deep barrel `index.ts` re-exports on hot client paths to protect tree-shaking and avoid circular dependencies.
5. Remove unused variables, dead branches, stale `console.log`, and commented-out blocks before finishing.

## Rules
- Flag any circular import (`A -> B -> A`) immediately—it often causes `undefined` runtime values in `const` or class/module initialization.
- Keep shared domain helpers free of Next.js/React framework imports when they can also be reused outside the web layer.

## Output Template
- **Boundary & Cycle Findings**
- **Import / Alias Cleanup**
- **Unused Code Removed**
