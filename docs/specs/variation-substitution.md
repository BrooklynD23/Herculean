# Sub-Spec 05 — Variation & Substitution Engine

**Component:** `lib/engine/substitution` + `lib/engine/rotation`
**Derived from:** Architecture §3.4 (Substitution), §4 (rotation tiers), PRD §6 P1
**Purpose:** Provide variety where it helps and stability where it's measured. Every swap is tag-justified and explained — never a random exercise shuffle, which would destroy the ability to track progress.

---

## 1. The core tension

- **Variety** prevents staleness and overuse, and addresses plateaus.
- **Stability** is required to measure progress — you can't track a lift you keep replacing.

The resolution: a **three-tier rotation model**. Anchors stay; secondaries rotate slowly; accessories rotate freely. The engine's job is to apply the right cadence to the right tier and to pick *good* swaps, not novel ones.

---

## 2. Rotation tiers & cadence

| Tier | Role | Rotation window | Examples |
|---|---|---|---|
| **Anchor** | Main lifts; the measurement spine | Hold **4–8 weeks** (or until real plateau) | squat/leg press, deadlift/RDL/hip thrust, bench/DB press, pull-up/pulldown, row |
| **Secondary** | Supporting hypertrophy/strength | Rotate every **4–6 weeks** | incline DB press, Bulgarian split squat, seated cable row, hamstring curl, lateral raise |
| **Accessory** | Pump/detail work | Rotate every **2–4 weeks** if stale | cable curls, pushdowns, rear-delt flyes, calf raises, ab work |

**Hard rule:** never rotate everything in the same week. Stagger windows so at most one tier turns over at a time, preserving measurable continuity.

Tier is assigned at generation time from the exercise's role in the session (compound anchor vs. isolation accessory), stored on the `ProgramExercise`.

---

## 3. Two distinct operations

### 3.1 Substitution (reactive, on-demand)
Triggered by an event, mid-program:
- Pain reported (highest priority)
- Equipment unavailable / changed
- User dislikes the exercise
- Progress stalled 3+ exposures (from progression engine, Sub-Spec 02 §6)
- Movement too advanced for the user

### 3.2 Rotation (proactive, scheduled)
Driven by the rotation window + a **staleness check**:
```
staleness(exercise) = weeksSinceRotation >= tierWindow(tier)
                      AND (repsAtLoadTrend == flat OR e1RMSlope <= 0)
```
Rotate only when the window *and* a staleness signal agree — don't rotate a secondary that's still progressing just because the calendar says so.

---

## 4. Candidate selection (shared core)

Both operations use the same pipeline, sourced from Sub-Spec 01:

```
1. FILTER (hard constraints):
     same movementPattern
     equipment ⊆ user's available equipment
     not in user's avoided/disliked list
     difficulty <= user experience level
     contraindications ∩ user injuries == ∅
2. SCORE each survivor:
     base   = similarity(original, candidate)        // Sub-Spec 01 §4
     adjust for the trigger:
       if fatigue-driven:   + bonus for lower fatigueCost / stabilityDemand
       if plateau-driven:   + bonus for novelty (different plane/romCategory)
       if pain-driven:      + bonus for lower jointStress on the flagged joint
       if rotation-driven:  + bonus for least-recently-used novelty
3. RANK, return top option (+ 2 alternates for the UI to offer choice)
```
Curated `substituteIds` (hand-picked) are always considered and get a trust bonus over purely computed candidates.

---

## 5. Trigger-specific behavior

| Trigger | Pattern? | Optimize for | Progress reset? |
|---|---|---|---|
| Pain | same | lowest joint stress on flagged joint | yes — new lift, new baseline |
| Equipment | same | closest available match | carry estimate if very similar |
| Dislike | same | next-best similarity | yes |
| Plateau | same | novelty (new stimulus, same pattern) | yes — that's the point |
| Too advanced | same | use `regressionOf` chain | yes |
| Scheduled rotation | same | least-recently-used, measurable | yes, but anchors excluded by tier |

When a swap resets the baseline, the progression engine starts that lift at `confidence=low` for one exposure (Sub-Spec 02 §8) and seeds load from the most similar prior lift if similarity is high.

---

## 6. Output contract

```ts
type SubstitutionResult = {
  originalSlug: string;
  chosenSlug: string;
  alternates: string[];          // 2 more for the UI bottom-sheet
  trigger: "pain" | "equipment" | "dislike" | "plateau" | "advanced" | "rotation";
  carryLoad: boolean;            // whether to seed load from the original
  reason: string;                // shown to the user
};
```
Reason examples: *"Swapped to machine incline press — same pushing pattern, lower stability demand to reduce fatigue."* / *"Rotating in cable rows after 5 weeks — anchors stay, accessories refresh."*

---

## 7. Guardrails

- **Anchors are protected:** scheduled rotation never touches anchors; only pain/equipment/true-plateau can swap an anchor, and doing so warns the user that progress tracking resets for that lift.
- **No double-disruption:** don't rotate a tier the same week the weekly engine cut its volume or scheduled a deload.
- **Respect user agency:** every auto-rotation is a suggestion the user can decline; every manual swap is remembered (disliked exercises won't be re-suggested).
- **Coverage fallback:** if filtering yields zero candidates (sparse catalog for that equipment profile), keep the original and flag a catalog gap (Sub-Spec 01 §7) rather than forcing a bad swap.

---

## 8. Testing

- **Filter correctness:** injured/avoided/over-difficulty/wrong-equipment candidates never appear.
- **Trigger weighting:** pain-driven swaps minimize flagged-joint stress; plateau-driven swaps maximize novelty; assert ordering on fixtures.
- **Anchor protection:** scheduled rotation never returns a swap for an anchor.
- **Stagger invariant:** across a generated program, no two tiers rotate in the same week.
- **Coverage property:** for any active exercise × equipment profile, ≥1 valid candidate exists (shared with Sub-Spec 01's runtime guarantee).
- **Determinism:** same inputs ⇒ same chosen swap.

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **Coverage outranks "never again."** A hard exclude is honored only while another viable option
  remains in a required pattern; excluding the last option auto-downgrades it to "strongly
  down-weighted" and re-admits the least-disliked option with an explicit reason. The FILTER never
  returns ∅ for a required pattern. See **ADR-002**. [L3-9]
- **`status` filter** — the substitution FILTER excludes `status != 'active'` exercises, so a deprecated
  exercise is never returned as a swap target, and a mid-program deprecation triggers a substitution at
  the next weekly review rather than silently continuing. [L2-9]
- **Plateau vs rotation are decoupled.** Accessories (and any tier whose window is shorter than the
  plateau window) rotate on **staleness (calendar)**, never on plateau detection — plateau is reserved
  for anchors/slow secondaries where ≥3 same-slug exposures can accumulate. Exposures reset on a swap
  (do not persist across a same-pattern rotation). [L3-5]
- **Rotation windows** use non-overlapping nominal cadences (e.g. anchor 8 / secondary 5 / accessory 3
  weeks within their ranges) so the "at most one tier turns over per week" stagger invariant is
  constructible for all supported timeframes. [L1-9]
- **Safety** — the pain trigger pins the disclaimer + professional-input nudge **into this spec** (not
  only UI prose) and offers **STOP/rest as a first-class option**, not only a swap; retention framing is
  removed from safety copy. Contraindication/joint-stress tags require credentialed S&C sign-off before
  they drive a swap. See **ADR-008**. [L6-7, L6-5]
- **Rotation state** (`tier`, `weeksSinceRotation`, `rotatedFromSlug`) is persisted on
  `ProgramExercise`; the substitution/decision log feeds affinity's swap-away signal. See **ADR-004**.
  [L2-3, L2-4]
