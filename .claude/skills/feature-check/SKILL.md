# Feature Check

Validate that a feature from the Feature Tracker is fully specified and ready to implement.

## Usage
`/feature-check <feature-id>`

Where `<feature-id>` is like `F-001`, `F-008`, `F-013`, etc.

## Instructions

1. Read `docs/features/feature-tracker.md` and find the feature by ID.
2. Trace the feature to its source spec(s) using the "Source" column.
3. Launch up to 2 Explore subagents to verify:
   - **Agent 1:** Does the data model (Architecture §5) have all the fields and relations this feature needs? Are there missing Prisma models?
   - **Agent 2:** Does the UI/UX spec cover all states for this feature? What does the user see on success, error, empty, and edge cases?
4. Check the following readiness criteria:
   - [ ] **Data model:** All required tables, fields, and relations exist in the Prisma schema
   - [ ] **Engine function:** The pure function contract is defined (input types, output types, algorithm)
   - [ ] **UI surface:** Every engine output has a corresponding UI element in the UIUX spec
   - [ ] **Edge cases:** Documented and handled (sparse data, missing data, conflicting signals)
   - [ ] **Testing strategy:** Specific tests described for this feature's engine logic
   - [ ] **Dependencies:** All upstream features (from the Dependencies column) are specified
   - [ ] **Acceptance criteria:** Clear, testable criteria exist
5. Output a readiness assessment:
   - **Ready / Needs Work / Blocked**
   - List of gaps with severity and specific spec locations to update
   - Estimated implementation complexity (XS/S/M/L/XL)
