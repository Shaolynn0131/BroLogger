# BroLogger

Offline-first workout logger for Android. No accounts, no subscriptions, and no cloud sync—your training data stays on your device.

## Download
- **Latest version:** `v1.4.0`
- **Platform:** Android (APK)
- **Data storage:** 100% local

### Installing or Updating on Android

1. Download the `.apk` file from the latest GitHub Release.
2. Open the downloaded file and allow **Install unknown apps** if prompted.
3. **Updating from an older version?** Install the new APK *over* the existing app—do not uninstall first, or Android will clear your local workout database.

## Features

### Active Workout Logging
- Live session timer, completed set counter, and working volume tracker
- Workout-level and per-exercise notes
- Set type badges: Normal, Warm-up (`W`), Drop (`D`), and Failure (`F`)
- Exact reps or rep range targets (`min–max`) with target and per-set RIR tracking
- Live PR trophy banner and post-session PR detection (Heaviest Weight, Max Reps, Est. 1RM via Epley formula, and Best Set Volume)
- **Smart Finish Flow:** Prompts to name unnamed `"Quick Workout"` sessions (with auto-suggested names) and offers to sync mid-workout exercise or target changes back to your saved routine

### Built-In Gym Tools
- **Per-Exercise Rest Timers & Background Alerts:** Set custom rest durations (`Off`, `Default`, or `15s`–`10min` in 15s steps) per exercise via a wheel picker, saved automatically in SQLite. Native Android notifications play sound and vibrate on time even while the app is in the background.
- **Warm-Up Set Generator:** Generates Quick (3), Standard (4), or Heavy (5) ramps with bar presets, rounding chips, and per-side plate previews. Tagged `W` to stay excluded from volume, PRs, and analytics.
- **Plate Calculator:** Visual barbell sleeve breakdown for `kg` and `lbs` with bar presets, quick `±` nudges, and toggleable plates.
- **Reorder & Replace Exercises:** Move cards up or down (`↑` / `↓`) mid-workout, or swap an exercise in place (pre-filtered to the same muscle group) while keeping card position and targets.
- **Smart `PREV` Alignment:** Matches warm-ups and working sets separately so inserting warm-ups never shifts your previous numbers.

### Progress & Analytics
- **General Progress:** Completed-workout totals (**Volume**, **Duration**, **Workouts**, **Reps**, **PRs**), interactive SVG trend charts (`1m`–`All`), **Per Workout / Per Week** grouping, and tappable recent workouts.
- **Exercise Progress & All-Time PRs:** Track **Est. 1RM**, **Max Weight**, **Session Volume**, and **Max Reps** with interactive charts, an Anatomy/History toggle, and full past-session logs.
- **Body Weight Tracking:** Log weigh-ins with notes and quick date controls, view KPI stats, and track trends over `30D`, `90D`, or `All` time.
- **Yearly Calendar & Muscle Heatmaps:** Review training consistency at a glance plus front/back primary and secondary muscle coverage maps.

### Routines, Library & Customization
- **Routines & Folders:** Organize routines into folders, sync mid-workout edits back to saved routines, and create custom exercises on the fly inside the Routine Editor.
- **Built-In Exercise Library:** Covers 11 muscle groups with sub-categories, form cues, and full custom exercise support.
- **Themes & Local Settings:** Dynamic light/dark mode, custom accent colors app-wide, `kg`/`lbs` toggle, and global rest timer sound/vibration controls.

## Changelog

### `v1.4.0` Highlights
- Added **per-exercise rest timers** with a 15s wheel picker (`Off`, `Default`, `15s`–`10min`) remembered automatically per lift
- Added **background rest timer alerts** (custom sound + vibration) via native Android notifications so alerts fire on time when minimized
- Added **routine update prompt** on finish to save mid-workout exercise or target edits back to your routine
- Added **workout rename prompt** with quick suggestions when finishing an unnamed `"Quick Workout"`

See [Releases](https://github.com/Shaolynn0131/BroLogger/releases) for full notes on `v1.4.0`, `v1.3.0`, and earlier versions.
