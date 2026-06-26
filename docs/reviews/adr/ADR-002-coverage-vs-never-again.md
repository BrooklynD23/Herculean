# ADR-002: Coverage precedence over "never again"

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L3-9 (Critical)
**Affects:** `docs/specs/catalog-recommendations.md`, `docs/specs/variation-substitution.md`

## Context

Two invariants are each declared non-negotiable and collide. "Never again" (Spec 06 §5.3) is "the one
true hard exclude" and feeds the substitution FILTER (Spec 05 §4) as a hard drop. "Coverage is
non-negotiable" (Spec 06 §7.1) says a required movement pattern must always be trainable. If a user
marks every viable option in a required pattern (e.g. all horizontal-push options on their equipment,
which can be as few as the coverage minimum of 3) "never again," the FILTER returns ∅ — and the
coverage fallback ("keep the original") points at an exercise that is itself banned. The system must
either train zero of a required pattern or surface a banned exercise; both violate a stated invariant.

## Decision

**Coverage outranks "never again."** "Never again" is a hard exclude *only while at least one other
viable option remains in the required pattern*. When excluding the last viable option in a required
pattern, the engine automatically **downgrades that exclusion to "strongly down-weighted,"** re-admits
the least-disliked option, and surfaces it explicitly:

> "You've excluded every chest-press option we can give you. We've re-added the least-disliked one so
> chest still gets trained — add equipment or un-exclude one to get more choice."

The precedence `coverage > never-again` is stated once in both specs and covered by a test: *ban all
options in a required pattern → engine returns the least-disliked with the coverage-override reason,
never ∅ and never a silently-banned exercise.*

## Consequences

- "Never again" becomes *contextual*, not absolute — acceptable because the alternative is an
  untrainable muscle. The UI must communicate the override so the user isn't surprised to see a banned
  exercise reappear.
- Requires the exclusion store from ADR-004 to distinguish "hard exclude" from "auto-downgraded for
  coverage" so the override is auditable and reversible.
