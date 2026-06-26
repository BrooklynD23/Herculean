# Component Sub-Specs — Deep Dives

Component-level specifications derived from [Technical Architecture](../planning/Technical-Architecture.md). Each maps to a module in the engine layer and can be built and tested independently.

| Sub-spec | Component | ML? | In MVP? |
|----------|-----------|-----|---------|
| [Exercise Database & Tagging](exercise-database.md) | `engine/exercise-db` + data model | No | Yes (Phase 1) |
| [Progressive Overload Algorithms](progressive-overload.md) | `engine/progression` | No (deliberately) | Yes (Phase 3) |
| [Weekly Analysis & Adaptive Improvement](weekly-analysis.md) | `engine/weekly-review` + `engine/analytics` | No | Yes (Phase 4-5) |
| [ML / AI Models — Form Checking](ml-form-check.md) | `services/vision` (isolated) | **Yes** | **No — opt-in R&D track** |
| [Variation & Substitution](variation-substitution.md) | `engine/substitution` + `engine/rotation` | No | Yes (Phase 4) |
| [Catalog Population & Preference-Driven Recommendations](catalog-recommendations.md) | `content/catalog` + `engine/affinity` + `engine/recommend` | No | Core: yes, Affinity: Phase 4-5 |

## The one decision that ties these together

**The training core is deterministic and explainable; ML is walled off.** Progression, weekly analysis, and substitution are pure rule-based functions — auditable, testable, and each emits a human-readable `reason`. That explainability is the product's trust mechanism and its moat.

ML earns its place in exactly one user-facing feature — **form checking** — and that's scoped as an opt-in, on-device, precision-first R&D track that ships *after* the deterministic core is validated, never as part of the MVP.

## How the components feed each other

```
Exercise DB & tags (01)
   │  supplies muscleEmphasis, fatigueCost, stabilityDemand, patterns, contraindications
   ▼
Progression (02) ──per-session load/rep decisions──┐
   │                                                │
   ▼                                                ▼
Weekly Analysis (03) ──diagnoses trends/volume/fatigue──► adjusts volume, intensity,
   │                                                        triggers deload, requests swaps
   ▼
Variation & Substitution (05) ──tag-scored, anchor-protected swaps──► next ProgramWeek
   │  ▲
   │  └── affinity score biases selection (06): grade it downvote → see it less, upvote → see it more
   ▼
Form Check (04, optional) ──additive, isolated, never blocks the above──
```

**Catalog (06)** feeds the whole pipeline: a curated core + generated variants supply the exercises, a small technique catalog layers on top, and per-user grading (explicit + implicit) tilts recommendations without breaking coverage, anchor stability, or variety.

## Build order

Exercise DB (01) → Progression (02) → Weekly Analysis (03) → Variation (05) — the deterministic engine, fully shippable. Form Check (04) only after traction.
