# GitHub Copilot Instructions

Follow [AGENTS.md](../AGENTS.md) as the single source of truth for project vision, tech stack, architecture, coding standards, and verification commands.

## Quick Reminders for Copilot
- Check [gradle/libs.versions.toml](../gradle/libs.versions.toml) before referencing or adding any dependency; use KSP (never `kapt`).
- Keep UI strings localized in both `app/src/main/res/values/strings.xml` and `app/src/main/res/values-hi/strings.xml`.
- For Media3 playback, Android Auto, or upcoming video playback work, consult [docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md) and `.agents/skills/media3-audio-video-auto/SKILL.md`.
- Always run verification checks locally (`./gradlew testDebugUnitTest`, `./gradlew lintDebug`, and `./gradlew assembleDebug` when applicable) and attach the summary to the PR description (CI runs on demand only).
