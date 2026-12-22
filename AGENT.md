# Agent Operating Guide

Use this file as the short operating manual for future coding agents in this repo.

## First Read

Start with:

1. `CLAUDE.md`
2. `docs/README.md`
3. `.graphify/README.md`
4. `.graphify/context-graph.json`
5. `docs/initial-researchs/01-PRD.md`
6. `docs/initial-researchs/02-Technical-Architecture.md`
7. Relevant sub-specs in `docs/initial-researchs/`

If working from branch-derived planning, also inspect:

- `origin/claude/prompt-engineering-research-architecture-6j3gng`
- `origin/claude/adversarial-arch-review-vtdhxm`

## Non-Negotiables

- Keep the MVP training core deterministic and explainable.
- Do not put ML in progression, weekly review, substitution, or analytics.
- Keep engine modules pure: no DB calls, no writes, no hidden side effects.
- Every plan-changing decision needs a user-facing `reason`.
- Do not scaffold beyond the requested phase.
- Do not erase user or branch work.
- Verify doc claims against the current repo before repeating them.

## Planning-Phase Default

The repo is still planning-first. Prefer tightening the product and architecture before code:

- Find contradictions across docs.
- Convert ambiguous decisions into ADRs.
- Add implementation-ready acceptance criteria.
- Identify tests before implementation.
- Preserve the true MVP boundary: Phases 1-3.
- Preserve durable context in `.graphify/context-graph.json`.

## Implementation Readiness Checklist

Before implementing a feature, confirm:

- Requirement source is known.
- Inputs and outputs are typed.
- Data model supports required persistence.
- UI has states for success, loading, empty, error, sparse data, and safety warnings.
- Engine behavior is pure and deterministic where applicable.
- Edge cases are listed.
- Tests are identified.
- Safety/privacy implications are handled.
- Feature does not violate locked constraints in `CLAUDE.md`.

If any Critical or High adversarial finding gates the feature, resolve or explicitly defer it before coding.

## Graphify Context Use

Graphify is the repo-local context graph for coding and planner agents.

Use it this way:

- Read `.graphify/context-graph.json` before planning or coding.
- Add durable decisions as `decision` nodes.
- Add durable unresolved issues as `risk` nodes.
- Link every new node to source docs, branches, workflows, or implementation targets.
- Validate JSON after edits with `python3 -m json.tool .graphify/context-graph.json >/tmp/graphify-context.json`.
- Do not store ephemeral command output or private secrets in Graphify.

## Adversarial Review Plan

For major planning or architecture changes, run the six-lens review:

- Sports science
- Architecture/data model
- Algorithm correctness
- Product/scope
- UX/explainability
- Business/safety/privacy

Each finding should include:

- Exact location
- Flaw
- Evidence
- Severity
- Proposed fix
- Disposition: apply, ADR, defer, or reject

Peer challenge the findings before treating them as final.

## Product Lens

The app should centralize the strongest parts of the current market:

- Static programs: structured periodization and credible programming.
- Workout loggers: fast set logging and history.
- Adaptive coaching apps: feedback loop from performance to next prescription.
- Exercise catalogs: searchable, tagged, substitution-ready movements.
- Analytics tools: visible strength, volume, adherence, and plateau signals.
- Future form tools: optional, isolated, privacy-conscious form checking.

The differentiator is not "AI." It is controlled adaptation with clear reasons.

## Scaffold Shape

When the user asks to scaffold, target:

- Next.js App Router + TypeScript
- Tailwind
- Prisma + Postgres
- Zod
- Vitest
- Playwright
- `lib/engine/*` for pure services
- `content/catalog/*` for seedable exercise content
- `tests/fixtures/*` for golden training cases

Build order:

1. Schema and catalog seed validation.
2. Auth and onboarding.
3. Program generation and display.
4. Workout logging.
5. Double progression and explained prescriptions.
6. Deload/sparse-data safety.
7. Substitution, weekly review, analytics later.

## Testing Expectations

Engine work needs:

- Golden examples from the PRD.
- Boundary tests for rep ranges, RIR, sparse logs, pain, deloads, and load rounding.
- Determinism tests: identical input gives identical output.
- Property/invariant tests where useful.
- Regression fixtures for adversarial findings.

UI work needs:

- Mobile-first checks.
- No text overlap.
- Fast logging path verified.
- Empty/error/sparse-data states.
- Accessibility labels and non-color-only state signaling.

## Safety Rules

Health-adjacent features are not casual polish:

- Include onboarding safety framing before prescriptive advice ships.
- Pain must block progression and offer stop/rest/professional-input paths.
- Load increases need safety copy.
- Under-18 handling, ToS/waiver, privacy, export/delete, and data retention need explicit planning.
- Do not store pose/keypoint or biometric-like data without a separate privacy/legal decision.

## Output Style

Keep agent outputs concise and decision-oriented:

- What changed
- Why it changed
- Files touched
- Tests or checks run
- Remaining risks

Avoid broad claims. Tie work back to docs, tests, and product constraints.
