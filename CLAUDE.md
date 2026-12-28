# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

IoTFlow Android: the mobile client for the IoTFlow self-hosted IoT platform (dashboard, widgets with device control, devices, n8n automations, alerts). Native Android, Kotlin, Jetpack Compose with Material 3, OkHttp and kotlinx.serialization, single `:app` module, Gradle Kotlin DSL. The backend is the IoTFlow web app (repo `alfredang/iotplatform`, Auth.js cookie sessions); the default server is `https://iot.tertiaryinfotech.com` and the user can point the app at another instance. The iOS twin is at `/Users/alfredang/projects/tertiary/mobile/iOS/iotplatformapp`; this app mirrors its layers.

## Identity (do not change)

- `applicationId` `com.tertiaryinfotech.iotflowapp`; `namespace` and Kotlin package `com.tertiaryinfotech.iotflow`. They differ on purpose.
- Until 28 Dec 2026 the build used `com.tertiaryinfotech.iotflow` as its applicationId, which Google Play does not hold (the listing is `com.tertiaryinfotech.iotflowapp`). Do not change it back.
- Published on the corporate Google Play account only.
- Current version: `versionName` 1.1, `versionCode` 2. minSdk 24, target and compile SDK 36.

## Commands

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export ANDROID_HOME="$HOME/Library/Android/sdk"

./gradlew :app:assembleDebug     # app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:lintDebug
./gradlew :app:bundleRelease     # app/build/outputs/bundle/release/app-release.aab, needs keystore.properties
```

There are no tests: no `app/src/test` or `app/src/androidTest`, and no test dependencies in `app/build.gradle.kts`. There is no `scripts/` folder and no release script. To exercise the UI without a backend, use "Explore demo" on the sign-in screen.

## Architecture

All non-UI code is flat in `app/src/main/java/com/tertiaryinfotech/iotflow/`; screens are in `ui/`.

- Start-up: `MainActivity.onCreate` calls `Store.init(applicationContext)` then `ApiClient.init()` before `setContent`. Both are singletons with `lateinit` fields, so nothing may touch them earlier.
- `Store` wraps the SharedPreferences file `iotflow`: `serverURL` (default `AppConfig.DEFAULT_SERVER`), `demoMode`, and the serialized cookies. The server URL is runtime configuration edited in `ui/ServerSettings.kt` (reachable from both the login and settings screens); it is not a BuildConfig field and there are no flavours.
- `ApiClient` (object) is the whole network layer. Login replicates the browser Auth.js credentials flow: `GET /api/auth/csrf`, then a form `POST /api/auth/callback/credentials`, then `GET /api/auth/session` to confirm. `PersistentCookieJar` stores the session cookie in SharedPreferences so the session survives restarts. Every data method is a `suspend` function on `Dispatchers.IO` that returns `DemoData` when `Store.demoMode` is true and otherwise calls the server. Request bodies are built with `org.json.JSONObject`; responses are decoded with kotlinx.serialization into the `@Serializable` classes in `Models.kt`. Failures surface as `ApiException` with a user-facing message.
- `SessionViewModel` is the only ViewModel. It holds `AuthState` (`Loading`, `SignedOut`, `SignedIn`) as a `StateFlow`; `ui/RootScreen.kt` switches between a spinner, `LoginScreen` and the four tabs (Dashboard, Devices, Automations, Settings) on that state. Tabs are a saved Int index; `navigation-compose` is a declared dependency but no `NavHost` is used.
- Screens call `ApiClient` directly from `LaunchedEffect` or a remembered coroutine scope and keep results in local Compose state. `ui/WidgetsSection.kt` polls per widget (5 s for values, 10 s for chart history) and writes virtual pins with `ApiClient.setCommand`.
- `AlertNotifier` is polled every 30 s from `RootScreen` while signed in and the app is open. It posts a local notification for each new `ACTIVE` alert in the dashboard summary. There is no push service.
- `DemoData` holds canned devices, widgets, automations and an in-memory pin state. It backs the demo entry point used for Play review.

Config and secrets:

- `keystore.properties` at the repo root (gitignored) with keys `storeFile`, `storePassword`, `keyAlias`, `keyPassword`. `storeFile` is resolved relative to the repo root and points into `keystore/` (gitignored). The `release` signing config exists only when the file is present.
- `local.properties` holds only `sdk.dir`. No BuildConfig fields are used.
- Versions are declared inline in `build.gradle.kts` and `app/build.gradle.kts` (no version catalog): AGP 8.9.2, Kotlin 2.0.21, Compose BOM 2024.12.01, OkHttp 4.12.0. Gradle wrapper 8.14.3. Core library desugaring is enabled (`java.time` is used with minSdk 24).

## Gotchas

- Any new `ApiClient` method must add the `if (Store.demoMode) return ... DemoData` branch, or demo mode (and Play review, which relies on it) will hit the network and fail.
- The JSON decoder is lenient (`ignoreUnknownKeys`, `coerceInputValues`, `explicitNulls = false`) and model fields have defaults. Keep new fields in `Models.kt` nullable or defaulted so an older or newer server does not break decoding.
- `AlertNotifier` keeps its seen-set in memory: the first poll after start only primes it, so alerts that are already active never notify, and nothing is delivered while the app is closed.
- `POST_NOTIFICATIONS` is requested at runtime in `RootScreen` on API 33 and later; if it is denied the app stays silent by design.
- The manifest does not enable cleartext traffic, so a self-hosted server URL must be `https`.
- `ApiClient.deleteAccount` (`DELETE /api/account`) exists for the store account-deletion policy. Keep the Settings entry point.
- Release has `isMinifyEnabled = false`. `app/proguard-rules.pro` already carries kotlinx.serialization keep rules for this package if minification is turned on.
- `play-assets/STORE_LISTING.md` is out of date (it describes version 1.0 and predates in-app account deletion). `README.md` and `CHANGELOG.md` are current. Review sign-in details live in Play Console (App access), never in the repo.
- The loose `*.md` and `*.png` files in the repo root (`appaccess.md`, `closed.png` and similar) are Play Console working notes listed in `.gitignore`. They are not part of the project.
