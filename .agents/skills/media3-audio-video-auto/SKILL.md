---
name: media3-audio-video-auto
description: >-
  Use this skill when working on ExoPlayer/Media3 playback, AudioPlaybackService,
  media notifications, equalizer, sleep timer, Android Auto (MediaLibraryService or
  CarAppService), or implementing and extending video playback support.
---

# Media3 Audio, Video & Android Auto

Use this guide whenever touching playback, background services, Android Auto, or video support.

## 1. Current Playback Topology

- **`PlaybackController` (`@Singleton`):** Owns the shared `ExoPlayer` instance configured with `AUDIO_CONTENT_TYPE_MUSIC`, `USAGE_MEDIA`, `handleAudioBecomingNoisy = true`, and `WAKE_MODE_NETWORK`. Calls `startForegroundService(AudioPlaybackService)` before preparing/playing and initializes `EqualizerController` when `STATE_READY` is reached.
- **`AudioPlaybackService` (`MediaLibraryService`):** Wraps `playbackController.player` in a `MediaLibrarySession`, installs `DefaultMediaNotificationProvider` (`CHANNEL_ID = "audio_player_channel"`), and serves the Android Auto browse tree via `LibrarySessionCallback`.
  - **Lifecycle invariant:** `AudioPlaybackService.onDestroy()` releases `mediaLibrarySession` only — it intentionally does **not** release `playbackController.player` while the singleton lives. Do not break this without migrating `PlaybackController` to `MediaController` / `SessionToken`.
- **`AudioCarService` (`CarAppService`) + `AudioCarSession` + `MainCarScreen`:** Template-based Android Auto entry point paired with `res/xml/automotive_app_desc.xml` (`<uses name="media"/>`).

## 2. Android Auto Rules & Safety Guardrails

1. **Driver Distraction & Video Policy (Strict):**
   - Never render video surfaces or interactive video controls in Android Auto while driving.
   - If the active item is a video and playback transitions to Android Auto (or the app is backgrounded while driving), continue **audio-only playback** via Media3 or pause gracefully based on user preference — never attempt to project video onto the car screen while in motion.
2. **Browse Tree (`AudioPlaybackService.LibrarySessionCallback`):**
   - Keep `onGetChildren` fast and off the main thread (`serviceScope.future(Dispatchers.IO)`).
   - Return valid `MediaItem` entries with `isBrowsable` / `isPlayable` flags properly set and handle empty/null artwork URIs safely (avoid `Uri.parse("")` when artwork is absent; only call `setArtworkUri` when non-blank).
   - When implementing deep browsing (`album_<id>`, `artist_<id>`, `playlists`, `playlist_<id>`), respect pagination (`page`, `pageSize`) so large libraries do not overwhelm the head unit.
3. **Manifest & Host Validation:**
   - Ensure `<meta-data android:name="androidx.car.app.minCarApiLevel" ... />` is declared under `<application>` (currently misplaced under `<activity>` in `AndroidManifest.xml`).
   - Do **not** ship `HostValidator.ALLOW_ALL_HOSTS_VALIDATOR` in production Play Store releases; gate it behind `BuildConfig.DEBUG` and use `HostValidator.Builder(applicationContext).addAllowedHosts(androidx.car.app.R.array.hosts_allowlist).build()` in release builds.

## 3. Implementing Video Playback (When Required)

Read [references/video-and-auto-blueprint.md](./references/video-and-auto-blueprint.md) before writing video playback code. Core principles:
- **Reuse Media3 `ExoPlayer`:** `media3-exoplayer` and `media3-ui` (`1.5.0`) are already in `gradle/libs.versions.toml` — do not add a second media engine.
- **Permissions:** Request `Manifest.permission.READ_MEDIA_VIDEO` on API 33+ (with `READ_EXTERNAL_STORAGE` fallback on API <= 32) only when video features are enabled/requested, with clear rationale handling.
- **Surface Binding:** Render video in Compose via `AndroidView` hosting Media3 `PlayerView` (bound to `playbackController.player`), detaching the surface cleanly in `DisposableEffect` on screen exit or backgrounding so audio playback continues uninterrupted if desired.
- **Audio/Video Mode Separation:** Distinguish media types cleanly in the domain/data layer (e.g., `MediaType.AUDIO` vs `MediaType.VIDEO`) with a proper Room `Migration`, keeping audio-only library views clean and exposing a dedicated video mode/toggle when required.

## 4. Verification

```bash
./gradlew testDebugUnitTest
./gradlew lintDebug
./gradlew assembleDebug
```
For Android Auto changes, verify on Desktop Head Unit (DHU) before merging to `main`.
