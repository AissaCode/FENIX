<p align="center">
  <img src="assets/banner_fox.png" alt="FENIX — Calm habits. Protected focus." width="100%">
</p>

<h1 align="center">FENIX</h1>

<p align="center">
  <strong>Calm habits. Protected focus.</strong><br>
  عادات هادئة. تركيز محمي.
</p>

<p align="center">
  <a href="https://github.com/AissaCode/FENIX/releases/download/v4.0.0/FENIX-Final-4.0.0.apk"><img alt="Download FENIX 4.0.0 APK for Android" src="https://img.shields.io/badge/Download%20APK-v4.0.0-E76F2A?style=for-the-badge&logo=android&logoColor=white"></a>
</p>
<p align="center">
  <img alt="Android 8.0 and later" src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-0E4D33?style=for-the-badge&logo=android&logoColor=white">
  <img alt="FENIX version 4.0.0" src="https://img.shields.io/badge/Version-4.0.0-0E4D33?style=for-the-badge">
  <img alt="Offline-first, on-device data" src="https://img.shields.io/badge/Offline--first-On--device%20data-0E4D33?style=for-the-badge">
  <img alt="License: all rights reserved" src="https://img.shields.io/badge/License-All%20Rights%20Reserved-E8A33D?style=for-the-badge">
</p>

FENIX is a native Android digital-wellbeing app for focused work and calmer phone habits. It combines app blocking with a pause screen, daily schedules, habit tracking with streaks and progress maps, and a friendly fennec-fox companion that appears over other apps to remind you to take a break.

FENIX is designed to work locally on your phone: no account, no ads, and no server-based tracking. The Android package declares no `INTERNET` permission.

> **Arabic summary:** تطبيق أندرويد محلي للتركيز والعادات الهادئة، يجمع حظر التطبيقات المشتتة مع شاشة توقّف، وجداول يومية، وتتبّع عادات وسلاسل أيام، وثعلب فنك مرافق يذكّرك بالابتعاد عن الهاتف. بياناتك تبقى على هاتفك، ويمكن تصديرها أو حذفها من الإعدادات.

## Download

Tap the button above on your Android phone, or use this direct link:

[FENIX-Final-4.0.0.apk](https://github.com/AissaCode/FENIX/releases/download/v4.0.0/FENIX-Final-4.0.0.apk)

- **Version:** 4.0.0 (`versionCode` 4)
- **Package:** `com.foxhabits.app`
- **Requirements:** Android 8.0 (API 26) or later
- **SHA-256:** `65dbcece6f170312728a3aaf31f93580efc9340c8a4cb07b0f836a7331ced1f9`

Android may warn before installing an app downloaded in the browser. Only allow installation from the browser or GitHub for this download if you trust the source, and verify the SHA-256 checksum above when you can.

See [Installation and first setup](docs/installation/README.md) for the step-by-step permission guide.

## Screenshots

Real running-app screenshots will be published in [`docs/screenshots/`](docs/screenshots/) as they are captured from the installed app. Until then, the artwork below is taken from the image resources packaged inside the official APK; it is **not** presented as screenshots.

<p align="center">
  <img src="assets/fenix_companion.png" alt="FENIX companion artwork from the APK" width="240">
  <img src="assets/fenix_logo.png" alt="FENIX logo from the APK" width="240">
</p>
<p align="center"><em>FENIX companion and logo artwork packaged in the APK.</em></p>

## Features

### Focus and app blocking

- Start a timed block from 1 minute to 24 hours, including a quick 25-minute focus session.
- Choose individual apps or ready-made groups such as **Instagram only** and **Social**.
- Create automatic daily blocking schedules for the apps you select.
- See a pause screen with a countdown when a blocked app is opened.
- End a block early only through Focus, or through an emergency break that requires a short wait and typing the confirmation text.
- Test blocking first with the built-in 5-minute Instagram test.

### Fox companion

- The animated fennec fox can appear over other apps at a custom interval from 1 minute to 24 hours.
- Preview the fox immediately before relying on scheduled appearances.
- Set quiet hours and rest the fox for the rest of today when you need silence.
- Each appearance carries a short, different break reminder; tap the fox or the confirmation button to dismiss it.

### Habits and progress

- Add habits from templates or create your own with a name, symbol, color, daily goal, schedule, optional reminder, and motivational note.
- Tap a habit to mark progress for today; tap again to undo where applicable.
- Follow current and best streaks, a 30-day consistency view, and a 10-week habit-completion map.
- Archive a habit to keep its history, restore it later, or delete it permanently.

### Today and usage

- Greeting and today's habits at a glance.
- Phone use for today and your most-used apps when Usage Access is enabled.
- Current blocks, schedules, and time remaining in Focus.

## Privacy and permissions

FENIX stores habits, history, and schedules locally on the phone. The app offers data export and a delete-all-data option in Settings. Blocking depends on Android permissions that you control:

| Permission or access | Why FENIX uses it |
|---|---|
| Accessibility service | Detects when a blocked app is opened so the pause screen can appear. The packaged service configuration sets `canRetrieveWindowContent=false`. |
| Usage Access | Provides the backup blocking layer and local usage statistics, including today's phone use and most-used apps. |
| Display over other apps | Shows the pause screen and the fox companion over other apps. |
| Notifications | Block-end alerts and habit reminders. |
| Exact alarms | Helps daily schedules and reminders fire close to their set times. |
| Battery-optimization exception | Reduces the chance that the phone stops the focus guard in the background. |
| Query all packages | Lists installed apps in the app picker. |
| Foreground service, boot, and wake lock | Keeps user-configured local guards and schedules active across restarts and timers. |

Only enable the permissions you need. Without Accessibility or Usage Access, FENIX cannot know that a blocked app has opened and real blocking will not work.

For the evidence behind these statements, see the [APK audit](docs/APK_AUDIT.md).

## Architecture at a glance

This GitHub release is an **APK-only release**: the verified Android package and its documentation are published here, while the original source project is not included in this repository. The observed APK architecture is:

- `MainActivity` — onboarding, Today, Focus, Habits, Progress, Help, and Settings screens, drawn largely with native custom views.
- `BlockAccessibilityService` + `BlockActivity` — foreground-app detection and the pause screen/countdown.
- `MonitorService` — local monitoring backed by Usage Access.
- `CompanionService` — scheduled fox overlay reminders.
- `BootReceiver`, `ExpiryReceiver`, `ReminderReceiver`, and `CompanionReceiver` — reboot, block-end, reminder, and companion scheduling.
- `Store` — on-device habit, schedule, statistics, and preference data with JSON export support.

More detail: [Architecture](docs/architecture/README.md).

## Known limitations

- This repository distributes the official APK; it does not yet contain the source code needed to rebuild FENIX from scratch.
- Installing from GitHub in a browser is sideloading. Android may show warnings, and updates must use the same signing identity as version 4.0.0.
- Phone manufacturers' battery-saving systems can delay background services or reminders, even after the battery exception is allowed.
- Blocking depends on Accessibility/Usage Access availability and vendor behavior; FENIX does not use root.
- The packaged APK enables Android backup (`allowBackup=true`). Review the [APK audit](docs/APK_AUDIT.md) before treating app-data backup behavior as fully hardened.
- Real screenshots are still pending publication in `docs/screenshots/`; artwork in this README is labeled artwork, not screenshots.

## Roadmap

- Publish genuine screenshots captured from the running app.
- Publish the source project when it is ready for a source release.
- Continue improving setup guidance for different Android skins and battery managers.
- Expand habit templates and companion messages based on user feedback.

## Feedback and security

Please use GitHub Issues for bugs and requests, including your Android version, phone model, and the exact steps that reproduce the problem. Do not post private data, exported files, credentials, or security-sensitive details in a public issue; follow [SECURITY.md](SECURITY.md).

## License

Copyright © 2026 Aissa Cherif. All rights reserved. See [LICENSE](LICENSE).
