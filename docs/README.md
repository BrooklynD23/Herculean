# Overload — Documentation Index

Planning docs for **Overload**, a training planner + workout logger + adaptive progression engine (web app).

**The one-line pitch:** a plan stable enough to measure progress, flexible enough to avoid boredom, and adaptive enough to prevent stagnation — and the user always understands *why* it changed.

---

## Directory Map

| Directory | What's inside |
|-----------|--------------|
| [`planning/`](planning/) | Core planning docs — PRD, Architecture, Business Case, UI/UX Spec |
| [`specs/`](specs/) | Component-level sub-specs — Exercise DB, Progression, Weekly Analysis, ML/Form Check, Variation, Catalog |
| [`features/`](features/) | Feature registry, milestones, and sprint planning |
| [`prompts/`](prompts/) | Agent prompts for research, brainstorming, and development workflows |

---

## Planning Documents

| Doc | What it covers |
|-----|---------------|
| [PRD](planning/PRD.md) | Problem, goals/non-goals, personas, feature priorities, progression & periodization logic, success metrics, release plan |
| [Technical Architecture](planning/Technical-Architecture.md) | System diagram, tech stack & rationale, the pure-function engine layer, exercise DB design, Prisma data model, request lifecycles, security, build order |
| [Business Case](planning/Business-Case.md) | Market gap, differentiation, concrete use cases, monetization, GTM, costs, risks, validation plan |
| [UI/UX Spec](planning/UIUX-Spec.md) | Design principles, visual direction, page-by-page screens, interaction flows, component inventory, states, accessibility |

**Reading order:** Start with the **PRD** for the *what* and *why*, then **Architecture** for the *how*, **UI/UX** for the *what it looks/feels like*, and **Business Case** for the *should-we and how-to-sell*.

---

## Component Sub-Specs

See the [specs index](specs/README.md) for the full dependency graph and build order.

| Sub-spec | Component | In MVP? |
|----------|-----------|---------|
| [Exercise Database](specs/exercise-database.md) | `engine/exercise-db` | Yes (Phase 1) |
| [Progressive Overload](specs/progressive-overload.md) | `engine/progression` | Yes (Phase 3) |
| [Weekly Analysis](specs/weekly-analysis.md) | `engine/weekly-review` + `engine/analytics` | Yes (Phase 4-5) |
| [ML Form Check](specs/ml-form-check.md) | `services/vision` | No — R&D track |
| [Variation & Substitution](specs/variation-substitution.md) | `engine/substitution` + `engine/rotation` | Yes (Phase 4) |
| [Catalog & Recommendations](specs/catalog-recommendations.md) | `content/catalog` + `engine/affinity` | Core: yes, Affinity: Phase 4-5 |

---

## Operational Documents

| Doc | What it covers |
|-----|---------------|
| [Feature Tracker](features/feature-tracker.md) | Complete feature inventory with priorities, phases, acceptance criteria |
| [Sprint Plan](features/sprint-plan.md) | Milestones mapped to 6-phase roadmap with sprint breakdowns |
| [Research Architect Prompt](prompts/research-architect-prompt.md) | Agent instructions for deep research, brainstorming, and gap analysis |

---

## Foundational Decisions (locked for v1)

- **Rule-based, not ML.** Progression is deterministic and explainable by design.
- **Double progression** as the v1 model; change only one major variable at a time.
- **RIR-based effort** instead of %1RM testing.
- **Controlled rotation:** anchors held 4-8 weeks, secondary 4-6, accessories 2-4 — never rotate everything.
- **Engines are pure functions** — unit-test them before wiring UI; they *are* the product.
- **Nutrition is deferred** to Phase 6; the data model leaves room for it.

## True MVP

Ship **Phases 1-3** (generate → log → explained progression). Phases 4-5 (variation engine + analytics) are the "clearly better than a static app" moment.
