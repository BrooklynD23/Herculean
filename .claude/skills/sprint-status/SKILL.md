# Sprint Status

Show current milestone progress, blockers, and next steps.

## Usage
`/sprint-status`

## Instructions

1. Read `docs/features/sprint-plan.md` to get the milestone structure.
2. Read `docs/features/feature-tracker.md` for the complete feature list and identified gaps.
3. Check the current state of the codebase:
   - Run `git log --oneline -20` to see recent commits
   - Run `ls -la` at the project root to check for code directories (src/, app/, lib/, etc.)
   - Check if `package.json` exists (indicates code phase has started)
4. Determine the current milestone based on what exists:
   - **Pre-code:** No package.json or src/ directory → still in planning phase
   - **Milestone 1:** Scaffolding + schema + onboarding + generator
   - **Milestone 2:** Workout logger page
   - **Milestone 3:** Progression engine wired in
   - **Milestone 4:** Substitution + rotation + weekly review
   - **Milestone 5:** Analytics + charts + affinity
5. For the current milestone, report:
   - Features completed (with evidence from code/tests)
   - Features in progress
   - Features not started
   - Blockers (missing specs from the Gaps section of feature-tracker.md)
   - Definition of Done checklist status
6. Report the next 3 actionable tasks from the sprint plan.
