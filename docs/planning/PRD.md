# Product Requirements Document — "Overload"

**Working title:** Overload (placeholder, easily renamed)
**Doc owner:** Solo builder / founder
**Status:** Draft v1 — MVP scope
**Last updated:** June 2026

---

## 1. Summary

Overload is a training planner, workout logger, and adaptive progression engine delivered as a web app. Unlike static workout apps that hand you a fixed PDF-style plan, Overload reacts to your performance: reps completed, load used, reps-in-reserve (RIR), missed sets, pain, adherence, and your time horizon all feed back into next week's prescription.

The core promise to the user: **"A plan stable enough to measure progress, flexible enough to avoid boredom, and adaptive enough to prevent stagnation — and you always understand *why* it changed."**

The training logic rests on three evidence-based principles drawn from ACSM and NSCA resistance-training guidance: **progressive overload, specificity, and variation.** Effort is regulated through RIR rather than fixed %1RM, because RIR is more practical for everyday lifters who won't (and shouldn't) max out regularly.

---

## 2. Problem statement

Most consumer fitness apps fall into one of two buckets:

- **Static plan apps** (e.g. influencer-style programs): high-quality programming, but the plan never changes. The user outgrows it, plateaus, or gets bored, and the app has no mechanism to respond.
- **"AI workout generator" apps:** randomize exercises freely, which destroys the ability to measure progress because no lift stays stable long enough to track a trend.

Neither solves the actual job: *deliver a structured plan that adapts to how the lifter is actually performing, without becoming chaotic.*

---

## 3. Goals & non-goals

### Goals
- Generate a periodized plan from user inputs (goal, experience, days, equipment, timeframe, priorities, injuries).
- Log every set with target vs. actual reps, load, RIR, completion, and pain.
- After each session, produce the next prescription via deterministic, explainable rules (double progression first).
- Rotate exercises intelligently by movement pattern and phase — not randomly.
- Detect fatigue/plateau and schedule deloads.
- Show the user clear progress analytics and always surface a human-readable reason for each change.

### Non-goals (v1)
- No machine-learning model. Progression is rule-based and explainable by design.
- No nutrition tracking engine. (Calories/macros are explicitly deferred — see §9.)
- No social feed, no in-app coaching marketplace, no wearable integrations.
- No native mobile app at launch (responsive web only; PWA optional).
- No exercise video library production (link out or use static cues in v1).

---

## 4. Target users & personas

**Primary persona — "Intermediate Ian"**
Trains 3–5x/week, has 1–3 years of lifting experience, already knows the basic lifts. Frustrated that his current program never changes. Wants progression handled for him but wants to understand it. Will actually log sets.

**Secondary persona — "Returning Rachel"**
Beginner/early-intermediate, coming back after a break. Needs structure, conservative progression, and substitutions when equipment or a tweak gets in the way.

**Anti-persona (not optimizing for v1):**
Competitive powerlifters needing %1RM block periodization, and total novices who won't log anything.

---

## 5. Core concept & data contract

### User provides
| Input | Type | Example |
|---|---|---|
| Goal | enum | hypertrophy, strength, fat-loss support, general fitness |
| Experience level | enum | beginner, intermediate, advanced |
| Days per week | int | 4 |
| Session length | minutes | 60 |
| Equipment access | multi-select | full gym, dumbbells only, home minimal |
| Timeframe | enum | 4 / 8 / 12 / 16 weeks |
| Muscle priorities | multi-select | chest, shoulders |
| Injuries / avoided movements | multi-select + free text | "no overhead pressing" |
| Starting strength (optional) | per-lift load | bench 135 lb |

### App produces
- Weekly split
- Exercises per session (ordered: compounds before isolation)
- Sets, reps, rest, target RIR per exercise
- Progression rules per exercise
- Phase map (accumulation → overload → deload → intensification)
- Substitution options
- Per-session performance tracking
- Adaptive next-week changes with stated reasons

---

## 6. Feature requirements (prioritized)

### P0 — MVP must-ship
1. **Onboarding form** capturing the §5 inputs.
2. **Exercise database** with movement-pattern metadata (see Architecture doc).
3. **Rule-based plan generator** producing a periodized split for the chosen timeframe.
4. **Workout logger**: per-set target reps, actual reps, weight, RIR, completed/failed, pain flag, notes.
5. **Double-progression engine**: deterministic next-session prescription.
6. **"Why did this change?" explanations** attached to every adjustment.

### P1 — Fast follow
7. **Exercise variation engine**: pattern-based substitution + phase-based rotation + equipment-aware swaps + pain/dislike swaps.
8. **Weekly review logic**: adherence, performance trend, deload detection.
9. **Progress analytics**: estimated 1RM, volume per muscle, sets/week, adherence, reps-at-load.

### P2 — Later
10. **Plan editor** (manual override of exercises/days/volume/rest).
11. **Next-block generation** at program end.
12. **PWA / offline logging**, body-weight tracking, plateau alerts.

---

## 7. Progression logic (the product's heart)

**Model: double progression.** Hold load until all sets reach the top of the rep range at acceptable effort, then add load and reset to the bottom of the range.

| Week | Weight | Sets × Reps | Decision |
|---|---|---|---|
| 1 | 100 | 10, 9, 8 | Keep weight |
| 2 | 100 | 11, 10, 9 | Keep weight |
| 3 | 100 | 12, 12, 11 | Keep weight |
| 4 | 100 | 12, 12, 12 | **Increase weight** |
| 5 | 105 | 10, 9, 8 | Repeat cycle |

**Guardrails:**
- Change only **one** major variable at a time (load *or* reps *or* sets) to avoid excessive jumps.
- If performance drops for 2 consecutive sessions → reduce volume or trigger deload.
- If pain reported → swap to a similar movement pattern, do not progress.
- If reps fall below range on a majority of sets → reduce load ~5%.

Full algorithm and weekly-review decision tree live in the Architecture doc (§ progression engine).

---

## 8. Program structure (periodization)

Default 12-week macro (scales proportionally for 4/8/16):

| Phase | Weeks | Goal | Reps | RIR | Notes |
|---|---|---|---|---|---|
| Base accumulation | 1–4 | Groove movements, build volume & consistency | 8–12 | 2–3 | Low rotation |
| Overload | 5–8 | Add load/reps/sets | 6–12 | 1–2 | More aggressive progression |
| Deload | 9 | Shed fatigue | range | 3–4 | Volume −30–50%, load −5–15%, no failure |
| Intensification | 10–12 | Push key lifts | varies | 0–2 | Heavier mains, moderate accessories |

Compounds are programmed before isolation to preserve intensity and movement quality.

---

## 9. Nutrition (explicitly deferred, but planned)

The reference app (Jeff Nippard style) tracks calories/protein/macros. For v1 this is **out of scope** to keep the build focused on the differentiator (adaptive training). It is parked as a **Phase 6 module**: a lightweight calorie/protein target calculator tied to the user's goal, plus optional manual logging. Documented here so the data model leaves room for it (see Architecture doc — `NutritionTarget` future table).

---

## 10. Success metrics

| Metric | Why it matters | Target (early) |
|---|---|---|
| Onboarding completion rate | Form is the funnel | > 70% |
| Workouts logged per active user / week | Core engagement | ≥ 2.5 |
| % sessions where next prescription is viewed | Are people seeing the adaptive value? | > 60% |
| Week-4 retention | Did the plan hold them? | > 35% |
| Deload-acceptance rate | Trust in the engine's judgment | > 50% |

---

## 11. Key risks & mitigations

| Risk | Mitigation |
|---|---|
| Users don't log consistently → engine has no data | Make logging fast (big tap targets, pre-filled targets, "repeat last" buttons); degrade gracefully when data is sparse |
| Progression feels too aggressive/timid | Conservative defaults; expose increments in settings; never change >1 variable/session |
| Exercise DB too small → poor substitutions | Seed a curated DB covering every movement pattern × common equipment before launch |
| Medical/injury liability | Clear "not medical advice" disclaimer; pain flag swaps movement and recommends professional input, never diagnoses |
| Scope creep into nutrition/social | Hold the line: adaptive training is the wedge |

---

## 12. Release plan (maps to build phases)

- **Phase 1 — Static generator:** onboarding + exercise DB + split generator + plan display. *No adaptation yet.*
- **Phase 2 — Logger:** tracking page, set logging, previous-performance display, history.
- **Phase 3 — Progression engine:** double progression, next-session prescription, basic deload detection.
- **Phase 4 — Variation engine:** pattern-based substitution, phase rotation, equipment-aware + pain/dislike swaps.
- **Phase 5 — Analytics:** volume by muscle, strength trends, adherence, plateau & fatigue warnings.
- **Phase 6 (post-MVP) — Nutrition module + next-block generation + PWA.**

Ship Phases 1–3 as the true MVP; 4–5 are the "this is clearly better than a static app" moment.

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **RIR phase table is reconciled** to a single source of truth shared with `specs/progressive-overload.md`
  (single scalar floors per phase, no ranges); the spec and PRD §8 no longer disagree. [L1-3]
- **e1RM clarification** — estimated 1RM is a derived progress *trend* indicator, never a prescription
  input or a max-test requirement (forestalls the false "%1RM non-goal violation" reading). [L4-12]
- **Cold-start / time-to-value** — §11 risks acknowledge the circular retention↔logging↔engine
  dependency and the W4-cliff mismatch: the adaptive "magic" lands at/after week 4, so an early
  day-1 *projected* progression aha is added to make value felt before data accrues. See **ADR-011**.
  [L4-7, L6-3]
- **Success metrics** — the numeric targets are demoted from pass/fail Ship Gates to directional
  hypotheses until product-analytics instrumentation exists to measure them. See **ADR-010**. [L4-1, L4-2]
- **Personas** — the boundary between secondary persona "Returning Rachel" and the "total novice"
  anti-persona is defined explicitly (returning lifters with a prior training base; not never-trained
  users), and onboarding routes accordingly. [L4-M3]
