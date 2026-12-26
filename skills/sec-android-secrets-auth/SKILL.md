---
name: sec-android-secrets-auth
description: Audit and harden Android app security: exported components, Intent/deep-link validation, WebView safety, network security config, Keystore storage, and secret hygiene. Use during security reviews or before Play releases.
---

# Security: Android AppSec, Secrets & Auth

## Workflow
1. Check `AndroidManifest.xml`: set `android:exported="false"` on internal activities/services/receivers/providers; validate every incoming Intent and deep-link URI/scheme/host.
2. Check secret hygiene: no hardcoded API private keys, signing keystores, or service-account JSONs in repo/APK; fetch sensitive credentials server-side or inject scoped keys via CI secret managers.
3. Enforce TLS via `network_security_config.xml` (`cleartextTrafficPermitted="false"` in release); never install trust-all `X509TrustManager` or permissive `HostnameVerifier`.
4. Harden `WebView`: disable JS/file access unless strictly needed, avoid `addJavascriptInterface` on untrusted origins, and restrict allowed URLs.
5. Verify runtime permissions (least privilege) and disable backups (`allowBackup="false"` or strict backup rules) for sensitive auth data.

## Rules
- Never suggest disabling SSL verification or committing `.jks`/`.keystore` files or passwords into Git.
- Distinguish confirmed vulnerabilities (`BLOCKER`) from hardening advice (`ADVISORY`).
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Findings (Severity, Component, Vector)**
- **Manifest & Secret Hygiene Check**
- **Remediation Steps**
- **Verification / Regression Test**
