# Sift Clean

Private Android app that cleans a phone's photo gallery on a schedule. Native Kotlin, no external dependencies.

## Current status
| Part | State |
|---|---|
| Permissions setup (all files, battery, notifications, gallery, exact alarms) | Built |
| Scheduled job with the screen locked (moves `/SiftTest/in` to a dated trash, purged after 7 days) | Built; verified once on a Samsung tablet, Android 16 |
| Re-arm the alarm after reboot | Built, not tested |
| Gallery scan and speed test | Built, results not collected yet |
| New UI (Home, Trash, Settings, Logs, custom schedule) | Design only, in `preview/index.html`; not in the app yet |
| Image classification and backend | Not built; see `HANDOFF-BACKEND.md` |

## Build
1. Open this folder in Android Studio, or create `local.properties` with `sdk.dir=C\:/path/to/Android/Sdk`.
2. Run `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`).
3. APK: `app/build/outputs/apk/debug/app-debug.apk`

Needs JDK 17+ and Android SDK 36. Min SDK 26, target SDK 35.

## Install on a test phone
The app asks for All files access, so Google Play Protect may block it. Turn off "Scan apps with Play Protect" on the test device, or use `adb install`.

## UI preview
    python -m http.server 5190 --directory preview
Then open http://localhost:5190. Counts and categories there are sample data.

## Code map (`app/src/main/kotlin/com/sift/clean`)
- `MainActivity.kt`: current UI
- `Scheduler.kt`, `AlarmReceiver.kt`, `BootReceiver.kt`: alarms
- `CleanService.kt`: foreground service that runs the job
- `Engine.kt`: file moves and trash purge (also has unused WhatsApp folder checks)
- `Gallery.kt`: MediaStore listing and speed test
- `CleanLog.kt`: file log

## Rules
- No API keys or secrets in this repo or in the APK.
- Do not use real personal photos as test data.
- Work on a branch and open a pull request.
