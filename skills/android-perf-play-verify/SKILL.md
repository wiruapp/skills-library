---
name: android-perf-play-verify
description: Optimize Android Compose performance, R8/ProGuard shrinking, startup latency, APK/AAB size, and Play Store pre-launch verification. Use before releasing, profiling jank, or fixing build/lint errors.
---

# Android Kotlin: Performance & Play Verification

## Workflow
1. Profile/review Compose stability (`@Immutable`/`@Stable`, avoiding unstable lambdas/lists in hot `LazyColumn` items) and add `contentType` + `key` on lazy lists.
2. Enable R8 minification and resource shrinking (`isMinifyEnabled = true`, `isShrinkResources = true`) in release builds with explicit keep rules for reflection/serialization.
3. Check cold startup cost: defer non-critical SDK init out of `Application.onCreate()` (use App Startup / lazy init).
4. Verify target API level, permissions declaration, edge-to-edge rendering, and data safety disclosures for Google Play compliance.
5. Run verification gates: `./gradlew ktlintCheck detekt lintDebug testDebugUnitTest bundleRelease`.

## Rules
- Never add blanket `-keep class ** { *; }` rules in ProGuard just to silence R8 errors.
- Report concrete lint/R8 warnings instead of suppressing them globally.

## Output Template
- **Performance / Startup Improvements**
- **R8 & Bundle Size Checks**
- **Verification Commands & Results**
- **Play Compliance / Remaining Risks**
