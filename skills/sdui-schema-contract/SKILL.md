---
name: sdui-schema-contract
description: Design versioned SDUI JSON schemas, discriminated component registries, fallback nodes, and strict runtime validation. Use when defining backend-to-client UI payloads, adding new widget types, or planning backward-compatible schema changes.
---

# SDUI: Schema, Versioning & Registry

## Workflow
1. Model every SDUI node as a discriminated union with required metadata: `id` (stable key), `type`, `schemaVersion`, `props`, and optional `actions`, `tracking`, and `children`.
2. Maintain a single source of truth for the contract (e.g., Zod/JSON Schema/Protobuf/OpenAPI) shared between backend generator and client renderer.
3. Enforce backward compatibility across app versions: add optional fields freely, never repurpose or remove active fields without a deprecation window and version gating (`minAppVersion` / capability flags).
4. Define explicit fallback behavior for unknown `type` or invalid `props` (skip node, render safe placeholder, or log warning without crashing the screen).

## Rules
- Keep server payloads declarative and layout-intent focused (tokens, variant names, semantic spacing), not raw arbitrary CSS/HTML injection.
- Never allow untrusted dynamic code evaluation (`eval`, raw inline scripts) inside SDUI payloads.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Node & Action Schema**
- **Versioning / Capability Rules**
- **Unknown-Node Fallback Policy**
- **Example Payload**
