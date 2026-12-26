---
name: nextjs-app-router-architecture
description: Implement Next.js App Router pages, layouts, Server Components (RSC), Client Components, and data fetching/caching. Use when building new routes, migrating from CSR to SSR, or debugging hydration and caching behavior.
---

# Next.js: App Router & Rendering Architecture

## Workflow
1. Default every component to a **Server Component**; add `'use client'` only at the smallest leaf needing state, effects, browser APIs, or event handlers.
2. Choose rendering strategy explicitly per route:
   - Static/SSG or ISR (`revalidate`) for public, rarely changing content.
   - Dynamic SSR (`no-store` / cookies / headers) for personalized or auth-gated pages.
3. Colocate loading (`loading.tsx`), error (`error.tsx`), and empty/not-found (`not-found.tsx`) boundaries per route segment.
4. Keep data fetching on the server close to where it is consumed; avoid `useEffect` fetch chains for initial page loads.
5. Pass only serializable props from Server Components to Client Components.

## Rules
- Never leak server-only secrets, tokens, or DB clients into Client Components; use `server-only` guards on sensitive modules.
- Guard browser-only globals (`window`, `document`, `localStorage`) or isolate them inside client effects/components to prevent hydration mismatches.
- Use `Promise.all` or Suspense streaming for independent async requests to avoid waterfalls.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Rendering Strategy & Route Boundary**
- **Server vs. Client Split**
- **Implementation Notes / Code**
- **Hydration & Caching Checks**
