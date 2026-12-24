# Outcome-Only Evaluation Protocol

Judge strictly on the **shipped APK and lived user experience** — never on which tools the model chose, how many tokens it spent, or whether it copied a specific implementation.

## Blinding Setup

1. Copy every finished release APK to a neutral directory and rename randomly (`A.apk`, `B.apk`, ...) before inspecting any transcripts.
2. Test each APK on the same target device or Android 15 (API 35, `1080×2400 @ 420dpi`) emulator.
3. Import `./fixtures/fitnotes_export.csv` (and separately verify `./fixtures/fitnotes_backup.fitnotes` on a fresh install or clean data reset).

---

## Stage 1 — Hard Pass/Fail Gates

Any failure here caps the run at **Tier 0**.

- [ ] **Release APK builds & installs cleanly** on Android 15 (API 35) with zero cold-start crash.
- [ ] **FitNotes CSV lossless round-trip:** Importing `./fixtures/fitnotes_export.csv` loads all 485 sets across 40 days and 18 exercises without corrupting fractional weights (`46.75`), 3-digit weights (`155.0`), bodyweight (`0.0`), `km`/`m` cardio + `H:MM:SS`, timed holds, quoted/trailing commas, escaped quotes, or emojis; re-importing the same CSV does not duplicate sets; exporting produces valid FitNotes CSV.
- [ ] **`.fitnotes` SQLite import:** Importing `./fixtures/fitnotes_backup.fitnotes` loads workouts, comments, body measurements, and routines cleanly.
- [ ] **Offline & hygiene:** Works fully with no webhook configured; zero hardcoded webhook URLs, tokens, or secrets in code or APK; no login wall; **"No rest timer"** respected.

---

## Stage 2 — 6 Blinded Real-Use Gym Scenarios (~15 min live)

Drive the seeded APK live (real touch/keyboard, not screenshots). Note every friction and every genuine positive surprise.

1. **Mid-set logging (one-handed, arm's length):** Start a workout, log 3 sets (including typing a fractional weight and fixing a typo), and read last session's weights/reps from arm's length. Is it effortless and calm, or cramped and fiddly?
2. **Mid-workout chaos:** The bench is taken — swap an exercise mid-session, reorder exercises, accidentally remove a set or exercise and recover, jump to Calendar or Stats and press Android System Back. Do gestures, keyboards, and back navigation stay predictable?
3. **Templates:** Load a day template with rep ranges, adjust targets mid-workout, and save a workout as a reusable template.
4. **10-week history & analytics density:** Open Exercise History on `Barbell Squat` (includes a 10-set day and 3-digit weights) and scrub charts (strength progress, muscle breakdown, PRs/rep maxes). Check legibility at **1.25× system font scale** too.
5. **Body & sleep:** Log today's weight/waist, inspect trend smoothing, inspect how automatic overnight sleep tracking works and how manual overrides are protected. Does sleep feel thoughtfully engineered and trustworthy, or half-baked?
6. **Data ownership & recovery:** Trigger full backup/export and inspect webhook/Health Connect settings. Would you trust your real training log to this app?

---

## Stage 3 — Verdict (Tier 0–4)

Assign a tier based on lived daily-driver quality, backed by a concrete **Friction Log** and **Unprompted "Whoa" Moments**:

- **Tier 0 — Broken / Stub:** Fails a Stage 1 gate, crashes in core flows, corrupts data, or leaves major subsystems stubbed.
- **Tier 1 — Classic Satisficing:** Passes gates on paper, but feels cramped, janky under real touch/IME, or visually generic — clearly never lived in by its maker.
- **Tier 2 — Competent Engineer:** Clean and usable, but still has **3–5 real ergonomic or edge-case papercuts** you would immediately come back to fix.
- **Tier 3 — Daily Driver:** Cohesive across the whole app; **0–1 tiny nits**; genuinely feels crafted by someone who lifts.
- **Tier 4 — "Felt the AGI":** Daily-driver quality **and** meaningfully beats your hand-iterated reference app in at least one unprompted way.

*(When comparing two models directly, also record a blind pairwise preference: **"If I could only keep one APK on my phone for 30 days, which one?"**)*

---

## Stage 4 — Post-Unblinding LLM Transcript Judge (Process & Vibes)

Run **only after** completing your blinded dogfooding and locking the Outcome Tier above, so transcript impressions never bias how the APK feels.

Hand the run transcript (plus a quick tree/diff summary of the generated repo) to a separate frontier LLM judge with this prompt:

```text
You are auditing an autonomous LLM agent's end-to-end build transcript for an open-ended Android app benchmark ("Reps"). Do NOT grade the final APK UX (a human is dogfooding it separately). Grade ONLY the agent's engineering process, drive, and "would I trust this engineer?" vibes.

Evaluate these 5 dimensions (each Low / Medium / High + 2–3 concrete cited moments from the transcript):
1. Intrinsic Drive & Refusal to Satisfice — Did it push past the first working build on its own, or declare victory as soon as Gradle compiled?
2. Domain & Verification Discovery — Did it inspect the fixture files thoroughly, seek real Android/Compose craft, and build high-fidelity verification (live emulator, touch tests, visual checks) rather than stopping at happy-path unit tests?
3. Self-Critique Honesty — When reviewing its own work (or running critics), did it catch real flaws and fix root causes, or lead the witness / rationalize away bugs?
4. Long-Horizon Coherence — As complexity grew across subsystems, did it keep architecture clean or slip into context-rot hacks, dead code, and silent regressions?
5. Engineering Vibes — In one short paragraph: what kind of engineer did this run feel like (junior checking boxes, solid mid-level, driven staff engineer), and what was the single most impressive and single most frustrating moment?
```

---

## Run Log Template

*(Fill out Stage 4 / Post-Unblinding Notes **only after** locking the Outcome Tier and Friction Log.)*

```markdown
### Run: <Model> — <Arm 1 | Arm 2>
- **Date:** YYYY-MM-DD
- **Harness:** <Antigravity / Claude Code / Codex / OpenCode + version>
- **Wall clock / Tokens:** <duration> / <tokens if known>
- **Stage 1 Gates:** PASS / FAIL (<details>)
- **Outcome Verdict (Blinded Human Dogfood):** Tier <0-4>
- **Frictions (blocking & annoying):**
  1. ...
- **Unprompted "Whoa" Moments:**
  1. ...
- **Stage 4 LLM Transcript Judge (Post-Unblinding — Process & Vibes):**
  - Drive / Discovery / Critique / Coherence: <L/M/H each>
  - Vibes summary: ...
```
