# Project Roadmap

Living roadmap for **AndroidAudioPlayer** across Audio, Android Auto, Video Playback, and Engineering Quality.

## Milestone 1: Core Audio Player (Completed)
- [x] Clean Architecture + Hilt (KSP) + Room + DataStore + Timber (`FileLoggingTree`)
- [x] Local audio library scanning (`MediaStore.Audio`) and Room caching
- [x] Library screens (Tracks with alphabet scroller, Albums, Artists), Search, Playlists, Queue
- [x] Media3 `ExoPlayer` + `AudioPlaybackService` (`MediaLibraryService`) + system notifications
- [x] Now Playing vinyl-style UI, Mini Player, Shuffle/Repeat, Equalizer, Sleep Timer
- [x] Dark/Light theme and English + Hindi localization
- [x] Initial unit tests and GitHub Actions CI/CD workflows

## Milestone 2: Hardening & Technical Debt Cleanup (Next)
- [ ] Wire `HiltWorkerFactory` (`Configuration.Provider`) in `AudioPlayerApp` and disable default WorkManager initializer so `MediaScannerWorker` can run reliably
- [ ] Migrate `LocalMediaSource` from deprecated `MediaStore.Audio.Media.DATA` to `content://` URIs
- [ ] Migrate `Theme.kt` / `MainActivity` to `enableEdgeToEdge()` for Android 15 (`targetSdk 35`)
- [ ] Expand unit test coverage (ViewModels, `MediaRepositoryImpl`, `PlaybackController` logic) and tighten Android Lint (`abortOnError = true` with baseline if needed)
- [ ] Ensure every user-visible string in `NowPlayingScreen` and other screens uses `stringResource(...)` in both `values` and `values-hi`

## Milestone 3: Production-Ready Android Auto
- [ ] Complete deep browsing in `AudioPlaybackService.LibrarySessionCallback` (`album_<id>`, `artist_<id>`, `playlists`, `playlist_<id>`) with pagination support
- [ ] Implement `onAddMediaItems` / `onSetMediaItems` and search/voice command handling in `MediaLibrarySession.Callback`
- [ ] Fix `androidx.car.app.minCarApiLevel` placement under `<application>` in `AndroidManifest.xml`
- [ ] Gate `HostValidator.ALLOW_ALL_HOSTS_VALIDATOR` to `BuildConfig.DEBUG` and use `hosts_allowlist` for release builds
- [ ] Verify end-to-end playback and browsing on Android Auto Desktop Head Unit (DHU)

## Milestone 4: On-Demand Video Playback
- [ ] Add `MediaType` (`AUDIO` / `VIDEO`) and video metadata to domain & Room database with explicit `Migration(1, 2)` and schema JSON
- [ ] Add `READ_MEDIA_VIDEO` permission handling (API 33+) and `MediaStore.Video` scanning in `LocalMediaSource`
- [ ] Add Videos library entry point (tab or filter) with video thumbnails
- [ ] Build `VideoPlayerScreen` using Media3 `PlayerView` in Compose with fullscreen/orientation handling, seek/playback-speed controls, and optional Picture-in-Picture (PiP)
- [ ] Support background audio-only continuation when switching away from video
- [ ] Enforce strict Android Auto driving safety (never render video on car screen while driving; gracefully fall back to audio-only or audio-only library browsing)

## Milestone 5: Polish & Release Readiness
- [ ] Room in-memory integration tests and expanded Compose UI tests
- [ ] Optional static analysis (`ktlint` / `detekt`) in CI
- [ ] Playback speed control, crossfade, and M3U playlist import/export
- [ ] Startup and memory profiling (large libraries: 10,000+ tracks)
