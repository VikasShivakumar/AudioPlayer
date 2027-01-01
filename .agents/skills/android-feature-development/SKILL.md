---
name: android-feature-development
description: >-
  Use this skill when adding or modifying features, Compose screens, ViewModels,
  Room entities/DAOs, repositories, Hilt bindings, navigation routes, localization,
  or unit tests in the AndroidAudioPlayer codebase.
---

# Android Feature Development

Follow this end-to-end procedure when implementing features in `com.vikas.androidaudioplayer`.

## 1. Respect Layer Boundaries

Place files in the established Clean Architecture packages under `app/src/main/java/com/vikas/androidaudioplayer/`:

1. **`domain/`** — Pure Kotlin models (`domain/model/`), repository interfaces (`domain/repository/`), and single-responsibility use cases (`domain/usecase/`). Keep Compose and Room imports out of `domain/`.
2. **`data/`** — Room entities (`data/local/database/entity/`), DAOs (`data/local/database/dao/`), query projections (`data/local/database/model/`), extension mappers (`data/mapper/`), `LocalMediaSource`, and repository implementations (`data/repository/`).
3. **`di/`** — Bind repository interfaces with `@Binds @Singleton` in `RepositoryModule`; provide Room DB and DAOs in `DatabaseModule`.
4. **`presentation/`** — Screens (`presentation/ui/screens/`), reusable components (`presentation/ui/components/`), routes (`presentation/navigation/Screen.kt` + `NavigationGraph.kt`), and `@HiltViewModel` classes (`presentation/viewmodel/`).

## 2. Database & Preference Changes

- **Room schema changes:**
  1. Update entities/DAOs and increment `version` in `AppDatabase`.
  2. Add an explicit `Migration(oldVersion, newVersion)` and register it in `DatabaseModule.provideAppDatabase(...)`. Do not rely on destructive migrations for user playlists/library metadata.
  3. Build/test so KSP writes the updated schema JSON into `app/schemas/com.vikas.androidaudioplayer.data.local.database.AppDatabase/<version>.json` and commit that JSON file.
- **User preferences:** Add typed `Preferences.Key` entries in `UserPreferencesRepositoryImpl` (DataStore) and expose `Flow<T>` + `suspend fun` setters on `UserPreferencesRepository`.
- **MediaStore queries:** Prefer `ContentUris.withAppendedId(...)` content URIs for new media queries rather than deprecated `MediaStore.*.DATA` file paths.

## 3. Compose UI, Navigation & Localization

- **ViewModels:** Expose `StateFlow` with `SharingStarted.WhileSubscribed(5000)` (or `MutableStateFlow` exposed as `asStateFlow()`). Never leak `MutableStateFlow` publicly.
- **Theme:** Use `MaterialTheme.colorScheme` and `MaterialTheme.typography` tokens from `presentation/ui/theme/`. Keep `dynamicColor = false` in `AndroidAudioPlayerTheme`.
- **Performance & Accessibility:**
  - Always pass stable `key = { it.id }` to `LazyColumn` / `LazyVerticalGrid` items.
  - Provide `contentDescription` (localized via `stringResource`) on all interactive `IconButton`s.
  - Avoid blocking work on the main thread; run DB/MediaStore I/O on `Dispatchers.IO`.
- **Navigation:** Define new routes in `Screen.kt` and wire them in `NavigationGraph.kt` using `hiltViewModel()`.
- **Localization (Required):** Add every user-facing string to **both**:
  - `app/src/main/res/values/strings.xml` (English)
  - `app/src/main/res/values-hi/strings.xml` (Hindi)

## 4. Dependencies & Logging

- Declare all new versions/libraries in `gradle/libs.versions.toml` and reference them via `libs.*` in `app/build.gradle.kts`.
- Use `ksp(...)` for annotation processors (Hilt, Room); never add `kapt`.
- Log with `Timber` only (`Timber.d`, `Timber.w`, `Timber.e`); `AudioPlayerApp` already plants `FileLoggingTree` and `Timber.DebugTree`.

## 5. Testing & Verification

See [references/testing-patterns.md](./references/testing-patterns.md) for the exact unit-test conventions used in this repo (`MainDispatcherRule`, MockK, `WhileSubscribed` collection).

Run before completing the task:
```bash
./gradlew testDebugUnitTest
./gradlew lintDebug
```
