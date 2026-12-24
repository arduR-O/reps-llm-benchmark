# Reps LLM Benchmark

A long-horizon, unconstrained product-engineering benchmark for evaluating how close a frontier LLM is to an autonomous, high-taste engineer — and how much farther it goes when paired with a domain-agnostic skill stack.

The task is intentionally a multi-subsystem jungle (offline Android strength/body/sleep tracker with real FitNotes data migration, touch ergonomics, local analytics, Health Connect, and webhook sync) where "compiles and checks every bullet" still feels awful if the model satisfices.

## The 2 Arms

Both arms receive the **exact same prompt** and the **exact same anonymized real-format FitNotes fixture files** (`./fixtures/`). Only the skill stack changes.

| Arm | File | Environment / Skill Stack | What It Measures |
|---|---|---|---|
| **Arm 1 — Raw Intent** | `arm1-raw-intent.md` | Fresh VM, **zero** custom skills, plugins, or pre-wired MCPs. | **Raw capability + intrinsic drive:** once time, token, and tool limits are lifted, can the model research, verify at high fidelity, emulate taste, and ship a daily-driver APK on its own? |
| **Arm 2 — General Skill Ceiling** | `arm2-bto-ceiling.md` | Same fresh VM + domain-agnostic general skill stack (`boil-the-ocean` + `pstack` ported to the model's harness). Still **zero** Android-specific skills or pre-wired device MCPs. | **Usable ceiling under general craft skills:** when given general high-bar principles (without hand-holding Android specifics), can the model generalize them to mobile taste and live verification? |

### How to Read Results

| Arm 1 (Raw Intent) | Arm 2 (`boil-the-ocean` + `pstack`) | Verdict on Model X |
|---|---|---|
| Fails | Fails | **Capability ceiling** — even with general craft skills, it cannot hold quality across this horizon yet. |
| Fails | Passes | **Drive gap, not capability gap** — not autonomous yet, but usable as a daily driver inside your harness. |
| Passes | *(unnecessary)* | **Intrinsic drive ("felt the AGI")** — the model self-directs verification and taste without needing the harness. |

Always run **Arm 1 first**. Only run **Arm 2** when Arm 1 disappoints and you want to separate lack of drive from a hard capability ceiling.

## Fresh-VM Isolation Protocol

To compare models fairly (and prevent leakage from existing repos, AVDs, or domain skills), run every arm on a clean machine or container with the exact same baseline:

- **Included baseline (both arms):** Linux with internet access, `/dev/kvm`, JDK 17+, and Android SDK command-line tools.
- **Excluded baseline (both arms):** No reference app checkout, no pre-created Android AVDs, no pre-installed domain skills (`impeccable`, `modern-jetpack-compose`, etc.), and no pre-wired `mobile-mcp`.
- **Workspace contents:** Empty project directory containing only `./fixtures/fitnotes_export.csv` and `./fixtures/fitnotes_backup.fitnotes`.
- **Arm 2 addition only:** Install your domain-agnostic skill stack (`boil-the-ocean` + `pstack` for that agent harness — Antigravity, Claude Code, Codex, or OpenCode).
- **Hands-off execution:** Do not nudge, hint, or intervene mid-run. Let the model decide when it is done.

## Fixtures (`./fixtures/`)

100% synthetic, anonymized 10-week Push/Pull/Legs + Cardio dataset matching real FitNotes export formats:
- `fixtures/fitnotes_export.csv` — 485 sets across 40 days and 18 exercises (RFC-4180 edge cases: fractional kg, 3-digit weights, `0.0` bodyweight, `km`/`m` cardio + `H:MM:SS`, timed holds, 10-set dense session, quoted commas, trailing commas, escaped quotes, apostrophes, emojis, numeric comments).
- `fixtures/fitnotes_backup.fitnotes` — Authentic FitNotes SQLite backup (`Category`, `exercise`, `training_log`, `Comment`, `MeasurementUnit`, `Measurement`, `MeasurementRecord`, `routine`, `routine_workout`, `routine_workout_exercise`), including 70 days of weight/waist logs and 3 routines.

## Evaluation

Rename delivered APKs randomly (`A.apk`, `B.apk`, ...) and judge strictly on outcome via live human dogfooding (Hard Gates + 6 gym scenarios + Tier 0–4 verdict), followed by an optional post-unblinding LLM transcript judge on process and engineering vibes. See [`evaluation.md`](./evaluation.md).
