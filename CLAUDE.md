# Herculean / Overload - Agent Context

## Project

Herculean is currently the repo for **Overload**, a planning-stage adaptive strength training web app.

Core promise: a plan stable enough to measure progress, flexible enough to avoid boredom, adaptive enough to prevent stagnation, and clear enough that the user always understands why it changed.

The product combines the useful parts of static training programs, workout loggers, adaptive coaching apps, exercise catalogs, analytics dashboards, and later optional form-checking into one explainable training system.

## Current Phase

This repository is still in **planning and specification**. There is no app scaffold on `main` yet. Treat the docs as the source of truth until implementation starts.

Do not start broad scaffolding or product implementation unless the user explicitly asks for it. Planning work should tighten specs, resolve contradictions, and prepare implementation-ready slices.

## Document Map

Current `main` paths:

- `README.md` - root placeholder.
- `docs/README.md` - planning document index.
- `docs/README1.md` - sub-spec index duplicate.
- `docs/initial-researchs/01-PRD.md` - product requirements, personas, MVP, roadmap.
- `docs/initial-researchs/02-Technical-Architecture.md` - planned stack, engine layer, data model, build order.
- `docs/initial-researchs/03-Business-Case.md` - market gap, monetization, GTM, validation.
- `docs/initial-researchs/04-UIUX-Spec.md` - mobile-first UI, logging flow, screens, states.
- `docs/initial-researchs/SUBSPEC-01-Exercise-Database.md` - exercise taxonomy and catalog requirements.
- `docs/initial-researchs/SUBSPEC-02-Progressive-Overload.md` - double progression and edge cases.
- `docs/initial-researchs/SUBSPEC-03-Weekly-Analysis.md` - weekly trend review and analytics.
- `docs/initial-researchs/SUBSPEC-04-ML-Form-Check.md` - post-MVP form-checking R&D.
- `docs/initial-researchs/SUBSPEC-05-Variation-Substitution.md` - rotation and substitution.
- `docs/initial-researchs/SUBSPEC-06-Catalog-Recommendations.md` - catalog expansion, techniques, affinity.

Branch ideas to preserve before implementation:

- `origin/claude/prompt-engineering-research-architecture-6j3gng` reorganizes docs into `docs/planning/`, `docs/specs/`, `docs/features/`, and `docs/prompts/`, and adds feature tracking plus sprint planning.
- `origin/claude/adversarial-arch-review-vtdhxm` adds a six-lens adversarial review, flaw register, peer review, and ADR-001 through ADR-011. Treat that branch as required planning input before scaffolding.

## Locked Product Constraints

Do not contradict these without an explicit user decision:

1. **Rule-based training core.** Progression, weekly review, substitution, and analytics are deterministic and explainable.
2. **No ML in MVP progression.** ML is walled off to optional form-checking R&D and possible offline constant tuning.
3. **Double progression first.** Hold load until all sets reach the top of the rep range with acceptable effort, then add load and reset.
4. **RIR-based effort.** Use practical RIR capture instead of regular %1RM testing.
5. **Controlled rotation.** Anchors stay stable for measurement; secondary/accessory lifts rotate deliberately.
6. **Pure engine functions.** Engine modules take structured input and return decisions; no DB calls or side effects inside.
7. **Explain every change.** Every prescription adjustment returns a user-facing `reason`.
8. **Nutrition is deferred.** Leave room in the model, but do not build it into the MVP.

## Planned Stack

Use this stack unless the user changes it:

- Next.js App Router, React, TypeScript
- Tailwind CSS
- Prisma
- PostgreSQL via Supabase or Neon
- Auth.js or Supabase Auth
- Zod validation
- Recharts
- Vitest for engine unit tests
- Playwright for critical flows
- Vercel hosting

The v1 architecture is a monolithic full-stack app. Do not introduce microservices for the MVP.

## Expected Future Structure

When implementation starts, scaffold toward:

- `app/` - Next.js App Router routes and layouts.
- `components/` - UI components.
- `lib/engine/` - pure domain services.
- `lib/engine/plan-generator/`
- `lib/engine/progression/`
- `lib/engine/weekly-review/`
- `lib/engine/substitution/`
- `lib/engine/rotation/`
- `lib/engine/analytics/`
- `content/catalog/` - exercise and technique seed content.
- `prisma/` - schema and migrations.
- `tests/fixtures/` - golden cases and seed fixtures.

## Engine Rules

- Engine functions are pure and deterministic.
- Engine outputs must include a non-empty `reason` whenever the output changes the user's plan.
- Persist audit data outside the engine; do not hide write behavior inside domain services.
- Unit-test engine logic before wiring UI.
- Use golden tests for the PRD progression table.
- Add branch tests, edge-case tests, property tests for invariants, and determinism tests.
- Exercise catalog coverage is a launch blocker, not filler content.

## Adversarial Planning Review

Before implementation, run or update an adversarial review across these lenses:

1. Sports science and training validity.
2. Architecture and data model.
3. Algorithm correctness and edge cases.
4. Product scope and milestone realism.
5. UX, explainability, and logging ergonomics.
6. Business, safety, privacy, and liability.

Use this flow:

1. Fan out independent reviewers.
2. Record findings with location, flaw, evidence, severity, and proposed fix.
3. Peer-challenge findings.
4. Dedupe into a flaw register.
5. Route architectural changes to ADRs.
6. Apply only safe doc fixes; keep major decisions explicit.

Known branch findings that should gate scaffolding:

- Define numeric engine constants before building volume logic.
- Complete the Prisma/data model for real engine needs.
- Decide engine write authority and reconciliation order.
- Make weekly review idempotent and timezone-defined.
- Resolve coverage versus "never again" exclusions.
- Lock auth, database, local dev, and row-isolation strategy.
- Treat health data, age gate, ToS, waiver, privacy, DPAs, and safety copy as launch blockers.
- Instrument product analytics before using numeric ship gates.
- Add kill, pivot, and rollback criteria to milestones.

## Product Quality Bar

- The workout logger must be faster than a notes app.
- Mobile gym use is the primary UX context.
- Use steppers, sliders, chips, and large tap targets over keyboard-heavy forms.
- Do not let explainability become notification noise; reason hierarchy and deduping matter.
- Pain handling must offer stop/rest/professional input, not only substitutions.
- Deloads should be offered with reasons and explicit accept/snooze semantics.
- Mid-workout data loss is a core product risk; design persistence before polishing charts.

## Research Workflow

For planning work:

1. Read the relevant source docs first.
2. Cross-reference PRD, architecture, UI/UX, business, and affected sub-specs.
3. Identify edge cases, dependencies, tests, and user impact.
4. Keep research agents read-only unless the user approves edits.
5. Prefer concise ADRs for decisions with meaningful tradeoffs.
6. Make recommendations implementation-ready.

For competitive or market claims, verify with current sources before treating them as facts.

## Graphify Context Preservation

Graphify is installed in `.graphify/` as a dependency-free context graph for cross-session continuity.

At session start, read:

1. `.graphify/README.md`
2. `.graphify/context-graph.json`

Use Graphify to preserve durable planning context, especially:

- Locked constraints.
- Source-doc relationships.
- Remote branch ideas.
- ADR gates and adversarial risks.
- Future implementation targets.

When adding durable context, update `.graphify/context-graph.json` and validate JSON with:

- `python3 -m json.tool .graphify/context-graph.json >/tmp/graphify-context.json`

Do not use Graphify as a scratchpad for transient command output.

## Commands

No package scaffold exists on current `main`.

When code exists, expected commands are:

- `npm run dev`
- `npm run test`
- `npm run lint`
- `npm run build`

Do not invent command results. If a command cannot run because scaffolding is absent, say so.

## Scaffolding Rules

- Start with Phase 1 only unless the user asks for a larger slice.
- Implement Phases 1-3 as the true MVP: generate, log, explained progression.
- Treat variation, analytics, affinity, PWA, nutrition, and ML form checking as fast-follow or later tracks.
- Every feature should trace back to a requirement, sub-spec, acceptance criteria, and test plan.
- Do not add AI branding or black-box behavior to the training core.
- Do not overbuild abstractions before the engine contracts are proven.
