# Implement

Guide the implementation of a specific feature from spec to working code.

## Usage
`/implement <feature-id>`

Where `<feature-id>` is like `F-001`, `F-008`, `F-013`, etc.

## Instructions

1. Read `docs/features/feature-tracker.md` and find the feature.
2. Read the source spec(s) listed in the feature's "Source" column.
3. Read the sprint plan to understand where this feature fits in the build order.
4. Check dependencies — are all upstream features implemented? If not, flag blockers.
5. Launch an Explore subagent to:
   - Find existing code patterns in the codebase that this feature should follow
   - Identify utility functions, types, or components that can be reused
   - Check if similar logic already exists elsewhere
6. Plan the implementation:
   - **Files to create/modify** with specific paths
   - **Types/interfaces** needed (reference the spec's type definitions)
   - **Pure function contract** (for engine features): exact input → output signature
   - **Test cases** from the spec's testing strategy
   - **UI components** needed (reference UIUX spec)
7. Implement in order:
   a. Types and interfaces
   b. Pure engine function (if applicable) with unit tests
   c. Database operations (Prisma queries/mutations)
   d. Server actions / API routes
   e. UI components
   f. Integration tests
8. After implementation, run the test suite and verify the feature's acceptance criteria.
9. Reference the feature's definition of done from the sprint plan.
