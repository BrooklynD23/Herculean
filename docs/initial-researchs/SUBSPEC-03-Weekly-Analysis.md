# Sub-Spec 03 — Weekly Analysis & Adaptive Improvement Engine

**Component:** `lib/engine/weekly-review` + `lib/engine/analytics`
**Derived from:** Architecture §3.3 (Weekly review), §3.5 (Analytics), PRD §6 P1
**Purpose:** Once a week, read everything the user actually did, diagnose what's working and what isn't, and **improve next week's exercise selection, volume, and intensity** — with a reason for every change. This is where "your plan reacts to you" becomes concrete.

---

## 1. Scope boundary

- **Per-session** load/rep decisions live in Sub-Spec 02 (progression engine).
- **This component** operates at the *week* level: trends, volume balance, fatigue, adherence, variety, and the decision to rotate, add/cut volume, change intensity, or deload.
- It **calls** the progression engine, exercise DB tags, and substitution scoring — it doesn't reimplement them.

---

## 2. Inputs (aggregated per week)

```ts
type WeeklySummary = {
  weekNumber: number;
  phase: "base" | "overload" | "deload" | "intensification";
  plannedSessions: number;
  completedSessions: number;          // -> adherence
  perExercise: ExerciseWeekStat[];
  perMuscle: MuscleWeekStat[];
  painFlags: { slug: string; jointStress: object }[];
  avgSessionDuration: number;
  selfRatings: ("too_easy" | "good" | "too_hard")[];
};

type ExerciseWeekStat = {
  slug: string;
  exposures: number;
  e1RMSlope: number;                  // regression over recent exposures
  repsAtLoadTrend: "up" | "flat" | "down";
  avgRIR: number;
  fatigueCost: number;                // from tags
  stabilityDemand: number;
  weeksSinceRotation: number;
};

type MuscleWeekStat = {
  muscle: string;
  weeklySets: number;                 // fractional via muscleEmphasis
  targetBand: { mev: number; mav: number; mrv: number };
  isPriority: boolean;
};
```

---

## 3. Derived signals

| Signal | How it's computed | Source |
|---|---|---|
| **Adherence** | completed / planned sessions | logs |
| **Performance trend** | sign of aggregate e1RM slope across anchors | progression e1RM (Sub-Spec 02 §4) |
| **Effort level** | avg RIR across working sets | logs |
| **Volume status (per muscle)** | weeklySets vs MEV/MAV/MRV band | tags (Sub-Spec 01 §2.2) |
| **Fatigue load** | Σ (sets × fatigueCost × stabilityDemand) | tags |
| **Staleness (per exercise)** | weeksSinceRotation vs tier window | rotation rules (Sub-Spec 05) |
| **Pain** | any pain flag this week | logs |

---

## 4. The weekly decision tree

Baseline from Architecture §3.3, extended to be **per-target** (it can return different actions for different muscles/exercises in the same week, not one global verdict).

```
GLOBAL GATES (evaluated first):
  if painReported            -> queue swap_exercise for the flagged movement(s)
  if phase == deload         -> hold everything, no progression, restore freshness
  if adherence < 0.6         -> reduce_volume across the board (you can't progress what you don't do)

PER-MUSCLE:
  if trend improving AND volume < MAV AND (isPriority OR lagging):
        add 1-2 sets next week                         reason: "responding well, room to add volume"
  if trend flat AND avgRIR >= 3:
        increase_intensity (lower RIR target / +load)  reason: "effort low, output flat -> push harder"
  if trend flat AND avgRIR <= 1:
        hold or reduce_volume                          reason: "high effort, no gain -> likely fatigue"
  if trend declining OR volume >= MRV proxy:
        reduce_volume or deload                         reason: "declining/over-reaching -> back off"

PER-EXERCISE (variety + plateau):
  if plateaued (Sub-Spec 02 §6) AND skillRequirement low:
        rotate to same-pattern substitute              reason: "stalled 3 exposures -> fresh stimulus"
  if staleness past rotation window (secondary/accessory):
        rotate                                          reason: "scheduled variation, anchors held"
  else hold (anchors stay for measurability)
```

**Conflict resolution:** safety (pain) > recovery (deload/declining) > volume changes > variety rotation. Never apply a volume increase and a deload to the same muscle in the same week.

---

## 5. Worked example (the spec's reference case)

> User failed incline bench two weeks running (RIR 0–1). Flat DB press also declined. Chest volume sits at 12 sets/week.

Engine output:
- **Diagnose:** chest pressing pattern declining at high effort → fatigue-limited, not volume-limited.
- **Volume:** reduce chest pressing 12 → 9 sets/week. *Reason: "Two declining sessions at high effort — cutting volume to recover."*
- **Load:** hold (don't reduce load *and* volume same week).
- **Exercise:** swap incline barbell → machine incline press (same pattern, lower `stabilityDemand`/`fatigueCost`). *Reason: "Lower-stability variant to keep the stimulus while shedding fatigue."*
- **Watch:** if decline continues next week → escalate to deload.

Every line above becomes a `ReasonBanner` the user sees on the weekly review screen.

---

## 6. Output contract

```ts
type WeeklyAdjustment = {
  weekNumber: number;
  muscleChanges: { muscle: string; setDelta: number; reason: string }[];
  intensityChanges: { scope: string; change: "increase" | "hold" | "reduce"; reason: string }[];
  rotations: { fromSlug: string; toSlug: string; reason: string }[];
  deloadRecommended: boolean;
  deloadReason?: string;
  summaryHeadline: string;            // one line for the dashboard
};
```
The adjustment is written into the next `ProgramWeek` / `ProgramExercise` rows (Architecture §6) with reasons attached, and a digest is shown on the weekly-review screen + optional email (retention loop, Business Case §6).

---

## 7. Analytics surface (feeds the Progress page)

`computeAnalytics(logs)` produces:
- **Estimated 1RM** per anchor over time (line, with slope).
- **Volume per muscle / week** vs recommended band (bars + band overlay).
- **Total sets / week** trend.
- **Adherence** trend.
- **Reps-at-fixed-load** (the plateau visual — flat line = stalling).
- Each chart ships a plain-language readout generated from the same signals the decision tree uses, so the *analysis the user sees* matches the *decisions the engine makes*.

---

## 8. Execution model

- **Trigger:** on "complete week" (user action) OR a scheduled Vercel Cron nightly check that fires when a program week elapses. Idempotent — re-running on the same week yields the same adjustment.
- **Pure core:** `weeklyAdjustment(summary): WeeklyAdjustment` is a pure function over the aggregated summary. DB reads/writes happen in a thin wrapper around it, so the logic is unit-testable with fixture summaries.
- **Auditability:** persist the input summary + output adjustment so any "why did my plan change?" support question is answerable from stored data.

---

## 9. Testing

- **Fixture weeks → expected adjustments:** encode the §5 worked example and a dozen others as golden tests.
- **Conflict tests:** assert safety/recovery precedence (pain + improving trend ⇒ swap still wins; declining + low volume ⇒ deload over add-volume).
- **Idempotence:** running twice on the same week produces identical output.
- **No-data resilience:** a near-empty week (adherence 0) returns `reduce_volume`, never a crash or a progression.
- **Trend math:** unit-test the regression/slope and "flat vs up vs down" classification at boundary cases.

---

## 10. Future ML hook (not v1)
Aggregate, anonymized outcomes (which adjustments preceded renewed progress vs. continued stalls) could later **tune the thresholds** in §4 — e.g. the RIR cutoffs or volume deltas — via offline analysis. The decision *structure* stays rule-based and explainable; ML would only calibrate constants, and only after there's enough data to be trustworthy. See Sub-Spec 04 §8.
