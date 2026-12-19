# BroLogger

Offline-first workout logger for Android built with React Native (Expo) and local SQLite. No accounts, no subscriptions, and no cloud sync—your training data stays on your device.

## Download
- **Latest version:** `v1.2.0`
- **Platform:** Android (APK)
- **Data storage:** 100% local

### Installing or Updating on Android

1. Download the `.apk` file from the latest GitHub Release.
2. Open the downloaded file and allow **Install unknown apps** if prompted.
3. **Updating from an older version?** Install the new APK *over* the existing app—do not uninstall first, or Android will clear your local workout database.

## Features

### Active Workout Logging
- Live session timer, completed set counter, and working volume tracker
- Workout-level and per-exercise notes, plus rest timer integration
- Set type badges: Normal, Warm-up (`W`), Drop (`D`), and Failure (`F`)
- Exact reps or rep range targets (`min–max`) with target and per-set RIR tracking
- Live PR trophy banner during workouts and post-session PR detection (Heaviest Weight, Max Reps, Est. 1RM via Epley formula, and Best Set Volume)

### Built-In Gym Tools (`v1.2.0`)
- **Warm-Up Set Generator:** Generates Quick (3), Standard (4), or Heavy (5) ramps with auto-detected bar presets, rounding step chips, and per-side plate previews. Sets are tagged `W` so they stay excluded from volume, PRs, and muscle analytics, and regenerating preserves any already-checked warm-ups.
- **Plate Calculator:** Visual barbell sleeve breakdown for `kg` and `lbs` with bar weight presets, quick `±` nudges, toggleable available plates, and closest-achievable rounding warnings. Reachable from the workout top bar or any weighted exercise card.
- **Reorder Exercises:** Move exercise cards up or down (`↑` / `↓`) mid-workout with order persisted in SQLite.
- **Replace Exercise:** Swap an exercise in place while keeping card position and targets, pre-filtered to the same primary muscle group with a warning if sets are already checked off.
- **Smart `PREV` Alignment:** Matches warm-up rows against previous warm-ups and working sets against previous working sets separately so inserting warm-ups never shifts your reference numbers.

### Progress, Analytics & Library
- **Exercise Progress History & Charts:** Tap any exercise to switch between **Anatomy** and **History**. Includes interactive SVG line charts (**Est. 1RM**, **Best Weight**, **Session Volume**, and **Max Reps**), timeframe filters (`1M`, `3M`, `6M`, `1Y`, `All`), all-time bests, and a full past-sessions log with set badges and notes.
- **Muscle Anatomy & Heatmaps:** Front/back primary and secondary muscle highlights, form cues, and workout muscle coverage maps.
- **Routines, Folders & History:** Organize workout routines into folders, track body weight entries, and browse past workouts.
- **Built-In Exercise Library:** Covers Chest, Back, Shoulders, Biceps, Triceps, Forearms, Quads, Hamstrings, Glutes, Calves, and Abs with sub-categories, plus support for custom exercises.
- **Local Settings:** Switch between `kg` and `lbs`, configure default rest duration, and toggle timer sound/vibration.

## Changelog

See [Releases](https://github.com/YOUR_GITHUB_USER/YOUR_APK_REPO/releases) for full notes on `v1.2.0` and earlier versions.
