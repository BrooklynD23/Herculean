# ADR-003: Week-completion trigger & weekly idempotency

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L2-6, L2-7, L3-10 (High), L5-M3 (Medium)
**Affects:** `docs/planning/Technical-Architecture.md`, `docs/specs/weekly-analysis.md`

## Context

"Sub-second engine computation, **no background jobs for v1**" (feature-tracker §4) directly
contradicts the weekly-review trigger specified as "a Vercel Cron nightly check" (Arch §6, Spec 03 §8);
tracker gap #8 admits the trigger is undefined. A nightly cron also implies scanning every user's
program each night — an N-user fan-out against Vercel's per-invocation timeout, with no batching
strategy. And because the weekly engine writes *relative* `setDelta`s into the next-week rows with no
run-ledger, a dual trigger (user + cron) or a retry double-applies (+2 sets twice = +4). Idempotence is
asserted for the pure function but not for the durable effect. There is also no week boundary /
timezone definition, so manual completion and cron can disagree on which sessions belong to the week.

## Decision

1. **User-action trigger for v1.** "Complete week" is an explicit user action (honors "no background
   jobs"). A cron, if added later, is a *fallback* only for never-completed weeks — not the primary path.
2. **Idempotency key.** A `WeeklyReviewRun (programId, weekNumber UNIQUE, inputSummary, outputAdjustment,
   appliedAt)` ledger (ADR-004) guards the write; a second trigger upserts the same row (overwrite, not
   accumulate).
3. **Absolute targets, immutable inputs.** `setDelta` becomes an absolute target (`sets = 9`), and the
   weekly summary is computed only from immutable logged data, never from already-adjusted next-week rows.
4. **Week boundary.** The program week is a closed interval in the user's stored timezone; manual
   completion is authoritative; late/make-up sessions after rollover attribute to the next week.

## Consequences

- Weekly review becomes synchronous and user-initiated; the UI needs a "your week is ready to review"
  entry point and a Flow-D confirm screen (see L5-4, L5-M3 applied edits).
- The `WeeklyReviewRun` ledger doubles as the audit trail Spec 03 §8 already asks for.
