# Overload — Planning Document Set

Planning docs for **Overload**, a training planner + workout logger + adaptive progression engine (web app). Working title; easily renamed.

**The one-line pitch:** a plan stable enough to measure progress, flexible enough to avoid boredom, and adaptive enough to prevent stagnation — and the user always understands *why* it changed.

## Documents

| # | Doc | What it covers |
|---|---|---|
| 01 | [PRD](01-PRD.md) | Problem, goals/non-goals, personas, feature priorities, progression & periodization logic, success metrics, release plan |
| 02 | [Technical Architecture](02-Technical-Architecture.md) | System diagram, tech stack & rationale, the pure-function engine layer, exercise DB design, Prisma data model, request lifecycles, security, build order |
| 03 | [Business Case & Use Cases](03-Business-Case.md) | Market gap, differentiation, concrete use cases, monetization, GTM, costs, risks, validation plan |
| 04 | [UI/UX Spec](04-UIUX-Spec.md) | Design principles, visual direction, page-by-page screens, interaction flows, component inventory, states, accessibility |

## Reading order
Start with the **PRD** for the *what* and *why*, then **Architecture** for the *how*, **UI/UX** for the *what it looks/feels like*, and **Business Case** for the *should-we and how-to-sell*.

## Foundational decisions (locked for v1)
- **Rule-based, not ML.** Progression is deterministic and explainable by design.
- **Double progression** as the v1 model; change only one major variable at a time.
- **RIR-based effort** instead of %1RM testing.
- **Controlled rotation:** anchors held 4–8 weeks, secondary 4–6, accessories 2–4 — never rotate everything.
- **Engines are pure functions** — unit-test them before wiring UI; they *are* the product.
- **Nutrition is deferred** to Phase 6; the data model leaves room for it.

## True MVP
Ship **Phases 1–3** (generate → log → explained progression). Phases 4–5 (variation engine + analytics) are the "clearly better than a static app" moment.
