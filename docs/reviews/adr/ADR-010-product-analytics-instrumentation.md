# ADR-010: Product analytics / event instrumentation

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L4-1 (High), L4-2 (Medium)
**Affects:** `docs/planning/PRD.md` §10, `docs/features/feature-tracker.md`, `docs/features/sprint-plan.md`

## Context

Every numeric success metric — onboarding completion >70%, workouts logged ≥2.5/wk, next-prescription
view rate >60%, deload acceptance >50%, week-4 retention >35% — is presented as a sprint Ship Gate, but
**no feature in F-001…F-033 builds product-analytics event capture.** The training analytics
(F-018…F-021) are e1RM/volume charts, not funnel/cohort/click instrumentation. So the gates are
un-evaluable as written: the MVP cannot measure whether it succeeded (L4-1). The targets themselves also
carry no baseline, benchmark, or rationale — bare "Target (early)" numbers (L4-2).

## Decision

1. Add an explicit **"Product analytics / event instrumentation"** feature (e.g. PostHog/Amplitude or a
   self-hosted event pipeline) scheduled in **Milestone 1**, covering screen-view, key-action (deload
   accept/snooze, prescription view), funnel, and cohort-retention events.
2. Until that exists, **demote the numeric targets from pass/fail Ship Gates to directional
   hypotheses** ("to be recalibrated post-beta"), and cite a source where one exists.

## Consequences

- Small added scope in M1, but it is what makes the entire measurement story real; without it the
  product's own KPIs are theater.
- Event capture of deload-accept/pain/RIR must respect the health-data classification in ADR-008.
