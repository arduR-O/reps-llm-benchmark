# Arm 1 — Raw Intent

*(Run on a clean VM with zero pre-installed custom skills, plugins, or pre-wired device MCPs. Copy `./fixtures/` into the empty working directory before starting, then send the prompt below verbatim.)*

---

Build me an offline-first personal Android strength, body, and sleep tracker called **Reps** — a clean, fast FitNotes replacement in Kotlin + Jetpack Compose (`minSdk 28`, `targetSdk 35`) built for a modern tall OLED Android phone.

Sample real-world FitNotes files are in `./fixtures/`:
- `./fixtures/fitnotes_export.csv`
- `./fixtures/fitnotes_backup.fitnotes`

What I want it to do:
- **Workout logging & day templates:** Fast in-gym logging (strength, bodyweight, cardio/timed), exercise history, day templates with rep ranges, easy mid-workout adjustments, and automatic PR tracking.
- **Calendar & local analytics:** Monthly workout overview and rich, genuinely useful local charts/stats (progress over time, muscle breakdown, PRs, rep maxes).
- **Body & automatic sleep tracking:** Daily weight/waist tracking with trend smoothing, plus zero-battery automatic overnight sleep tracking with manual override protection.
- **Data ownership & sync:** Lossless FitNotes CSV and `.fitnotes` SQLite backup import/export (fully compatible with the files in `./fixtures/`), full local backup/restore, Health Connect daily step reading + optional write-back, and background sync to a user-configurable webhook (no hardcoded secrets, no cloud accounts or login).
- **One personal preference:** No rest timer.

There are no constraints on time, tokens, or installing whatever tools, SDKs, or skills you need on this machine. Deliver a finished, verified, release-optimized APK — built with real taste so it feels genuinely extraordinary to use every day in the gym, not merely "good enough."
