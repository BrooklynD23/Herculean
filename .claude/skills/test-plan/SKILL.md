# Test Plan

Generate a comprehensive test plan for a specific engine module based on its specification.

## Usage
`/test-plan <module>`

Where `<module>` is one of: `plan-generator`, `progression`, `weekly-review`, `substitution`, `rotation`, `analytics`, `affinity`, `exercise-db`.

## Instructions

1. Map the module to its spec:
   - `plan-generator` → Architecture §3.1
   - `progression` → `docs/specs/progressive-overload.md`
   - `weekly-review` → `docs/specs/weekly-analysis.md`
   - `substitution` → `docs/specs/variation-substitution.md`
   - `rotation` → `docs/specs/variation-substitution.md` §2-3
   - `analytics` → `docs/specs/weekly-analysis.md` §7
   - `affinity` → `docs/specs/catalog-recommendations.md` §5
   - `exercise-db` → `docs/specs/exercise-database.md`
2. Read the spec's testing strategy section thoroughly.
3. Launch an Explore subagent to find all edge cases mentioned across ALL specs that could affect this module.
4. Generate a test plan organized as:

   **A. Golden-case table tests**
   - Happy-path scenarios from the spec with exact expected outputs
   - The PRD §7 progression table if applicable

   **B. Branch coverage tests**
   - One test per decision branch in the algorithm
   - Include the specific input that triggers each branch

   **C. Edge case tests**
   - Sparse/missing data
   - Boundary values (exactly at thresholds)
   - Contradictory inputs
   - Zero/null/empty inputs

   **D. Property tests**
   - Invariants that must always hold (e.g., "load never increases when any set is below range")
   - Monotonicity properties
   - Determinism: identical input → identical output

   **E. Integration tests**
   - How this module interacts with upstream/downstream modules
   - End-to-end scenarios spanning multiple modules

   **F. Regression corpus**
   - Fixture data representing realistic logged weeks
   - Snapshot-based testing for behavior change detection

5. For each test, provide:
   - Test name (descriptive)
   - Input fixture (exact data)
   - Expected output or assertion
   - Which spec section it validates
