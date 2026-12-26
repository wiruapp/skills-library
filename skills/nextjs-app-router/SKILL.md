---
name: Next.js App Router
description: Best practices for Next.js App Router, Server Components, and Server Actions.
tags:
  - nextjs
  - react
  - typescript
---

# Next.js App Router

Use this skill when building or refactoring Next.js applications using the `app/` directory.

## Guidelines
- Default to React Server Components (`app/**/page.tsx`, `layout.tsx`); only add `'use client'` when hooks, event handlers, or browser APIs are required.
- Keep data fetching on the server and pass serializable props down to Client Components.
- Validate all Server Action inputs with Zod before mutating state or calling the database.
- Use `loading.tsx` and `error.tsx` boundaries for graceful streaming and error handling.
