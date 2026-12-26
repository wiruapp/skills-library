---
name: nextjs-variables-const-immutability
description: Enforce const-first declarations, immutability, narrow scoping, explicit naming, and safe env variable usage in Next.js/TypeScript. Use during code authoring, refactoring, or PR reviews.
---

# Next.js: Variables, `const` & Immutability

## Workflow
1. Default to `const` for every binding; only use `let` when a variable is genuinely reassigned within a tight scope (e.g., accumulator or retry counter), and never use `var`.
2. Treat props, state, arrays, and objects as immutable: prefer `map`/`filter`/`reduce`, spread copies, or `structuredClone` over in-place mutation of shared references.
3. Keep declarations close to their first use and narrow scope inside `if`/blocks so dead or stale variables cannot leak.
4. Use `as const` for fixed option lists, route maps, action enums, and discriminated union literals so TypeScript infers exact literal types.
5. Validate environment variables once in a central config module (`env.ts`) and keep `process.env` reads out of deep UI components.

## Rules
- Do not shadow outer variables (`error`, `data`, `id`, `session`) inside nested callbacks or blocks.
- Avoid `const` on mutable collections without communicating immutability (`ReadonlyArray<T>`, `Readonly<T>`, or `Object.freeze` for static lookup tables).
- Prefer guard clauses and early returns over mutating a `let result` flag across branches.
- Never use `NEXT_PUBLIC_` for private keys, signing secrets, or service-role credentials.

## Output Template
- **Binding & Immutability Changes**
- **Literal / Config Typing (`as const` / `env`)**
- **Refactored Snippet**
- **Shadowing & Leak Checks**
