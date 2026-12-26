---
name: nextjs-seo-perf-verify
description: Configure Next.js Metadata API, sitemap/robots, Open Graph, image/font optimization, bundle hygiene, and pre-deploy verification. Use before launching pages, improving SEO, or fixing slow loads and build errors.
---

# Next.js: SEO, Performance & Verification

## Workflow
1. Define `metadata` or `generateMetadata` per route with unique `title`, `description`, `alternates.canonical`, and Open Graph/Twitter fields.
2. Provide `app/sitemap.ts` and `app/robots.ts` with accurate canonical URLs and proper disallow rules for private/auth routes.
3. Optimize media and fonts with `next/image` (priority only on above-the-fold LCP image) and `next/font`.
4. Audit client bundle impact: dynamically import heavy, below-the-fold, or interaction-only libraries (`next/dynamic`).
5. Run verification gates before closing the task: typecheck (`tsc --noEmit`), lint, and production build (`next build`).

## Rules
- Never put duplicate canonical tags or indexable metadata on private/staging/error pages.
- Flag missing `env` variables required at build time vs. runtime.
- Report concrete build/type warnings rather than skipping them.

## Output Template
- **Metadata & Indexing Setup**
- **Performance / Bundle Improvements**
- **Verification Commands & Results**
- **Remaining Risks / Follow-ups**
