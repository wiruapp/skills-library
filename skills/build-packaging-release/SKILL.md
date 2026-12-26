---
name: build-packaging-release
description: Harden production builds, code signing, artifact verification, environment separation, and release checklists for web bundles, mobile binaries (AAB/APK), and extensions (VSIX). Use before cutting a release or fixing build failures.
---

# Build & Release: Packaging Hygiene

## Workflow
1. Enforce reproducible builds: clean working tree/lockfile verification, explicit target/SDK versions, deterministic flags, and separate staging vs. production configs.
2. Protect signing & artifacts: isolate keystores/signing certs in secure CI/local vaults (never in repo), verify checksums/hashes, and strip debug symbols/source maps from public exposure as appropriate.
3. Run pre-release gates: clean build, typecheck, bundle/size delta check, migration/backward-compatibility check, and smoke test on target runtime.
4. Prepare release notes & rollback: map changes to version/changelog, note breaking/config shifts, and keep previous known-good artifact/tag ready.

## Rules
- Never bypass signature, lint, or type errors for a release artifact without an explicit documented waiver.
- Separate code defects from environment/signing/quota failures when diagnosing broken builds.

## Output Template
- **Build Target & Config Matrix**
- **Signing & Artifact Checks**
- **Pre-Release Verification**
- **Rollback & Changelog Notes**
