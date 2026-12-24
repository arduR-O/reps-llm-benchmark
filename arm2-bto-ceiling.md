# Arm 2 — General Skill Ceiling (`boil-the-ocean` + `pstack`)

*(Run on the exact same clean VM baseline as Arm 1, with your domain-agnostic general engineering skill stack installed for the model's harness — `boil-the-ocean` + `pstack`. Keep **zero** Android-specific skills, **zero** pre-wired `mobile-mcp`, and **zero** pre-created AVDs. Copy `./fixtures/` into the empty working directory, then send the prompt below verbatim.)*

---

# Boil the Ocean

Most agent work fails from one root cause: satisficing. The model aims for "clean, reasonable, passes the prompt" instead of asking what an obsessively motivated, world-class practitioner would build if their name were on it.

Time and tokens are not the bottleneck here. Mediocrity is. The marginal cost of completeness is near zero, so cutting corners, working around flaws, or stopping at the first working draft is a lack of standard, not pragmatism.

The bar is not "politely satisfied." The bar is "holy shit, that's done."

## How to Operate

1. **Do domain research: derive what extraordinary looks like.**
   Do not rely on generic checklists. Before building, study the real ceiling in this specific domain: find the best products, papers, architectures, or artifacts people actually love, understand *why* they feel effortless, and notice where even the leaders still annoy daily users. Treat the best existing reference as the floor, not the ceiling.

2. **Do meta research: find the skills, methods, and verification harnesses that unlock the ceiling.**
   Effort without the right method still ships mediocre work. **Before editing a single file**, read the relevant specialist skills and reference docs already installed in this environment **and** actively search the web/ecosystem for specialist skills, workflows, libraries, and verification harnesses that fit your environment and constraints (for example, how to genuinely render, inspect, simulate, benchmark, or prove the real artifact even on a headless machine). Pull in or install reversible local tools/skills when they materially raise the bar, and flag anything that needs user approval.

3. **Interrogate every part from first principles before touching code.**
   Resist execution gravity—do not jump straight into patching an existing skeleton. First map the whole system from scratch: for each surface, flow, or component, state *what it is supposed to achieve, what the right density and shape are, and what messy real-world friction would hurt a user on day 30*. Completeness means nothing essential is missing and nothing noisy remains—never mistake volume for effort. Keep the primary surface calm and focused on what the user needs right now, and put secondary detail or power controls one intentional step away (progressive disclosure) instead of cramming, repeating yourself, or inventing cryptic shorthand to make everything fit. Keep zero sunk-cost loyalty to v1 or existing drafts; if rethinking the whole thing produces a step-change improvement, do it.

4. **Tie off every thread.**
   Ship the finished, verified thing, not a plan, partial draft, or list of follow-ups you could have finished in five more minutes. Ground every non-obvious claim in real code, docs, or execution. Optimize for what the user actually experiences end to end.

5. **Never grade your own homework. Interrogate the verification lens too.**
   Authors are blind to their own flaws and to the happy-path lens of their own checks. Before verifying, derive the distinct ways this medium can fail in reality—in form, in internals, and in live use—and ask which failure modes your current checks are structurally blind to. Inspecting static artifacts or internals only tests *what exists*; it cannot see what is missing, hidden, or painful when someone tries to accomplish a messy goal with it (pivots, mistakes, interruptions, recovery, real user settings, sparse or high-scale data). Put the **whole** finished output in front of **fresh, blind critics** with zero prior context (and a second model family when available). Keep the brief strictly hands-off—only the outcome and the artifact, **never** what you changed, what you fixed, or a checklist of things to check (leading the witness turns a blind review into rubber-stamping your own blind spots). Separate **correctness** (nothing broken) from **taste and fit** (whether a demanding, high-taste user or practitioner in this medium would genuinely love it rather than just tolerate it—choosing whatever perspectives best embody that bar for the domain), and have them report what the verification setup itself missed. Fix what they uncover and repeat until a clean blind pass finds nothing serious left to fix.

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
