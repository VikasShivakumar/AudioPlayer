## Summary

<!-- Briefly describe what changed and why. -->

## Type of Change

- [ ] Audio playback / Media3 service
- [ ] Video playback
- [ ] Android Auto integration
- [ ] UI / Jetpack Compose
- [ ] Data / Room / MediaStore
- [ ] Build / CI / Tooling / Docs

## Local Verification Results (Required)

> GitHub Actions CI (`Android CI (On-Demand)`) is manual-only to conserve free-tier minutes. Run checks locally before opening/merging a PR and attach the summary below.

- [ ] `./gradlew testDebugUnitTest`
- [ ] `./gradlew lintDebug`
- [ ] `./gradlew assembleDebug`
- [ ] Manual check on device/emulator (and DHU if Android Auto was touched)

```text
<!-- Paste concise local verification output/summary here (test counts, lint status, build result). -->
```

## Checklist

- [ ] New/changed dependencies declared in `gradle/libs.versions.toml` (KSP only, no `kapt`)
- [ ] User-visible strings added to both `values/strings.xml` and `values-hi/strings.xml`
- [ ] Unit tests added/updated for domain, data, or ViewModel logic
- [ ] Room `Migration` + schema JSON updated (if database schema changed)
- [ ] Android Auto driver-safety rules preserved (no video rendering while driving)
