---
name: sdui-schema-contract
description: Design versioned SDUI JSON schemas, sealed Kotlin component models, fallback nodes, and strict runtime parsing. Use when defining backend-to-Android UI payloads or planning backward-compatible widget changes.
---

# SDUI: Schema, Versioning & Registry (Android Kotlin)

## Workflow
1. Model every SDUI node as a Kotlin `@Serializable` sealed interface/class with required metadata: `id` (stable key), `type`, `schemaVersion`, `props`, and optional `actions`, `tracking`, and `children`.
2. Configure `kotlinx.serialization` with `ignoreUnknownKeys = true` and explicit unknown-type fallback deserialization so older app versions never crash on new backend widgets.
3. Enforce backward compatibility across app versions: add optional fields freely, gate new widget types with `minAppVersion` / capability headers sent by the client.
4. Keep server payloads declarative (semantic tokens, variant names, spacing enums), not raw layout hacks or executable code.

## Rules
- Never crash the whole screen on an unrecognized `type` or missing optional field; degrade gracefully and log telemetry.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Node & Action Schema (Kotlin)**
- **Versioning / Capability Rules**
- **Unknown-Node Fallback Policy**
- **Example JSON Payload**
