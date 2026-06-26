# ADR-001: Engine write authority & reconciliation order

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L3-1, L3-6 (Critical), partially L3-10
**Affects:** `docs/specs/progressive-overload.md`, `docs/specs/weekly-analysis.md`, `docs/planning/Technical-Architecture.md`

## Context

Two engines write the same `ProgramExercise` fields in the same cycle with no documented precedence.
The per-session progression engine (Spec 02 §3) prescribes `nextWeight`; the weekly review engine
(Spec 03 §4/§6) emits `intensityChanges` (which can also change load) plus `muscleChanges` (volume).
Spec 03 §1 asserts a scope boundary ("per-session load/rep decisions live in Spec 02") but §4's
`increase_intensity (lower RIR / +load)` action reaches into the load lane anyway. Nothing states
which writer wins, so the durable result is undefined / last-writer-wins. (L3-1.)

Separately, within the weekly tree the stated precedence "safety > recovery > volume > variety" is
prose, not control flow: a global `adherence<0.6 → reduce_volume` and a per-muscle `improving →
add 1–2 sets` can both append to `muscleChanges[]` for the same muscle, and the only stated invariant
names *deload*, not the adherence cut. (L3-6.)

## Decision

1. **Single committer.** The weekly review engine is the *sole* committer to `ProgramExercise` for the
   next week. The per-session progression engine **proposes** `nextWeight` as a *candidate* (stored on
   the `SetLog`/session, not committed to the program), which the weekly engine consumes as an input.
2. **Reconciliation order.** When weekly verdicts conflict with the per-session load candidate:
   `safety (pain) > recovery (deload / declining) > load change > volume change > variety (rotation)`.
   A weekly `reduce_volume` / `deload` / `hold` overrides a per-session `increase_weight`; otherwise the
   per-session load delta is honored.
3. **Encode precedence as control flow, not prose.** Global gates (pain / deload / adherence<0.6)
   short-circuit and suppress all lower-precedence per-muscle *increases* (holds/reductions still
   allowed). Invariant: **no muscle may carry both a positive and a negative `setDelta` in one
   `WeeklyAdjustment`; on conflict the higher-precedence negative wins.**

## Consequences

- The per-session engine stays pure and testable; its output becomes advisory, requiring a new
  `candidateNextWeight` field on the session record (see ADR-004).
- A golden test is added: "session says increase, week says reduce → reduce wins"; and "adherence=0.55
  + improving priority muscle → net non-positive `setDelta`."
- Spec 03 §4 must be rewritten as a strict if/else-if priority chain (see also the Applied edit for L3-14).
