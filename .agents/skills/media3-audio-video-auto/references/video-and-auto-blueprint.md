# Video Playback & Android Auto Blueprint

Reference design for evolving **AndroidAudioPlayer** to play local videos on demand while keeping Android Auto reliable and compliant.

## 1. Domain & Data Extension for Video

- Introduce a `MediaType` enum (`AUDIO`, `VIDEO`) rather than duplicating playback pipelines.
- Either extend `AudioTrack` -> `MediaItemModel` / add `mediaType: MediaType = MediaType.AUDIO` (plus optional `width`, `height`, `thumbnailUri`) with a versioned Room `Migration(1, 2)` adding default `'AUDIO'` columns, or store videos in a dedicated `video_items` table if libraries should stay strictly partitioned.
- Scan local videos in `LocalMediaSource` via `MediaStore.Video.Media.getContentUri(MediaStore.VOLUME_EXTERNAL)` (API 29+) / `MediaStore.Video.Media.EXTERNAL_CONTENT_URI` (API <= 28).
- Always store playable `content://` URIs (`ContentUris.withAppendedId(...)`) instead of raw `DATA` filesystem paths for Android 10+ Scoped Storage compatibility.

## 2. Permissions (`AndroidManifest.xml` & Runtime)

- Declare `<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />` alongside `READ_MEDIA_AUDIO`.
- On API 33+, request `READ_MEDIA_VIDEO` in context (e.g., when opening the Videos tab or enabling video mode) and handle partial/denied grants gracefully.
- On API 34+, be aware of `READ_MEDIA_VISUAL_USER_SELECTED` for partial photo/video selection.

## 3. Shared Media3 Playback Engine

- Keep a single `ExoPlayer` managed by `PlaybackController` / `AudioPlaybackService` so audio focus, Bluetooth/headset controls, lockscreen notifications, and sleep timer work consistently across audio and video.
- For video playback on phone/tablet:
  - Create a `VideoPlayerScreen` (or expandable video container in `NowPlayingScreen`) hosting Media3 `PlayerView` inside Compose `AndroidView`.
  - Keep `useController = false` if building custom Compose controls, or `true` for standard Media3 transport controls.
  - Handle configuration/orientation changes, fullscreen immersive mode (`WindowInsetsControllerCompat`), and optional Picture-in-Picture (`android:supportsPictureInPicture="true"`).
  - On `ON_STOP` (when not in PiP): either detach the `PlayerView` surface to continue audio-only playback in the background (if the user enabled "Background audio for videos") or pause playback.

## 4. Android Auto Compliance & Architecture

- **Media apps on Android Auto** primarily integrate through `MediaLibraryService` (`AudioPlaybackService`) declared with `<uses name="media"/>` in `res/xml/automotive_app_desc.xml`.
- **Filter video items safely:** In `AudioPlaybackService.LibrarySessionCallback.onGetChildren(...)`, expose audio tracks/albums/artists/playlists by default (or expose video items strictly as audio-only streams if explicitly opted in — never trigger a video Activity or surface while driving).
- **Recommended Android Auto follow-ups in this repo:**
  1. Implement `album_<id>`, `artist_<id>`, and `playlists` / `playlist_<id>` children in `AudioPlaybackService.onGetChildren(...)`.
  2. Implement `onAddMediaItems` / `onSetMediaItems` in `LibrarySessionCallback` so Android Auto voice commands and item clicks resolve URIs cleanly.
  3. Move `androidx.car.app.minCarApiLevel` metadata to `<application>` in `AndroidManifest.xml`.
  4. Replace `ALLOW_ALL_HOSTS_VALIDATOR` in release builds with `androidx.car.app.R.array.hosts_allowlist`.
  5. Consider migrating `PlaybackController` to connect to `AudioPlaybackService` via `MediaController.Builder(context, AudioPlaybackService.getSessionToken(context))` so the service owns `ExoPlayer` cleanly.
