---
name: devsecops-gradle-supply-chain
description: Review Gradle dependencies, Version Catalogs (libs.versions.toml), lockfiles, CVE/SCA triage, and SDK/plugin trust in Android Kotlin projects. Use before adding libraries or upgrading AGP/Kotlin/Compose.
---

# DevSecOps: Gradle Dependencies & Supply Chain

## Workflow
1. Justify every new dependency: check maintenance health, APK/method-count/binary size impact, license compatibility, and whether Jetpack/stdlib already solves it.
2. Centralize versions in `gradle/libs.versions.toml` and pin exact versions (no `+` dynamic versions); enable Gradle dependency verification/lockfiles where appropriate.
3. Triage CVEs/advisories by runtime reachability in release artifacts (`debugImplementation` vs `implementation`).
4. Audit custom Gradle plugins and repositories (`mavenCentral()`, `google()` over unknown HTTP/personal Maven repos) and keep AGP/Kotlin/Compose BOM aligned.

## Rules
- Never use dynamic `+` versions or insecure `http://` Maven repositories.
- Flag SDK upgrades that raise `minSdk` or affect Google Play Target API / Data Safety requirements.

## Output Template
- **Dependency Verdict (Adopt / Defer / Reject)**
- **Version Catalog & SCA Findings**
- **Upgrade & Rollback Plan**
- **Verification Checks**
