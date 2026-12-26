---
name: sec-appsec-secrets-auth
description: Audit and harden authentication, authorization, CSRF/XSS/SSRF vectors, secret handling, and .env boundaries in web and mobile apps. Use when adding endpoints, auth flows, webhooks, or security reviews.
---

# Security: AppSec, Secrets & Auth

## Workflow
1. Enforce fail-closed authz checks on every protected route, action, RPC, and storage policy (verify ownership/role server-side, never client-side).
2. Check secret hygiene: no hardcoded tokens, no private keys in bundles/repos, no unencrypted `.env` commits; use `.env.example` + secret managers/runtime injection (e.g., SOPS/Infisical/Doppler/Vault) and scoped rotation.
3. Validate input & egress: parameterized queries, HTML/Markdown sanitization, `HttpOnly`/`Secure`/`SameSite` cookies, webhook signature + timestamp verification, and SSRF allowlists on outbound URLs.
4. Minimize data exposure: project only needed columns, redact PII/tokens from logs, and enforce CORS + CSP/security headers.

## Rules
- Never suggest disabling TLS verification, CORS wildcards on credentialed endpoints, or committing fallback secrets as defaults.
- Distinguish confirmed vulnerabilities (`BLOCKER`) from hardening recommendations (`ADVISORY`).
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Findings (Severity, Location, Vector)**
- **Secret & Env Boundary Check**
- **Remediation Steps**
- **Verification / Regression Test**
