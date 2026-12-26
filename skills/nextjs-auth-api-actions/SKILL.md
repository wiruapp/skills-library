---
name: nextjs-auth-api-actions
description: Build secure authentication, cookie/token synchronization, middleware/route guards, Route Handlers, and Server Actions in Next.js. Use when handling logins, SSR sessions, mutations, or external backend API calls.
---

# Next.js: Auth, API Routes & Server Actions

## Workflow
1. Store session/access tokens in `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`) cookies so SSR, Route Handlers, and browser requests stay synchronized.
2. Validate every input in Server Actions and Route Handlers with a schema validator (e.g., Zod) before touching a database or external API.
3. Re-verify authentication and authorization inside **every** Server Action and API handler—never rely solely on middleware or client UI hiding.
4. Return structured, predictable results (`{ ok, data, error }`) instead of throwing raw backend errors to the client.
5. Trigger targeted cache invalidation (`revalidatePath` / `revalidateTag`) after successful mutations.

## Rules
- Do not trust `NEXT_PUBLIC_*` variables for secrets; reserve `NEXT_PUBLIC_` strictly for public client config.
- Avoid storing long-lived sensitive tokens in `localStorage` when SSR needs access.
- Handle token refresh, 401 redirects, and upstream timeouts gracefully with no infinite redirect loops.

## Output Template
- **Auth & Token Flow**
- **Validation & Error Contract**
- **Mutation / Handler Implementation**
- **Security & Revalidation Checklist**
