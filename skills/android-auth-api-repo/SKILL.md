---
name: android-auth-api-repo
description: Build secure authentication, token refresh, EncryptedSharedPreferences/Keystore/DataStore storage, Retrofit/Ktor clients, and offline-first repositories in Android Kotlin. Use for logins, API layers, or session sync.
---

# Android Kotlin: Auth, API & Repository

## Workflow
1. Store sensitive session tokens using Android Keystore-backed encryption (never plaintext `SharedPreferences` or logs).
2. Centralize HTTP clients (Ktor/OkHttp/Retrofit) with explicit timeouts, auth header interceptor, and single-flight token refresh (`Mutex` or `Authenticator`).
3. Map network DTOs to clean domain models at the repository boundary; never leak Retrofit/Ktor response objects into UI.
4. Handle offline/cache policy explicitly (single source of truth with Room/DataStore + refresh strategy).
5. Enforce coroutine cancellation safety (never swallow `CancellationException`).

## Rules
- Never log `Authorization` headers, cookies, refresh tokens, or PII in release builds (`HttpLoggingInterceptor.Level.NONE` in prod).
- Handle 401 session expiry gracefully without infinite refresh loops.
- Keep API base URLs and feature flags separated by build flavor (`debug`, `staging`, `release`).

## Output Template
- **Auth & Token Storage Flow**
- **Repository & Mapper Contract**
- **Client / Refresh Implementation**
- **Security & Cancellation Checklist**
