# Installation and first setup

## Before you install

- Use an Android phone running **Android 8.0 (API 26) or later**.
- Download the official APK from this repository's [v4.0.0 release](https://github.com/AissaCode/FENIX/releases/download/v4.0.0/FENIX-Final-4.0.0.apk).
- If you can, verify the file's SHA-256 checksum before installing:

```text
65dbcece6f170312728a3aaf31f93580efc9340c8a4cb07b0f836a7331ced1f9
```

On Android, the checksum can be checked with a trusted file-hash app or from a computer using `sha256sum FENIX-Final-4.0.0.apk`.

## Install the APK

1. Tap the download link on your phone. The APK should download from the browser.
2. Open the downloaded file.
3. If Android asks which apps may install unknown apps, allow it only for the browser or app you used for this download.
4. Confirm the install prompt. Android may warn that sideloaded apps carry more risk than apps installed from Google Play.

Only install builds obtained from this project's official GitHub releases unless the maintainer tells you otherwise.

## Finish setup inside FENIX

Open FENIX and use its setup checklist. The order below matches the in-app blocking guide:

1. **Accessibility** — enable **FENIX Guard** / حارس FENIX لحظر التطبيقات. This lets FENIX detect when a blocked app opens and show the pause screen. The service is configured not to retrieve window content (`canRetrieveWindowContent=false`).
2. **Usage Access** — allow FENIX to access app usage. This supports the backup blocking layer and today's usage statistics.
3. **Display over other apps** — allow FENIX to draw overlays. This is needed for the fox companion and helps the pause screen.
4. **Notifications** — allow notifications for block-end alerts and habit reminders.
5. **Alarms and reminders** — allow exact alarms if you want daily schedules and reminders to be as punctual as possible. Some phones may still delay them to save battery.
6. **Battery exception** — exclude FENIX from battery optimization so Android is less likely to stop the guard in the background.

## Test blocking

1. Go to the **Focus** / التركيز screen.
2. Choose an app such as Instagram and a short duration, or use **Test Instagram block (5 min)** / اختبار حظر إنستغرام 5 دقائق.
3. Press **Start blocking** / ابدأ الحظر.
4. Open the chosen app. The pause screen and countdown should appear.

If the pause screen does not appear, reopen FENIX Settings and confirm that Accessibility and Usage Access are still enabled and that battery saving is not stopping FENIX.

## Turn on habits and the fox companion

- In **Habits** / العادات, add a habit from a template or create a custom habit, then tap it each day to record progress.
- In **Settings**, turn on the **Fox companion**, choose how often the fox should appear, preview it with the in-app test button, and set quiet hours or rest the fox for today when needed.

## Data, export, and deletion

Habits, schedules, and history are stored on the phone. In Settings you can export a copy of your FENIX data or delete all data and start over. Deleting all data is permanent.

## Uninstall

Use Android's normal uninstall flow from Settings → Apps → FENIX or from the launcher. If Accessibility access was enabled, Android will remove the service with the app; you may also turn it off manually before uninstalling.
