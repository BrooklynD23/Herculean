# Sub-Specs — Component Deep Dives

Component-level specifications derived from `02-Technical-Architecture.md`. Each maps to a module in the engine layer and can be built and tested independently.

| # | Sub-spec | Component | ML? | In MVP? |
|---|---|---|---|---|
| 01 | [Exercise Database & Tagging](SUBSPEC-01-Exercise-Database.md) | `engine/exercise-db` + data model | No | Yes (Phase 1) |
| 02 | [Progressive Overload Algorithms](SUBSPEC-02-Progressive-Overload.md) | `engine/progression` | No (deliberately) | Yes (Phase 3) |
| 03 | [Weekly Analysis & Adaptive Improvement](SUBSPEC-03-Weekly-Analysis.md) | `engine/weekly-review` + `engine/analytics` | No | Yes (Phase 4–5) |
| 04 | [ML / AI Models — Form Checking](SUBSPEC-04-ML-Form-Check.md) | `services/vision` (isolated) | **Yes** | **No — opt-in R&D track** |
| 05 | [Variation & Substitution](SUBSPEC-05-Variation-Substitution.md) | `engine/substitution` + `engine/rotation` | No | Yes (Phase 4) |
| 06 | [Catalog Population & Preference-Driven Recommendations](SUBSPEC-06-Catalog-Recommendations.md) | `content/catalog` + `engine/affinity` + `engine/recommend` | No | Core: yes · Affinity: Phase 4–5 |

## The one decision that ties these together

**The training core is deterministic and explainable; ML is walled off.** Progression (02), weekly analysis (03), and substitution (05) are pure rule-based functions — auditable, testable, and each emits a human-readable `reason`. That explainability is the product's trust mechanism and its moat.

ML earns its place in exactly one user-facing feature — **form checking (04)** — and that's scoped as an opt-in, on-device, precision-first R&D track that ships *after* the deterministic core is validated, never as part of the MVP. The only place ML may ever touch progression is offline *tuning of rule constants*, with a human in the loop — never live black-box control of a user's weights.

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
   │  └── affinity score biases selection (06): grade it 👎 → see it less, 👍 → see it more
   ▼
Form Check (04, optional) ──additive, isolated, never blocks the above──
```

**Catalog (06)** feeds the whole pipeline: a curated core + generated variants supply the exercises, a small technique catalog layers on top, and per-user grading (explicit + implicit) tilts recommendations without breaking coverage, anchor stability, or variety.

## Build order
01 → 02 → 03 → 05 (the deterministic engine, fully shippable). 04 only after traction.
