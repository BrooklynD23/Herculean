# Sub-Spec 02 — Progressive Overload Algorithms

**Component:** `lib/engine/progression`
**Derived from:** Architecture §3.2 (Progression engine), PRD §7
**Purpose:** Turn a single session's set data into the next session's prescription, deterministically and explainably. This is the product's heart. No ML — every decision is a pure function with a stated reason, unit-testable in isolation.

---

## 1. Principles (non-negotiable)

1. **Double progression is the base model.** Hold load until all sets reach the top of the rep range at acceptable effort; then add load and reset to the bottom.
2. **One major variable at a time.** Change load *or* reps *or* sets per step — never stack jumps.
3. **RIR regulates effort**, not %1RM. We never require a true max test.
4. **Every output carries a `reason`.** If we can't explain it, we don't ship it.
5. **Degrade gracefully** on sparse/missing data — conservative defaults, never a wild jump.

---

## 2. Core data contracts

```ts
type SetPerformance = { reps: number; weight: number; rir: number; completed: boolean };

type ProgressionDecision = {
  nextWeight: number;
  nextRepMin: number;
  nextRepMax: number;
  nextSets: number;
  action: "increase_weight" | "keep_weight" | "reduce_weight"
        | "add_rep" | "reduce_volume" | "deload" | "swap_exercise";
  reason: string;
  confidence: "high" | "low";   // low when data is sparse
};
```

---

## 3. Algorithm A — Double progression (per exercise, per session)

Extends the Architecture §3.2 baseline with explicit precedence and the `add_rep` action.

```
INPUT: sets[], currentWeight, repMin, repMax, targetSets, increment, painReported, phase

1. PAIN GATE
   if painReported -> action=swap_exercise, hold everything. STOP.

2. SPARSE DATA GUARD
   if sets logged < ceil(targetSets/2) -> action=keep_weight, confidence=low. STOP.

3. INCREASE LOAD
   if every set.reps >= repMax AND every set.completed AND every set.rir >= minRIR(phase):
        nextWeight = round_to_increment(currentWeight + increment)
        action=increase_weight  (reset implicitly to repMin next time)

4. REDUCE LOAD
   else if count(set.reps < repMin) >= ceil(targetSets/2):
        nextWeight = round_to_increment(currentWeight * 0.95)
        action=reduce_weight

5. ADD REPS (the "double" in double progression)
   else if median(set.reps) within [repMin, repMax):
        action=add_rep      // same load, aim for +1 rep/set next time

6. HOLD
   else: action=keep_weight
```

`minRIR(phase)`: base=2, overload=1, intensification=0–1, deload=3. This makes "acceptable effort" phase-aware so we don't add load during a deload.

`round_to_increment()` snaps to the exercise's `loadIncrement` (Sub-Spec 01) and the smallest plate the user actually has — no "142.5 lb" prescriptions on a gym with 5 lb jumps.

---

## 4. Algorithm B — Estimated 1RM (tracking & sanity-checks)

Not used to *prescribe* (we autoregulate by RIR), but used to **measure progress** and **catch absurd jumps**.

```ts
// Epley, adjusted for proximity to failure via RIR
function e1RM({ weight, reps, rir }: SetPerformance): number {
  const effectiveReps = reps + rir;            // reps you *could* have done
  return weight * (1 + effectiveReps / 30);    // Epley
}
```
Also store a Brzycki estimate; use the average for charts. Guardrail: if a proposed `increase_weight` implies an e1RM jump >7% week-over-week, cap the increment and lower `confidence` — this catches mis-logged data and over-eager beginners.

---

## 5. Algorithm C — Weekly volume adjustment (sets per muscle)

Per-session progression handles load/reps. **Volume** (working sets per muscle per week) is adjusted weekly using volume-landmark logic:

```
For each muscle:
  weeklySets = Σ (completedSets × muscleEmphasis[muscle])   // fractional, from tags

  if performanceTrend == improving AND weeklySets < MAV:
        add 1-2 sets to the lagging-but-responsive muscle (priority muscles first)
  if performanceTrend == flat AND avgRIR <= 1:
        hold or trim 1-2 sets (fatigue likely the limiter, not volume)
  if performanceTrend == declining OR weeklySets >= MRV proxy:
        reduce volume / trigger deload
```
`MEV/MAV/MRV` here are conservative per-experience defaults (configurable), not claims of precision — they're guardrails, framed to the user as "recommended range," not law.

---

## 6. Algorithm D — Plateau & deload detection

A **plateau** is the trigger to stop pushing load and change something.

```
Plateau on an exercise if, over its last 3 exposures:
  - e1RM slope (linear regression) <= 0, AND
  - reps-at-fixed-load did not increase, AND
  - avgRIR <= 1   (i.e. effort is high but output isn't rising)

Deload trigger (program-level) if ANY:
  - 2+ anchor lifts plateaued in the same week, OR
  - performanceTrend == declining for 2 consecutive weeks, OR
  - adherence-adjusted fatigue load above threshold, OR
  - scheduled deload week reached (phase map)
```
Deload prescription: volume −30% to −50%, load −5% to −15%, RIR floor raised to 3–4, no failure training. Always offered with a reason and accept/snooze control (never silently forced).

---

## 7. Algorithm E — Autoregulation (today, not just next week)

Optional intra-session adjustment using the **top warm-up / first working set RIR** as a readiness probe:

```
if firstWorkingSet.rir is much lower than expected for prescribed load (a "bad day"):
      drop prescribed load ~5% for remaining sets, hold rep target
if firstWorkingSet.rir much higher than expected (a "good day"):
      allow +1 rep target or a micro-load bump within guardrails
```
Phase-gated (enabled in overload/intensification, off during deload). Conservative by default; togglable in settings. This is what makes the plan feel responsive *within* a session, not just between weeks.

---

## 8. Edge cases & their handling

| Situation | Handling |
|---|---|
| Missed session(s) | Don't penalize; represcribe last successful target, `confidence=low` for 1 session |
| Partial log (some sets blank) | Decide only on logged sets if ≥ half; else hold |
| Wildly inconsistent sets (e.g. 12,4,11) | Treat the low outlier as a failed set; hold load, flag possible mis-log |
| User overrides prescription manually | Respect it; resume engine from the new baseline |
| Bodyweight exercise (no load) | `progressionType: reps/time/tempo` path: progress reps→add set→add tempo/ROM before suggesting a loaded regression |
| First-ever exposure (no history) | Use onboarding starting strength or a conservative bodyweight-derived estimate; `confidence=low` |

---

## 9. Configurability (exposed in settings, sane defaults)

- Load increment per movement class (upper vs lower; smallest plate available).
- Aggressiveness: conservative / standard / aggressive (shifts `minRIR` thresholds and increment size).
- Deload cadence: auto-detect vs fixed every Nth week.
- Autoregulation: on/off.

---

## 10. Testing strategy

The engine must be the most-tested code in the repo.

- **Golden-case table tests:** the §7 PRD progression table (weeks 1→5) must reproduce exactly.
- **Each branch covered:** pain, sparse, increase, reduce, add-rep, hold, plateau, deload.
- **Property tests:** load never increases when any set is below range; load never jumps >1 increment in one step; deload always lowers volume and load.
- **Determinism:** identical input ⇒ identical output (no time/random dependence inside the pure functions).
- **Regression corpus:** seed a library of real-ish logged weeks and snapshot the decisions; any change to the engine diffs against snapshots so behavior changes are intentional and reviewable.

---

## 11. Why no ML here (explicit)
Progression is a domain with well-understood rules, high stakes for trust, and a hard requirement to explain decisions. A deterministic rule engine is *more* defensible than a model: it's auditable, testable, and the `reason` strings double as the product's trust mechanism and marketing. ML belongs in form-checking and, much later, in tuning the *parameters* of these rules from aggregate outcomes — never in replacing the rules outright. See Sub-Spec 04.

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Each item cites its register ID; deeper
decisions are deferred to the referenced ADR. These supersede the prose above where they conflict.

**Per-session decision tree (Algorithm A)**
- **`minRIR(phase)` is a scalar, not a range** — intensification `minRIR = 1` (was "0–1"). Load only
  increases when `every set.rir >= minRIR(phase)` with `minRIR ≥ 1` in *all* phases (never reward
  grinding to RIR 0 with more load). The phase table is reconciled to a single source of truth shared
  with PRD §8 (PRD is updated to match). [L1-3, L3-11]
- **Add Step 0 — phase gate:** `if phase == deload → apply deload prescription / hold, STOP`. The
  per-session tree previously had no deload gate, so it could increase load mid-deload, contradicting
  the weekly tree. [L3-11]
- **Increase gates on `min(set.reps) >= repMax` (all working sets), not `median`.** `median` masks a
  collapsed final set. `add_rep` fires when the session is progressing in reps but not all sets are at
  the top; HOLD is reserved for genuinely stagnant sessions. Interval inclusivity is now explicit. [L1-8, L3-2]
- **Reduce requires a strict majority** below `repMin` (`> ceil(targetSets/2)`), and the §8 outlier
  rule ("treat a lone low set as a failed set; hold") is wired into the tree as a step *before* reduce —
  so one bad set in a 2-set scheme holds, it does not deload the weight. [L3-3]
- **`round_to_increment` direction is specified:** reduce/deload → **floor** (always strictly lowers by
  ≥1 increment, never a no-op); increase → nearest but never less than +1 increment. Deload always
  lowers load by ≥1 increment even when the percentage rounds to zero. [L3-12]
- **The 7% e1RM cap is wired into the tree as Step 3b** (after computing `nextWeight`): if the projected
  e1RM jump > 7%, cap to the largest increment keeping the jump ≤7% (or hold) and set `confidence=low`.
  It is no longer a sidecar with no insertion point. [L3-M1]
- **Sparse-data handling:** the sparse gate is defined over *completed* sets, not merely logged rows;
  incomplete-but-logged sets are excluded from both the count and the decision. An **INCREASE**
  decision additionally requires a near-full completed set count (not just `ceil(targetSets/2)`), so a
  half-logged session cannot drive a load increase. [L1-M2, L3-4, L3-M5]
- **Pain gate:** `painReported` is *derived* from a per-joint severity threshold (not a raw whole-session
  boolean) and swaps only the flagged movement, per ADR-008's safety model. [L3-M2]

**e1RM (Algorithm B)** — `effectiveReps` is capped (~12) before Epley/Brzycki; e1RM is explicitly a
low-precision **trend** indicator, never a hard gate; autoregulated sets are tagged so they are excluded
from the trend/plateau signals they would otherwise pollute. [L1-2, L1-12, L1-M4]

**Plateau & deload** — Plateau requires ≥3 exposures **and** a minimum calendar window, with `e1RMSlope`
defined to return null (→ not-plateau) for n<3 points; plateau detection is decoupled from accessory
rotation (accessories rotate on staleness, not plateau — see ADR-001/variation-substitution). The
anchor-plateau deload trigger uses a rolling 2-week window. `fatigueLoad` is demoted to a relative
within-user trend signal (no absolute threshold) pending a defensible metric. **Deload re-entry:** the
engine restores the pre-deload working load after the deload week (it does not re-progress from the
reduced load). [L1-6, L1-M1, L1-M3, L3-5, L1-4]

**Constants** — MEV/MAV/MRV and all thresholds move to the cited constants spec per **ADR-007**;
fractional vs hard-set volume currency is unified there. [L1-1, L1-5, L2-13]
