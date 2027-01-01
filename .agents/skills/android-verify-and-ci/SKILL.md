---
name: android-verify-and-ci
description: >-
  Use this skill when building, running unit tests, checking Android Lint,
  verifying Room schemas, diagnosing Gradle/KSP/Hilt failures, or modifying
  GitHub Actions CI/CD workflows in AndroidAudioPlayer.
---

# Verification, Debugging & CI/CD

## 1. Standard Verification Sequence

Run from repository root:

```bash
# 1. JVM Unit tests (JUnit 4 + MockK + Coroutines Test)
./gradlew testDebugUnitTest

# 2. Android Lint static checks
./gradlew lintDebug

# 3. Full debug APK compilation & packaging (catches manifest, resource, Hilt/KSP wiring)
./gradlew assembleDebug
```

Run a single targeted unit test during iteration:
```bash
./gradlew testDebugUnitTest --tests "com.vikas.androidaudioplayer.data.mapper.AudioMapperTest"
```

## 2. Where Reports Live

- **Unit test HTML report:** `app/build/reports/tests/testDebugUnitTest/index.html`
- **Unit test XML results:** `app/build/test-results/testDebugUnitTest/`
- **Android Lint reports:** `app/build/reports/lint-results-debug.html` and `.xml`
- **Exported Room schemas:** `app/schemas/com.vikas.androidaudioplayer.data.local.database.AppDatabase/`

## 3. Common Failure Modes & Fixes

- **KSP / Hilt compilation errors:** Verify the dependency uses `ksp(...)` (not `kapt`) in `app/build.gradle.kts` and that `@HiltAndroidApp`, `@AndroidEntryPoint`, or `@HiltViewModel` annotations match Hilt's rules.
- **Room schema / migration errors:** Ensure `AppDatabase` version was bumped when entities changed and `app/schemas/` contains the latest schema JSON.
- **WorkManager `@HiltWorker` crash:** Note that `MediaScannerWorker` uses `@HiltWorker`; `AudioPlayerApp` must implement `Configuration.Provider` with `HiltWorkerFactory` (and disable the default `WorkManagerInitializer` in `AndroidManifest.xml`) before scheduling `MediaScannerWorker`.
- **Gradle JVM / SDK issues:** CI uses JDK 17 (`temurin`); `app/build.gradle.kts` compiles with `sourceCompatibility`/`targetCompatibility = VERSION_17` and `compileSdk = 35`. Ensure `ANDROID_HOME` (or `local.properties` `sdk.dir`) points to an SDK with `platforms;android-35` and `build-tools;35.0.0`.

## 4. CI/CD Workflows (Free-Tier Friendly)

- **Local-First Verification (Default):** Always run `testDebugUnitTest`, `lintDebug`, and `assembleDebug` locally before opening or merging a PR, and paste the concise results summary into the PR's **Local Verification Results** section.
- **CI (`.github/workflows/ci.yml`):** Configured for **on-demand execution only (`workflow_dispatch`)** to avoid burning GitHub Actions free-tier minutes on every PR/push. Trigger manually (e.g., on `main` or a branch) only when remote verification is specifically needed.
- **CD (`.github/workflows/cd.yml`):** Triggered **only on version tags matching `v*`** (e.g., `git tag v1.0.6 && git push origin v1.0.6`). Derives `versionName` from the tag (stripping `v`) and `versionCode` as `MAJOR * 10000 + MINOR * 100 + PATCH` (falling back to `github.run_number` for non-semver tags), builds the signed release APK, and publishes a GitHub Release.
  - Only push a `v*` tag when intentionally cutting a release after local verification passes on `main`.
  - Never commit `*.jks`, `*.keystore`, `github_secrets.txt`, or `local.properties`.
