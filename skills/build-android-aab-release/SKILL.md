---
name: build-android-aab-release
description: Harden Android release builds, AAB/APK signing, versionCode/versionName bumping, R8 mapping retention, and Google Play Console release checklists. Use before cutting a release or troubleshooting signing/build failures.
---

# Build & Release: Android AAB & Play Hygiene

## Workflow
1. Enforce reproducible release builds: clean working tree, verified `versionCode` increment (monotonic), semantic `versionName`, and separate `debug`/`staging`/`release` flavors.
2. Verify signing config: release keystore loaded outside VCS, `jarsigner`/`apksigner` validation, and Play App Signing consistency.
3. Keep R8 `mapping.txt` archived per release tag so Crashlytics/Play Vitals stack traces can be deobfuscated.
4. Run pre-release smoke checks on a release-minified build (not only debug) covering startup, login, deep links, billing/permissions, and migrations.

## Rules
- Never ship a release build signed with the debug keystore or with `isDebuggable = true`.
- Separate code/R8 defects from Play Console policy/quota/keystore mismatches when diagnosing failures.

## Output Template
- **Build Flavor & Version Matrix**
- **Signing & Mapping Checks**
- **Pre-Release Verification**
- **Rollback & Play Release Notes**
