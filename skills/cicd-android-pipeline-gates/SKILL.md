---
name: cicd-android-pipeline-gates
description: Design and harden Android CI/CD pipelines (GitLab CI, GitHub Actions) with Gradle caching, secret scanning, lint/detekt/tests, signed AAB builds, and gated Play uploads. Use when editing CI configs or fixing flaky builds.
---

# CI/CD: Android Pipeline & DevSecOps Gates

## Workflow
1. Order stages to fail fast: secret scan + `ktlint`/`detekt` -> `lintDebug` + unit tests -> release AAB/APK build -> Play internal track upload (protected/manual gate for production).
2. Protect signing secrets: inject keystore (base64/secure file) and passwords via masked, protected CI variables; clean up decoded keystores in `after_script`/`always` blocks.
3. Optimize Gradle CI speed: cache Gradle wrapper/dependencies keyed by `libs.versions.toml` + `build.gradle.kts`, pass `--no-daemon`, and set explicit job timeouts.
4. Archive build artifacts (`.aab`, mapping files `mapping.txt` for R8 deobfuscation) with defined expiry.

## Rules
- Never echo keystore passwords, service-account JSONs, or full env dumps in CI logs.
- Use pinned Docker image tags (JDK/Android SDK) instead of mutable `latest` tags.

## Output Template
- **Stage DAG & Quality Gates**
- **Signing & Secret Controls**
- **Gradle Cache & Runtime Optimizations**
- **Pipeline Diff / Config**
