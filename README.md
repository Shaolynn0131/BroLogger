# BroLogger

**BroLogger** is a simple, offline-first workout logger for Android. Everything stays directly on your phone—no accounts, subscriptions, or internet connection required.

## Features

- **100% Offline Storage:** Uses a local SQLite database so your workouts stay fast and private on your device.
- **Muscles Worked Analytics:** Interactive Front & Back body heatmaps across 16 muscle regions with timeframe filters (`7 days` to `1 year` + Custom range) and weekly volume bars.
- **Exercise Muscle Anatomy:** Preview **Primary** and **Secondary** muscles and form cues for any lift across History, Workout Details, the Exercise Picker, and active workouts.
- **Per-Workout Muscle Map:** Open any completed workout to see the exact muscles trained in that session, with tappable muscle chips and exercise breakdowns.
- **Profile Stats:** Track your total workouts and current streak at a glance.
- **Built-in Rest Timer:** Quick presets (`60s`, `90s`, `120s`, `180s`) with sound and vibration alerts.
- **Unit Toggle:** Switch anytime between `kg` and `lbs`.
- **Backup & Restore:** Export and restore your workout data locally whenever you reinstall or switch phones.

## Latest Update — v1.1.0

- Added the **Muscles Worked** view (`History → Muscles worked`) with Front & Back heatmaps, Custom date-range picker, and weekly volume breakdowns (`1.0` Primary / `0.5` Secondary; warm-ups and incomplete sets excluded).
- Added the **Exercise Anatomy** popup to inspect target muscles and form cues from anywhere in the app, plus a collapsible muscle map inside completed workout details.
- Improved exercise-to-muscle mapping for compound, bodyweight, special, and rear-delt/upper-back lifts.
- Keeps full compatibility with `v1.0.0` backups—no database migration required.

*(See the **Releases** page for the full changelog.)*

## Download & Install (Android)

1. Go to the **Releases** section on the right side of this page (or scroll to the bottom on mobile).
2. Under **Assets**, tap the latest `.apk` file to download it.
3. Open the downloaded `.apk` on your phone.
4. If Android prompts you, allow your browser or file manager to **Install unknown apps**, then tap **Install**.

## Updating Later

Export a backup from the **Profile** tab before installing a newer version just to be safe, then install the new `.apk` from **Releases** directly **over** the existing app. Do not uninstall the old version first, or Android will wipe your saved local workouts.

## Note

Source code for this app is kept private. Only compiled Android `.apk` releases are published here.
