# AGENTS.md

Guidance for AI coding agents working in **AndroidAudioPlayer** (`com.vikas.androidaudioplayer`).

## Project Vision

A modern, offline-first Android media player built with Jetpack Compose and AndroidX Media3:
- **Audio playback (implemented):** Local library scanning, playlists, queue management, shuffle/repeat, sleep timer, 5/10-band equalizer, background playback with system media notifications.
- **Android Auto (in progress):** `MediaLibraryService` browsing + `CarAppService` templates; must strictly comply with driver-distraction guidelines.
- **Video playback when required (planned):** Unified Media3/ExoPlayer playback extended to local video files on phone/tablet screens, while enforcing audio-only / driving-safe behavior on Android Auto.

## Tech Stack & Versions

Source of truth: [gradle/libs.versions.toml](gradle/libs.versions.toml) and [app/build.gradle.kts](app/build.gradle.kts).

- **Language & Build:** Kotlin `2.0.0`, AGP `8.7.2`, Gradle `8.9` (Kotlin DSL), JVM target `17`
- **SDK:** `minSdk = 24`, `targetSdk = 35`, `compileSdk = 35`
- **UI:** Jetpack Compose (BOM `2024.05.00`), Material 3, Navigation Compose `2.7.6`, Coil `2.5.0`
- **Media:** AndroidX Media3 `1.5.0` (`exoplayer`, `session`, `ui`, `common`)
- **Automotive:** AndroidX Car App Library `1.4.0` (`androidx.car.app:app`)
- **DI & Codegen:** Hilt `2.50` + KSP `2.0.0-1.0.21` (do **not** introduce `kapt`)
- **Persistence:** Room `2.6.1`, DataStore Preferences `1.0.0`
- **Background & Logging:** WorkManager `2.9.0` (`hilt-work`), Timber `5.0.1` (`FileLoggingTree`)
- **Tests:** JUnit 4 (`4.13.2`), MockK `1.13.8`, `kotlinx-coroutines-test` `1.7.3`, Compose UI Test (`androidTest`)

## Commands (Run from Repository Root)

```bash
# Run all JVM unit tests (fast primary check)
./gradlew testDebugUnitTest

# Run a single unit test class
./gradlew testDebugUnitTest --tests "com.vikas.androidaudioplayer.util.FormatterTest"

# Run Android Lint
./gradlew lintDebug

# Verify debug APK compiles and packages cleanly
./gradlew assembleDebug
```

> [!IMPORTANT]
> **Free-tier CI/CD policy:**
> - [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs **on demand only (`workflow_dispatch`)** — not on every PR or push. Run all checks locally before opening/merging a PR and attach the local verification summary to the PR description.
> - [`.github/workflows/cd.yml`](.github/workflows/cd.yml) runs **only when a version tag matching `v*`** (e.g., `v1.0.6`, `v1.1.0`) is pushed. Never push version tags unless intentionally cutting a signed GitHub Release. Always develop on a feature branch and open a PR against `main`.

## Repository Map

```text
app/src/main/java/com/vikas/androidaudioplayer/
├── domain/        # Pure models, repository interfaces, use cases (no Android UI deps)
├── data/          # Room DB/DAOs/entities, mappers, LocalMediaSource, repository impls
├── di/            # Hilt modules (DatabaseModule, RepositoryModule)
├── service/
│   ├── playback/  # AudioPlaybackService (MediaLibraryService), PlaybackController, Equalizer, SleepTimer
│   ├── auto/      # AudioCarService, AudioCarSession, MainCarScreen
│   └── scanner/   # MediaScannerWorker (HiltWorker)
├── presentation/  # Compose screens, reusable components, theme, ViewModels, NavigationGraph
└── util/          # Formatter, FileLoggingTree
```

Deep references (read on demand):
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Current architecture, Android Auto & video design, and known technical debt
- [docs/ROADMAP.md](docs/ROADMAP.md) — Prioritized milestones for audio, Android Auto, video playback, and testing
- [docs/PRD.md](docs/PRD.md) — Historical initial specification (note: partially drifted from implemented code)
- [tasks.md](tasks.md) — High-level implementation checklist

## On-Demand Skills

Activate the matching skill under `.agents/skills/` before making non-trivial changes:
- **`.agents/skills/android-feature-development/SKILL.md`** — Adding screens, ViewModels, Room entities, repositories, use cases, localization, and unit tests.
- **`.agents/skills/media3-audio-video-auto/SKILL.md`** — Modifying playback, Media3 sessions, notifications, Android Auto browsing/templates, or implementing video playback.
- **`.agents/skills/android-verify-and-ci/SKILL.md`** — Running builds, lint, tests, Room schema checks, and diagnosing CI/CD issues.

## Coding Standards & Guardrails

1. **Dependency Management:** Declare all versions, libraries, and plugins in `gradle/libs.versions.toml`. Never hardcode version strings in `app/build.gradle.kts`.
2. **Annotation Processing:** Use `ksp(...)` exclusively; never add `kapt`.
3. **Architecture Boundaries:** Keep `domain/` free of Compose/Room/Android framework dependencies where possible. Expose immutable `StateFlow` from `@HiltViewModel`s using `SharingStarted.WhileSubscribed(5000)`.
4. **Compose & Material 3:**
   - Preserve the custom dark-first brand theme (`dynamicColor = false` in `AndroidAudioPlayerTheme`).
   - Provide `key` on `LazyColumn`/`LazyVerticalGrid` items and `contentDescription` on interactive icons.
   - Use `stringResource(...)` for user-visible strings and update **both** `app/src/main/res/values/strings.xml` and `app/src/main/res/values-hi/strings.xml`.
5. **Logging:** Use `Timber` (`Timber.d`, `Timber.e`, etc.); never use `android.util.Log` or `println`.
6. **Database Safety:** Increment `AppDatabase` version and provide an explicit Room `Migration` for schema changes; keep exported Room schemas under `app/schemas/` in sync.
7. **Android Auto & Video Safety:** Never display video surfaces or distraction-unsafe controls on Android Auto while driving. Reuse Media3 `ExoPlayer` and `MediaLibraryService` for unified audio/video playback, with graceful audio-only fallback when connected to a car head unit or backgrounded.
8. **Security & Secrets:** Never commit `*.jks`, `*.keystore`, `github_secrets.txt`, or `local.properties`. Do not weaken `HostValidator` beyond debug/DHU testing.
9. **Official Android Docs:** When fetching documentation from `developer.android.com`, append `.md` to the URL (or send `Accept: text/markdown`) for concise Markdown output.

## Definition of Done

Before finishing any code change:
1. Add or update unit tests in `app/src/test/` (using `MainDispatcherRule`, MockK, and `UnconfinedTestDispatcher` for `WhileSubscribed` flows).
2. Run checks **locally first**: `./gradlew testDebugUnitTest` and `./gradlew lintDebug` (plus `./gradlew assembleDebug` when touching manifests, resources, DI, or build files).
3. Attach the local verification results summary directly to the pull request description (GitHub Actions CI is manual/on-demand only).
4. Update `docs/ARCHITECTURE.md` or `docs/ROADMAP.md` if architecture, schema, or milestone status changed.
