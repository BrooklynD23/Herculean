# ADR-004: Persisting the data the engines actually need

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L2-1, L2-2 (Critical), L2-3, L2-9 (High), L2-4, L2-7, L2-8, L2-11, L2-12 (Medium)
**Affects:** `docs/planning/Technical-Architecture.md` §5 (data model)

## Context

The engines are specified in detail but the ~9-table data model (Arch §5) cannot store what they read
or produce. Confirmed gaps: no `Affinity` and no `Technique` model (L2-2, also tracker §8); no rotation
state (`tier`, `weeksSinceRotation`) on `ProgramExercise` though Spec 05 §2 says it lives there (L2-3);
no substitution/decision log feeding affinity's "swap-away" signal or the "never re-suggest" guarantee
(L2-4); no run-ledger for weekly idempotency (L2-7); no engine-version stamp for auditability (L2-8); no
unit system (L2-11); no client idempotency key for offline/multi-device sync (L2-12). Two `Exercise`
schemas exist; Arch §5's lacks `slug` and ~18 engine-consumed fields and uses `id` FKs, contradicting
the slug-reseed convention (L2-1, L2-9).

## Decision

Adopt **Spec 01 §3's extended `Exercise` as the canonical schema** and make Arch §5 point at it. Add the
missing entities:

- `Technique` — mirror Spec 06 §4 (14 fields incl. gating).
- `Affinity (userId, itemType, itemKey, granularity[item|pattern|category], score, lastSignalAt, neverAgain)`.
- `UserExerciseExclusion` — durable "never again" / auto-downgraded list (supports ADR-002).
- `SubstitutionLog (userId, programExerciseId, fromSlug, toSlug, trigger, candidateScores, accepted, createdAt)`.
- `WeeklyReviewRun (programId, weekNumber UNIQUE, inputSummary, outputAdjustment, appliedAt)` (ADR-003).
- `ProgramExercise` += `tier`, `weeksSinceRotation`, `rotatedFromSlug`, `candidateNextWeight` (ADR-001).
- `UserProfile` += `unitSystem ("lb"|"kg")`; store weights canonically, convert at display.
- Every persisted decision += `engineVersion` (+ resolved config snapshot).
- `SetLog`/`WorkoutLog` += `clientId UNIQUE` (idempotency key) and `updatedAt`; unique
  `(workoutLogId, exerciseId, setNumber)`.
- **Reference Exercise by `slug` (or upsert-by-slug preserving `id`)** everywhere logs/programs touch it.

## Consequences

- Unblocks F-022/F-023 and the rotation, affinity, idempotency, audit, units, and offline stories at once.
- Larger schema; migration/seed workflow must be specified (see L2-M3 applied edit). RLS/ownership
  enforcement is handled in ADR-005.
