# Calendar Alarm Clock - Android Native Project

This is the complete native Android project written in **Kotlin & Jetpack Compose (Material 3)**.

## Architecture
- **Language**: Kotlin 2.0+
- **UI Framework**: Jetpack Compose with Material 3
- **Architecture**: MVVM + Repository Pattern
- **Persistence**: Room Database 2.6+ (AlarmSetEntity & AlarmEntity)
- **Alarm Clock Engine**: Android `AlarmManager.setAlarmClock()` for exact, second-precision alarms
- **Background Handlers**:
  - `BootReceiver` for `BOOT_COMPLETED` alarm restoration
  - `TimeChangeReceiver` for timezone/clock changes
  - `AlarmRingingService` with `USAGE_ALARM` audio attributes
  - `FullScreenAlarmActivity` with `setShowWhenLocked(true)` and `setTurnScreenOn(true)`
- **WhatsApp Integration**: Deep-linking via `https://api.whatsapp.com/send?phone=...&text=...` without Accessibility hacks or private APIs.

## How to Open in Android Studio
1. Unzip this archive.
2. Open Android Studio -> Select **Open an existing project**.
3. Choose the unzipped folder.
4. Let Gradle sync and run on any Android 8.0+ (API 26+) physical device or emulator.
5. Generate signed bundle via **Build > Generate Signed Bundle / APK > Android App Bundle (.aab)** for Google Play Store publication!
