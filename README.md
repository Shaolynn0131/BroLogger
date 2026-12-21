# BroLogger

Offline-first workout logger for Android built with React Native (Expo) and local SQLite. No accounts, no subscriptions, and no cloud sync—your training data stays on your device.

## Download
- **Latest version:** `v1.3.0`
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

### Built-In Gym Tools
- **Warm-Up Set Generator:** Generates Quick (3), Standard (4), or Heavy (5) ramps with auto-detected bar presets, rounding step chips, and per-side plate previews. Sets are tagged `W` so they stay excluded from volume, PRs, and muscle analytics, and regenerating preserves any already-checked warm-ups.
- **Plate Calculator:** Visual barbell sleeve breakdown for `kg` and `lbs` with bar weight presets, quick `±` nudges, toggleable available plates, and closest-achievable rounding warnings. Reachable from the workout top bar or any weighted exercise card.
- **Reorder Exercises:** Move exercise cards up or down (`↑` / `↓`) mid-workout with order persisted in SQLite.
- **Replace Exercise:** Swap an exercise in place while keeping card position and targets, pre-filtered to the same primary muscle group with a warning if sets are already checked off.
- **Smart `PREV` Alignment:** Matches warm-up rows against previous warm-ups and working sets against previous working sets separately so inserting warm-ups never shifts your reference numbers.

### Progress & Analytics
- **General Progress Dashboard:** Now the default view on the Progress tab inside a scrollable 4-tab switcher (`General`, `Exercises`, `Body Weight`, `Calendar`). Shows completed-workout totals (**Volume**, **Duration**, **Workouts**, **Reps**, and **PRs**), interactive SVG trend charts for **Volume**, **Duration**, and **Reps**, timeframe filters (`1m`, `3m`, `6m`, `1y`, `All`), a **Per Workout / Per Week** grouping toggle, and a tappable **Recent Workouts** list that opens full workout details. Warm-up sets are excluded from volume and reps.
- **Exercise Progress & All-Time PRs:** Track per-exercise **Est. 1RM**, **Max Weight**, and **Session Volume** with interactive charts, an **All-Time PRs** grid, and recent sessions. Tap any exercise to switch between **Anatomy** and **History** views, including **Max Reps**, timeframe filters (`1M`, `3M`, `6M`, `1Y`, `All`), all-time bests, and a full past-sessions log with set badges and notes.
- **Body Weight Tracking:** Log weigh-ins with optional notes and quick date controls (`-1 Day`, `Today`, `+1 Day`), view KPI stats (**Current**, **Total Change**, **Lowest**, **Highest**), and track trends over `30D`, `90D`, or `All` time with full edit/delete history.
- **Yearly Workout Calendar:** Review your training consistency across the year at a glance.
- **Muscle Anatomy & Heatmaps:** Front/back primary and secondary muscle highlights, form cues, and workout muscle coverage maps.

### Routines, Library & Customization
- **Routines, Folders & History:** Organize workout routines into folders, browse past workouts, and create custom exercises on the fly right from the Routine Editor's exercise picker—either via the **+ New** button or the empty-search **Create** prompt. Typed names and active muscle filters prefill automatically, and saved exercises are added straight into the routine.
- **Built-In Exercise Library:** Covers Chest, Back, Shoulders, Biceps, Triceps, Forearms, Quads, Hamstrings, Glutes, Calves, and Abs with sub-categories, plus full custom exercise support.
- **Dynamic Themes & Accent Colors:** Switch between light and dark mode with customizable accent colors applied across screens, modals, charts, anatomy maps, PR cards, and dialogs.
- **Local Settings:** Switch between `kg` and `lbs`, configure default rest duration, and toggle timer sound/vibration.

## Changelog

### `v1.3.0` Highlights
- Added **General** progress dashboard as the default Progress tab with **Volume**, **Duration**, and **Reps** trend charts, timeframe filters, and **Per Workout / Per Week** grouping
- Added dynamic **light/dark mode** and **custom accent color** theming app-wide, including the **All-Time PRs** section
- Added on-the-fly **custom exercise creation** inside the Routine Editor's exercise picker
- Fixed keyboard overlap and scrolling inside the **Body Weight** weigh-in modal on Android

See [Releases](https://github.com/YOUR_GITHUB_USER/YOUR_APK_REPO/releases) for full notes on `v1.3.0`, `v1.2.0`, and earlier versions.
