# Spec Review

Perform a thorough review of a specification document for consistency, completeness, and feasibility.

## Usage
`/spec-review <spec-name>`

Where `<spec-name>` is one of: `exercise-database`, `progressive-overload`, `weekly-analysis`, `ml-form-check`, `variation-substitution`, `catalog-recommendations`, `PRD`, `Technical-Architecture`, `Business-Case`, `UIUX-Spec`.

## Instructions

1. Read the target spec from `docs/specs/<spec-name>.md` or `docs/planning/<spec-name>.md`.
2. Launch 3 Explore subagents in parallel:
   - **Agent 1:** Cross-reference every claim in the spec against all other specs. Report contradictions.
   - **Agent 2:** Check the data model in `docs/planning/Technical-Architecture.md` §5 — does the Prisma schema support every field and type this spec references?
   - **Agent 3:** Check `docs/planning/UIUX-Spec.md` — does the UI account for every state and output this spec produces?
3. Review the spec's testing strategy — are the tests sufficient to catch the edge cases listed?
4. Check against the 6 locked foundational decisions in CLAUDE.md — any violations?
5. Compile findings as a structured review:
   - **Contradictions** found across specs
   - **Data model gaps** (types/fields missing from Prisma schema)
   - **UI coverage gaps** (engine states with no UI surface)
   - **Missing edge cases** not addressed
   - **Testing gaps** in the spec's testing strategy
   - **Severity rating** for each finding (Critical/High/Medium/Low)
6. Present findings to user — do NOT modify documents.
