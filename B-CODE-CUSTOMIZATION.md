# B-CODE — customization brief

Base project: CodeOnTheGo (GPL-3.0-or-later). Preserve all upstream license notices and source attributions.

## Required identity
- App name: B-CODE
- Android application ID: `com.bomoko.ide`
- Developer/brand: Bomoko Solution
- Official support/community URL: https://t.me/worldsolutiontv
- Launcher icon: `resources/src/main/res/drawable-nodpi/bcode_launcher.png` (adaptive icon foreground wired to it).

## Colors and artwork
- Palette from the logo: navy, electric blue, cyan, violet, gold. Defined in `theme_blue_wave.xml` (default theme; the `BLUE_WAVE` id is kept so saved preferences still load), `md_theme_*` in `values/colors.xml`, and the two editor schemes.
- Bump `scheme.version` when editor colors change, or installed apps keep the old scheme.
- `drawable-nodpi/bcode_mark.png` is the cropped logo used by the launcher, splash and in-app brand mark.

## Update policy
- Do not implement in-app self-update or automatic APK download/install.
- The startup update/redirect warning was disabled in `app/.../MainActivity.kt`.
- Do not reintroduce update prompts or background update checks. Keep normal Android/Gradle project sync and dependency resolution working; these are not app self-updates.

## Packaging notes
- `app/build.gradle.kts` overrides `applicationId` to `com.bomoko.ide`.
- The internal Java/Kotlin namespace remains the upstream namespace to avoid breaking the large set of source references, plugins, and generated resources. Do not globally rename it unless carrying out a complete refactor.
- The test-fixture tree was omitted from this Claude handoff archive to meet the upload-size target; production modules and build scripts are retained.
- Build via the project's documented Gradle workflow; verify `:app:assembleDebug` and resolve any environment-specific SDK/JDK setup first.
