# FENIX architecture (observed from the 4.0.0 APK)

This document describes the architecture that can be verified from the published APK's manifest, resources, and DEX class list. It is not a source-code architecture document because the source project is not included in this APK-only release.

## Package summary

| Item | Value |
|---|---|
| Application name | FENIX |
| Package | `com.foxhabits.app` |
| Version | 4.0.0 (`versionCode` 4) |
| Minimum Android version | Android 8.0 / API 26 |
| Target / compile SDK | API 35 |
| Implementation observed in APK | Native Java Android app; one `classes.dex`; no native `.so` libraries |
| Network permission | None declared (`INTERNET` is absent) |

## Components

| Component | Observed role |
|---|---|
| `FoxApp` | Application class. |
| `MainActivity` | Launcher activity for onboarding, Today, Focus, Habits, Progress, Help, and Settings. |
| `BlockActivity` | Non-exported pause screen shown for an active block. |
| `BlockAccessibilityService` | Accessibility service that detects foreground-app changes for blocking; configured with `canRetrieveWindowContent=false`. |
| `MonitorService` | Special-use foreground service for local monitoring/Usage Access support. |
| `CompanionService` | Special-use foreground service that shows the fox overlay reminders. |
| `BootReceiver` | Restores schedules after boot, package replacement, or time changes. |
| `ExpiryReceiver` | Handles block expiry. |
| `ReminderReceiver` | Handles habit/block reminders. |
| `CompanionReceiver` | Handles the next fox-companion appearance. |
| `Store` | Local on-device storage for habits, schedules, preferences, and statistics, with JSON export observed in the APK's classes/strings. |
| `Ui` custom views | Canvas-drawn rings, bars, heatmap, icon, and fennec views used by the screens. |

## Runtime flow

```mermaid
flowchart TD
    U[User] --> M[MainActivity<br/>Today · Focus · Habits · Progress · Settings]
    M --> S[Local Store<br/>habits · schedules · stats · preferences]
    A[Blocked app opens] --> ACC[BlockAccessibilityService<br/>foreground package only]
    ACC --> B[BlockActivity<br/>pause screen + countdown]
    M --> MON[MonitorService<br/>Usage Access backup layer]
    MON --> S
    C[Companion schedule] --> CS[CompanionService<br/>fox overlay]
    CS --> O[Overlay window]
    BR[Boot / time / package events] --> BRX[BootReceiver]
    ER[Block expiry] --> EX[ExpiryReceiver]
    RM[Reminder time] --> RR[ReminderReceiver]
    CR[Next appearance] --> COR[CompanionReceiver]
    BRX --> S
    EX --> S
    RR --> S
    COR --> CS
```

## Data flow and privacy boundary

- Habit history, block rules, schedules, companion settings, and usage statistics are kept in the app's local store on the device.
- The APK declares no `INTERNET` permission, and the preliminary DEX string scan found no URLs or network endpoints.
- Settings provides data export and delete-all-data flows for the local store.
- The packaged manifest sets `allowBackup=true`; future source releases should publish explicit backup rules so users can reason about device-backup behavior.

## Release limitation

Because this repository is APK-only, there is no Gradle build, source tree, test suite, or reproducible-build path to publish yet. The architecture above is therefore limited to externally observable APK facts: manifest components, resource inventory, class names, permissions, and user-interface strings.
