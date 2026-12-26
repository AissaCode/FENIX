# FENIX 4.0.0 APK audit

Audit date: 2026-12-26  
Artifact: `FENIX-Final-4.0.0.apk`  
SHA-256: `65dbcece6f170312728a3aaf31f93580efc9340c8a4cb07b0f836a7331ced1f9`  
Scope: static inspection of the published APK. No source code was available in the Drive scope used for preparation, so this is **not** a source-code audit and does not claim a rebuild was performed.

## Verified package facts

| Check | Result |
|---|---|
| Package | `com.foxhabits.app` |
| Version | 4.0.0, `versionCode` 4 |
| SDK levels | `minSdk` 26; `targetSdk` / `compileSdk` 35 |
| Launch activity | `com.foxhabits.app.MainActivity` |
| APK contents | 23 entries: one `classes.dex`, resources, launcher icons/images, and signature metadata; no `assets/` payload and no native `.so` libraries |
| Signature verification | `apksigner` reports **Verifies** with APK Signature Scheme v2 and v3 |
| Alignment | `zipalign -c -v 4` reports successful verification |
| Signer | Self-signed certificate `CN=FoxHabits, O=Aissa, C=DZ`, RSA 2048-bit; certificate SHA-256 `6b:ad:9e:02:c6:28:da:6a:09:2b:f9:89:f7:ef:7b:6d:94:a5:6b:a5:d6:4f:72:97:0d:f6:d8:69:aa:c7:52:fe` |
| Cleartext traffic | `android:usesCleartextTraffic=false` |
| Network permission | No `INTERNET` permission is declared |

## Permissions reviewed

| Permission | Purpose in FENIX |
|---|---|
| `PACKAGE_USAGE_STATS` | Usage Access for local statistics and the backup blocking layer. |
| `QUERY_ALL_PACKAGES` | Lists installed apps for the picker. |
| `SYSTEM_ALERT_WINDOW` | Overlay pause screen and fox companion. |
| `POST_NOTIFICATIONS` | Block-end and habit reminder notifications. |
| `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_SPECIAL_USE` | Local monitor and companion services with declared special-use subtitles. |
| `RECEIVE_BOOT_COMPLETED` | Restores schedules after reboot/package replacement/time changes. |
| `SCHEDULE_EXACT_ALARM` | Punctual daily schedules and reminders where allowed by Android. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Asks the user to exempt the guard from battery optimization. |
| `WAKE_LOCK` | Keeps timers/overlays working at the scheduled moment. |

These permissions are powerful because a digital-wellbeing blocker needs them. They are also user-controlled special-access flows: Accessibility, Usage Access, overlay, notifications/alarms, and battery exemption must be granted by the user in Android Settings.

## Accessibility configuration

The packaged `accessibility_service_config.xml` includes:

- event types `0x400020` (window state/content-change family used for foreground-app detection);
- feedback type `0x10`;
- notification timeout `0x32`;
- `android:canRetrieveWindowContent=false`.

The in-app FAQ makes the same product claim in user language: FENIX says it only knows the opened app's name/package to show the pause screen and does not read screen content. The manifest/config support that statement for the published build.

## Preliminary secrets/endpoint scan

A parsed scan of all 1,873 DEX strings found:

- 0 URLs;
- 0 email addresses;
- 0 IP addresses;
- 0 matches for common secret markers such as API keys, passwords, tokens, bearer credentials, private keys, AWS keys, GitHub tokens, or `sk-` style keys.

This reduces the risk of an accidentally shipped endpoint or hard-coded credential in the DEX string table. It does not replace a source audit: obfuscated or dynamically constructed values cannot be ruled out from strings alone.

## Findings and recommendations

1. **APK-only release (informational).** Publish the source tree in a later release so the build can be audited and reproduced. Until then, describe this repository accurately as an official APK + documentation release.
2. **Backup hardening (medium).** The manifest sets `android:allowBackup=true`. For a future build, add explicit Android backup/data-extraction rules for local habit history and usage statistics, or disable backup if the product promise is device-local only.
3. **Signing continuity (operational).** The APK is signed with a self-signed FoxHabits/Aissa certificate. Keep that key safe and reuse it for updates; Android will not update FENIX 4.0.0 with a differently signed APK.
4. **Permission UX (positive, keep).** The app includes an in-app step-by-step guide and FAQ for Accessibility, Usage Access, overlay, battery, and alarms. Keep that guidance aligned with Android/OEM changes.
5. **No network surface observed (positive).** No `INTERNET` permission and no endpoints in the preliminary scan support the offline/local-data positioning.

## Test status for this release package

- **Tested successfully:** static APK inspection (metadata, manifest, permissions, resources, DEX classes/strings), signature verification, and zipalign verification.
- **Tested with errors:** none recorded in the static checks above.
- **Emulator attempt:** Android Emulator 37.3.10 and the API 35 `google_apis;x86_64` system image were installed and an AVD (`fenix_api35`) was created successfully. The emulator then refused to start on this host with `FATAL | AVD 'fenix_api35' requires 2 CPU cores to run. Only 1 cores are available.` The host also has no `/dev/kvm` and about 1.9 GiB RAM. Interactive emulator testing is therefore **not tested / unsupported in this environment**, not an app failure.
- **Not tested:** installation and interactive UI flows on a physical device were not certified during preparation; the original source build was not rerun because source files were not present in the prepared Drive scope.
- **Screenshots:** real running-app screenshots are pending capture from an actual installed run and remain a follow-up unless captured from an actual installed run and added under `docs/screenshots/`. Artwork extracted from APK resources is labeled as artwork in the README.
