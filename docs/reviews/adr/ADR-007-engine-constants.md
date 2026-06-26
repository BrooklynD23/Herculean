# ADR-007: Centralized, cited engine constants (MEV/MAV/MRV & friends)

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L1-1 (Critical), L1-4, L1-5 (High), L2-13, L6-11 (Medium)
**Affects:** new `docs/specs/engine-constants.md` (and `lib/engine/config.ts` when code exists)

## Context

The volume engine — the headline "adaptive" differentiator — compares a computed `weeklySets` to
MEV/MAV/MRV "target bands" in at least four places (weekly-analysis §2/§3, progressive-overload §5,
exercise-database §6), but those landmarks are **never numerically defined** anywhere; the spec only
says "conservative per-experience defaults." You cannot evaluate `weeklySets < MAV` against an
undefined MAV (L1-1). Compounding this: `weeklySets` is summed in *fractional* `muscleEmphasis` credits
while the literature defines the bands in *hard sets* — a units mismatch that systematically undercounts
secondaries (L1-5); the `fatigueLoad` deload trigger and the `w_*` scoring weights and the affinity
decay function are likewise referenced but unpinned (L2-13); and F-019 sells a Pro chart "vs MEV/MAV/MRV
band" against constants the spec itself disclaims as imprecise (L6-11).

## Decision

1. **Create one versioned, cited constants spec** (`engine-constants.md`) that defines, with sources:
   per-muscle × per-experience MEV/MAV/MRV (in a single, stated **currency**), the fatigue-load
   threshold, the scoring weights, and the affinity decay parameters. It is the input to golden tests.
2. **Pick one volume currency** and use it consistently: define the bands in the *same* fractional
   credits that `weeklySets` is summed in (recalibrate the numbers), **or** count hard sets per muscle to
   match the literature and use `muscleEmphasis` only as a tiebreaker. (Recommend hard sets — it matches
   the source data the bands come from.)
3. **Frame the bands as coarse guardrails, not precision**, in both the engine and the F-019 analytics
   UI ("general population guidance, not personalized"); bias the engine toward holding/cutting over
   adding when uncertain.

## Consequences

- Unblocks the volume engine, the golden tests (L2-13), and honest analytics marketing (L6-11).
- A starter landmark table is added in the *Adversarial Review Amendments* of `exercise-database.md`
  as a placeholder pending expert (S&C) sign-off per ADR-008.
