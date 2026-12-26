---
name: devsecops-supply-chain-deps
description: Review dependency additions, lockfile integrity, CVE/SCA triage, transitive risk, and registry/packaging trust across npm, Gradle, and extensions. Use before adding packages, upgrading SDKs, or responding to advisories.
---

# DevSecOps: Dependencies & Supply Chain

## Workflow
1. Justify every new dependency: check maintenance health, bundle/binary weight, license compatibility, and whether native/std tooling already solves it.
2. Require exact/pinned versions or verified lockfiles (`package-lock.json`/`pnpm-lock.yaml`, Gradle lockfiles/version catalogs) with integrity hashes.
3. Triage advisories by exploitability: separate reachable runtime CVEs from dev-only/unreachable transitive alerts; verify upstream patches and breaking changes.
4. Audit install/build lifecycle scripts (`postinstall`, custom Gradle/Maven plugins, extension/VSIX bundles) for unexpected network calls or obfuscation.

## Rules
- Do not recommend unpinned `latest` tags or `--force`/`--legacy-peer-deps` workarounds without explaining the risk and rollback path.
- Flag major/SDK upgrades that affect store policies, API levels, or SSR/runtime compatibility.

## Output Template
- **Dependency Verdict (Adopt / Defer / Reject)**
- **SCA & Lockfile Findings**
- **Upgrade & Rollback Plan**
- **Verification Checks**
