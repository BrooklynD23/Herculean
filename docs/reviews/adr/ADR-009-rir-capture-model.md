# ADR-009: RIR capture model vs the logging-speed promise

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L5-1 (High), L5-7 (Low)
**Affects:** `docs/planning/UIUX-Spec.md`, `docs/specs/progressive-overload.md`

## Context

The product's central UX promise is "logging faster than a notes app, zero keyboard" (UIUX §1, F-005),
but the engine makes per-set RIR a **non-optional** field (`SetPerformance.rir`) and gates load
increases on `every set.rir >= minRIR(phase)` (Spec 02 §3). RIR is not a tap — it's a subjective
effort judgment the lifter must form, then dial in, for every working set. The progression spec has a
sparse-*count* guard but **no missing-*field*** path, so there is no documented way for the engine to
run without per-set RIR. If users default the slider to go fast, the engine's primary signal is
fiction. The speed promise and the data-quality requirement are unreconciled (L5-1). Relatedly, RIR is a
6-value discrete, decision-critical input rendered as a drag-*slider*, which is poor for precise
one-handed selection and screen readers (L5-7).

## Decision

Resolve the tension explicitly (one of):
- **(a, recommended)** Replace the 0–5 RIR slider with a **3-chip "easy / hard / max" control** mapped to
  RIR bands — one tap, far lower judgment+precision cost, screen-reader friendly, and good enough for
  the gates. Capture finer RIR only when the user opts in.
- **(b)** Capture RIR **once per exercise (last set only)** rather than per set, and document the accuracy
  cost in the progression spec.
- **(c)** Make RIR **optional per set** with an explicit "didn't judge effort" path **and** add the
  corresponding missing-field degrade branch to Spec 02 §3 (currently absent).

Whichever is chosen, "repeat last set" must **not** silently copy RIR (that fabricates the signal); RIR
is re-read or clearly flagged as inherited.

## Consequences

- Until this is decided, F-005's "faster than a notes app" acceptance criterion is untestable and the
  principle is aspirational. (a) changes the SetRow component and the engine's RIR resolution; it is the
  smallest change that makes the speed promise credible without starving the engine.
