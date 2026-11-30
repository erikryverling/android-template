---
name: update-dependencies
description: Update Gradle wrapper, plugins, and library dependencies.
---

# 1. Research updates
1. Read `gradle/libs.versions.toml` and `gradle/wrapper/gradle-wrapper.properties`, honoring any inline comments that pin versions for compatibility.
2. Search `https://gradle.org` for Gradle and plugin updates, and `https://mvnrepository.com` for dependency updates.
3. Version preference: `stable` > `rc` > `beta` > `alpha`.

# 2. Update versions
1. Update eligible entries in `gradle/libs.versions.toml` and `gradle/wrapper/gradle-wrapper.properties`.
2. For any version kept below latest, add an inline comment explaining why it is pinned (for example, compatibility constraints).
3. Done when every version in both files is either at its latest eligible release or has an inline comment explaining why it is pinned.

# 3. Verify build, tests, and launch
1. Run `./gradlew assembleDebug` and fix compilation errors. If a newly released version is confirmed to exist but fails to resolve, pass `--refresh-dependencies`.
2. Run `./gradlew test` and fix production code until all tests pass, keeping existing tests unchanged.
3. Verify app launch:
   1. Ensure the `Pixel_9_Pro_API_36` Android emulator is running.
   2. Install the debug APK with `adb install` (rebuilding with `./gradlew assembleDebug` if tests required code changes).
   3. Launch the app and verify it remains running cleanly (check process state and `logcat` for uncaught exceptions).

# 4. Summarize and ship
1. Present a summary of all updated and pinned versions in `gradle/libs.versions.toml` and `gradle/wrapper/gradle-wrapper.properties`, and wait for user approval.
2. Once approved, commit the changes with the title `Update dependencies` and push.
