# Architecture Overview

This document describes the **actual implemented architecture** of **AndroidAudioPlayer** (`com.vikas.androidaudioplayer`), the architectural direction for **Android Auto** and **on-demand video playback**, and known technical debt to keep in mind during development.

> Note: [`docs/PRD.md`](PRD.md) is the original historical specification and contains aspirational items (e.g., JUnit 5, Detekt, Firebase, Free/Pro flavors) that are **not** currently implemented. Treat this file and [`gradle/libs.versions.toml`](../gradle/libs.versions.toml) as the source of truth.

## 1. Layer Architecture

The project is a single-module (`:app`) Clean Architecture + MVVM Android app:

```text
Presentation (Jetpack Compose + Material 3 + @HiltViewModel + NavigationGraph)
      │
      ▼
Domain (Pure models, Repository interfaces, UseCases)
      │
      ▼
Data (Room DB + DAOs + Entities, Mappers, LocalMediaSource, DataStore, Repository impls)
      │
Service (Media3 AudioPlaybackService, PlaybackController, Equalizer, SleepTimer, Android Auto, MediaScannerWorker)
```

### Package Layout (`app/src/main/java/com/vikas/androidaudioplayer/`)

| Package | Responsibilities | Key Classes |
| :--- | :--- | :--- |
| `domain/model` | Core domain models | `AudioTrack`, `Album`, `Artist`, `Playlist`, `PlaybackState` |
| `domain/repository` | Repository contracts | `MediaRepository`, `PlaylistRepository`, `UserPreferencesRepository` |
| `domain/usecase` | Business actions | `ScanMediaUseCase`, `PlayTrackUseCase`, `ManagePlaylistUseCase` |
| `data/local/database` | Room persistence | `AppDatabase` (v1), `AudioDao`, `PlaylistDao`, `AudioTrackEntity`, `PlaylistEntity`, `PlaylistTrackCrossRef` |
| `data/source` | Device media queries | `LocalMediaSource` (`MediaStore.Audio`) |
| `data/mapper` | Entity ↔ Domain mapping | `AudioMapper`, `PlaylistMapper` |
| `data/repository` | Repository implementations | `MediaRepositoryImpl`, `PlaylistRepositoryImpl`, `UserPreferencesRepositoryImpl` (DataStore) |
| `di` | Hilt dependency wiring | `DatabaseModule`, `RepositoryModule` |
| `service/playback` | Media3 engine & effects | `PlaybackController`, `AudioPlaybackService`, `EqualizerController`, `SleepTimerManager` |
| `service/auto` | Android Auto templates | `AudioCarService`, `AudioCarSession`, `MainCarScreen` |
| `service/scanner` | Background scanning | `MediaScannerWorker` (`@HiltWorker`) |
| `presentation/navigation` | Compose navigation | `Screen`, `NavigationGraph` |
| `presentation/viewmodel` | StateFlow ViewModels | `LibraryViewModel`, `NowPlayingViewModel`, `PlaylistsViewModel`, `PlaylistDetailViewModel`, `AlbumDetailViewModel`, `ArtistDetailViewModel`, `SearchViewModel`, `SettingsViewModel`, `EqualizerViewModel` |
| `presentation/ui` | Compose UI & Theme | `screens/`, `components/`, `theme/` (`AndroidAudioPlayerTheme`, `dynamicColor = false`) |
| `util` | Shared utilities | `Formatter`, `FileLoggingTree` (daily persistent logs in internal storage, 3-day retention) |

## 2. Media3 Playback & Service Architecture

- **`PlaybackController` (`@Singleton`)** constructs and owns a single `ExoPlayer` configured for music audio attributes, noisy-audio handling, and network wake lock. When `playAll` / `shuffleAll` is called, it starts `AudioPlaybackService` as a foreground service and loads `MediaItem`s into `ExoPlayer`.
- **`AudioPlaybackService` (`MediaLibraryService`)** injects `PlaybackController` and `MediaRepository`, builds a `MediaLibrarySession` over `playbackController.player`, configures `DefaultMediaNotificationProvider`, and serves media browsing callbacks (`onGetLibraryRoot`, `onGetChildren`).
- **UI Observation:** `NowPlayingViewModel` registers a `Player.Listener` on `playbackController.player` and polls `currentPosition` every 1000 ms while playing.
- **Audio Effects:** `PlaybackController` initializes `EqualizerController` using `exoPlayer.audioSessionId` upon `Player.STATE_READY`.

## 3. Android Auto Architecture

Android Auto currently has two touchpoints:
1. **Media Browsing & Playback (`AudioPlaybackService`):** Declared with `<action android:name="androidx.media3.session.MediaSessionService" />` and `<uses name="media"/>` in `res/xml/automotive_app_desc.xml`. Exposes `"root"` -> `"tracks"`, `"albums"`, `"artists"`.
2. **Car App Templates (`AudioCarService`):** Declared with `<action android:name="androidx.car.app.CarAppService" />`, launching `AudioCarSession` -> `MainCarScreen`.

## 4. Video Playback Architecture (Target Direction)

Because the app already uses **Media3 `1.5.0`** (`media3-exoplayer` + `media3-ui`), video playback should extend the existing pipeline rather than introducing a second player:

1. **Unified Media Model:** Introduce a `MediaType` discriminator (`AUDIO`, `VIDEO`) and video metadata (`thumbnailUri`, optional resolution) with a versioned Room `Migration(1, 2)` and exported schema JSON in `app/schemas/`.
2. **Video Discovery & Permissions:** Extend `LocalMediaSource` to scan `MediaStore.Video.Media` using `ContentUris.withAppendedId(...)` content URIs, gated behind contextual `READ_MEDIA_VIDEO` (API 33+) / `READ_EXTERNAL_STORAGE` (API <= 32) runtime permission requests.
3. **Video UI Surface:** Add a Compose `VideoPlayerScreen` (or expandable video view inside `NowPlayingScreen`) hosting Media3 `PlayerView` via `AndroidView` bound to the shared `Player`, with proper `DisposableEffect` surface teardown, fullscreen orientation handling, and optional Picture-in-Picture (`supportsPictureInPicture`).
4. **Audio-Only & Android Auto Safety:**
   - Support seamless switching between video surface and background audio-only playback.
   - Never display video surfaces or distraction-unsafe controls on Android Auto while driving. Filter or serve audio-only streams in `AudioPlaybackService.LibrarySessionCallback`.

## 5. Known Technical Debt & Gotchas

Documented from codebase audit so agents and contributors do not trip over them:

1. **`MediaScannerWorker` Hilt/WorkManager wiring incomplete:** `MediaScannerWorker` uses `@HiltWorker`, but `AudioPlayerApp` does not yet implement `Configuration.Provider` with `HiltWorkerFactory`, nor is the default `WorkManagerInitializer` disabled in `AndroidManifest.xml`. Wire this before enqueuing `MediaScannerWorker`.
2. **Android Auto deep browsing incomplete:** `AudioPlaybackService.onGetChildren` returns `emptyList()` for `album_<id>` and `artist_<id>` and does not expose playlists or implement `onAddMediaItems`/`onSetMediaItems`.
3. **Android Auto release host validation & manifest placement:**
   - `AudioCarService.createHostValidator()` currently returns `HostValidator.ALLOW_ALL_HOSTS_VALIDATOR`; gate this behind `BuildConfig.DEBUG` before Play Store release.
   - `<meta-data android:name="androidx.car.app.minCarApiLevel" android:value="1" />` is inside `<activity>` in `AndroidManifest.xml`; move it under `<application>`.
4. **Scoped Storage (`MediaStore.Audio.Media.DATA`):** `LocalMediaSource` currently reads raw file paths (`DATA`). Migrate to `ContentUris.withAppendedId(collection, id)` content URIs for modern Android reliability.
5. **Android 15 Edge-to-Edge:** `Theme.kt` sets deprecated `window.statusBarColor` / `window.navigationBarColor`; migrate to `enableEdgeToEdge()` and proper `WindowInsets` handling for `targetSdk = 35`.
6. **Lint strictness:** `app/build.gradle.kts` currently sets `lint { abortOnError = false }`; resolve existing lint warnings and enable strict lint gating over time.
7. **Service-owned player lifecycle:** Long-term, consider letting `AudioPlaybackService` own `ExoPlayer` and having UI/ViewModels connect via Media3 `MediaController` (`SessionToken`) for cleaner process-death recovery.
