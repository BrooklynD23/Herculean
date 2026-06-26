# Research

Conduct deep research and brainstorming on a specific topic within the Overload project.

## Usage
`/research <topic>`

## Instructions

1. Read `docs/prompts/research-architect-prompt.md` to load the full research framework.
2. Identify which specs and features relate to `<topic>` by checking `docs/features/feature-tracker.md`.
3. Launch up to 3 Explore subagents in parallel to:
   - Cross-reference the topic across all spec files for consistency
   - Identify gaps, edge cases, and missing specifications
   - Find related decisions in other specs that may conflict or depend on this topic
4. If the topic involves external comparison (competitors, standards, best practices), launch a general-purpose subagent for web research.
5. Synthesize findings using the output templates from the research prompt:
   - **Gap Analysis Report** for missing or inconsistent specs
   - **Spec Amendment Proposal** for concrete changes needed
   - **Competitive Analysis** for external comparisons
6. Verify all findings against the quality gates checklist before presenting.
7. Present structured recommendations to the user — do NOT modify any documents.
