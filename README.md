# Android Audio Player

An offline-first Android media player built with **Kotlin**, **Jetpack Compose**, and **AndroidX Media3**, designed for seamless phone audio playback, **Android Auto** integration, and upcoming **on-demand video playback**.

## Core Goals & Features

- **Audio Playback (Implemented):**
  - Local audio scanning via `MediaStore` cached in **Room**
  - Library browsing (Tracks with alphabet fast-scroller, Albums, Artists), Search, and Playlists
  - Media3 `ExoPlayer` + `MediaLibraryService` foreground playback with system notifications
  - Playing queue management (play next, add to queue, reorder, remove), Shuffle & Repeat modes
  - Built-in Equalizer, Sleep Timer, Dark/Light theme toggle, and English + Hindi localization
- **Android Auto (In Progress):**
  - `MediaLibraryService` content browsing (`AudioPlaybackService`) and `CarAppService` (`AudioCarService`)
  - Expanding deep browsing (albums, artists, playlists), voice/media item resolution, and release host validation
- **Video Playback When Required (Planned):**
  - Extending the unified Media3 `ExoPlayer` stack to local videos on phone/tablet screens (`PlayerView` in Compose, Picture-in-Picture, optional background audio) while preserving strict audio-only driver safety on Android Auto

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Language & Build | Kotlin `2.0.0`, Gradle `8.9` (Kotlin DSL), AGP `8.7.2`, JDK `17` |
| SDK | `minSdk 24`, `targetSdk 35`, `compileSdk 35` |
| UI | Jetpack Compose (BOM `2024.05.00`), Material 3, Navigation Compose, Coil |
| Media & Auto | AndroidX Media3 `1.5.0` (`exoplayer`, `session`, `ui`, `common`), Car App `1.4.0` |
| DI & Persistence | Hilt `2.50` + KSP, Room `2.6.1`, DataStore Preferences `1.0.0`, WorkManager `2.9.0` |
| Logging & Tests | Timber `5.0.1` (`FileLoggingTree`), JUnit 4, MockK, Coroutines Test, Compose UI Test |

All dependency versions are managed centrally in [`gradle/libs.versions.toml`](gradle/libs.versions.toml).

## Getting Started

### Prerequisites
- JDK 17+
- Android SDK with API 35 (`platforms;android-35`, `build-tools;35.0.0`)

### Build & Test Commands

```bash
# Run JVM unit tests
./gradlew testDebugUnitTest

# Run Android Lint
./gradlew lintDebug

# Build debug APK
./gradlew assembleDebug
```

## AI-Assisted Development Setup

This repository follows modern AI-agent repository standards:
- [`AGENTS.md`](AGENTS.md) — Primary cross-tool instructions for AI coding agents (Antigravity, Android Studio Gemini, Codex, GitHub Copilot, Cursor, etc.)
- [`CLAUDE.md`](CLAUDE.md) & [`.github/copilot-instructions.md`](.github/copilot-instructions.md) — Compatibility pointers delegating to `AGENTS.md`
- [`.agents/skills/`](.agents/skills/) — Modular on-demand Agent Skills (progressive disclosure) for feature development, Media3/Android Auto/video playback, and verification/CI
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — Living architecture map, video/Auto design blueprint, and known technical debt
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — Prioritized milestones and current progress

## CI/CD

- **Local-First Verification & On-Demand CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)):** To conserve GitHub Actions free-tier minutes, CI does not run automatically on every PR or push. Run `./gradlew testDebugUnitTest`, `./gradlew lintDebug`, and `./gradlew assembleDebug` locally first and attach the verification results to the pull request description. Trigger **Android CI (On-Demand)** manually via `workflow_dispatch` whenever remote verification is needed.
- **CD ([`.github/workflows/cd.yml`](.github/workflows/cd.yml)):** Triggered **only on version tags matching `v*`** (e.g., `git tag v1.0.6 && git push origin v1.0.6`). Builds a signed release APK with `versionName` from the tag and publishes a GitHub Release automatically. Normal pushes and PR merges to `main` do not consume CD minutes.
