---
name: nextjs-types-null-guards
description: Eliminate any/non-null assertions, handle null/undefined explicitly, and use discriminated unions and runtime parsers at external boundaries in Next.js. Use when typing API payloads, URL search params, forms, or generics.
---

# Next.js: Types, Null Guards & Boundary Parsing

## Workflow
1. Parse untrusted inputs at the boundary (`searchParams`, `FormData`, JSON bodies, third-party APIs, DB rows) before assuming their shape.
2. Model mutually exclusive states with discriminated unions (e.g., `status: 'idle' | 'loading' | 'success' | 'error'`) instead of boolean explosion (`isLoading`, `isError`, `hasData`).
3. Prefer explicit narrowing (`if (val == null)`, `Array.isArray`, `in`, type predicates) over `?.` masking real bugs silently.
4. Derive derived types from a single source of truth (`z.infer`, `typeof X`, `ComponentProps<typeof Comp>`) to prevent drift.

## Rules
- Avoid `any`; if unavoidable during migration, isolate with `unknown` + comment + `TODO` ticket.
- Avoid `!` non-null assertions unless immediately preceded by a guard or invariant assertion that proves non-nullability.
- Keep `Record<string, T>` lookups safe: handle `undefined` when `noUncheckedIndexedAccess` is active or using `Map`.

## Output Template
- **Boundary Schemas & Unions**
- **Narrowing & Null-Safety Fixes**
- **Type Drift / Assertion Cleanup**
