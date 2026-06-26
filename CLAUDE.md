# Overload — Claude Code Project Context

## Project

Overload is a training planner, workout logger, and adaptive progression engine (web app). Core promise: "A plan stable enough to measure progress, flexible enough to avoid boredom, and adaptive enough to prevent stagnation — and the user always understands *why* it changed."

## Current Phase

**Planning and specification.** No code has been written. The repository contains planning documents, component specs, and development infrastructure under `docs/`.

## Tech Stack (planned)

- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS, Recharts
- **Backend:** Next.js server actions + route handlers (monolithic for v1)
- **Database:** PostgreSQL (Supabase or Neon), ORM: Prisma
- **Auth:** Auth.js or Supabase Auth
- **Validation:** Zod
- **Testing:** Vitest (engine units) + Playwright (critical flows)
- **Hosting:** Vercel (app) + Supabase/Neon (database)

## Repository Structure

```
docs/
├── README.md                    # Master documentation index
├── planning/                    # Core planning docs
│   ├── PRD.md                   # Product requirements, personas, features, roadmap
│   ├── Technical-Architecture.md # System design, tech stack, data model, build order
│   ├── Business-Case.md         # Market analysis, monetization, GTM, risks
│   └── UIUX-Spec.md             # Page-by-page screens, components, interactions
├── specs/                       # Component-level sub-specs
│   ├── README.md                # Component index with dependency graph
│   ├── exercise-database.md     # Exercise taxonomy, tags, curation governance
│   ├── progressive-overload.md  # Double progression algorithms, edge cases
│   ├── weekly-analysis.md       # Weekly trend analysis, decision tree
│   ├── ml-form-check.md         # Form checking R&D (NOT MVP)
│   ├── variation-substitution.md # 3-tier rotation, substitution engine
│   └── catalog-recommendations.md # Catalog, techniques, affinity/grading
├── features/                    # Feature tracking and sprint planning
│   ├── feature-tracker.md       # Complete feature inventory (F-001 to F-033)
│   └── sprint-plan.md           # Milestones mapped to 6-phase roadmap
└── prompts/                     # Agent prompts and workflows
    └── research-architect-prompt.md # Research & brainstorming agent instructions
```

## Foundational Decisions (locked for v1, do not contradict)

1. **Rule-based, not ML.** Progression is deterministic and explainable.
2. **Double progression** as the v1 model; change only one major variable at a time.
3. **RIR-based effort** (0-5 scale) instead of %1RM testing.
4. **Controlled rotation:** anchors 4-8 weeks, secondary 4-6, accessories 2-4.
5. **Engines are pure functions** — no side effects, no DB calls inside.
6. **Nutrition deferred** to Phase 6.

## Key Architecture

- Monolithic Next.js app for v1
- Engine layer at `lib/engine/` as pure TypeScript functions
- Engine modules: `plan-generator`, `progression`, `weekly-review`, `substitution`, `rotation`, `analytics`, `affinity`
- Pure function contract: given performance data in, return prescription decision + reason out

## Commands

When code exists:
- `npm run dev` — start development server
- `npm run test` — run Vitest unit tests
- `npm run lint` — lint with ESLint
- `npm run build` — production build

## Conventions

- All engine functions must return a `reason: string` explaining the decision
- Exercise DB uses `slug` (not `id`) for cross-referencing — catalog can be reseeded without orphaning history
- Prisma schema is the source of truth for the data model
- Documents use Markdown; specs reference each other by relative path
- Features are tracked by ID (F-001 through F-033) in `docs/features/feature-tracker.md`
- Milestones map 1:1 to the 6-phase roadmap in `docs/features/sprint-plan.md`

## Research Workflow

For deep research and brainstorming, load `docs/prompts/research-architect-prompt.md` — it contains structured instructions for using subagents, cross-referencing specs, and producing standardized output.
