# Adversarial Architecture & Docs Review

A systematic red-team of the entire Overload planning corpus (the 4 planning docs, 6 component specs,
feature tracker, sprint plan, research-architect prompt, and `CLAUDE.md`). The corpus was written in a
single pass and is internally self-consistent *by construction* — so the goal here was to have outside
perspectives try to **break** it, rank what they found by severity, and apply the fixes that are safe
to apply now while routing genuinely architectural reversals to ADRs for sign-off.

## How it was run (orchestration)

```
                     ┌── L1 Sports-science ──┐
                     ├── L2 Architecture ─────┤
  Phase 1: fan-out   ├── L3 Algorithm corr. ──┤  6 adversarial reviewers, in parallel,
  (red-team)         ├── L4 Product / scope ──┤  each with a "find what's wrong, do not
                     ├── L5 UX / explainab. ──┤  praise" mandate + a shared finding template
                     └── L6 Business / safety ┘
                                │
                     ┌──────────┴───────────┐
  Phase 2: peer       round-robin: reviewer N's findings challenged by a different
  review              reviewer → CONFIRM / DOWNGRADE / UPGRADE / REJECT + add MISSED issues
                                │
  Phase 3: synthesis  dedupe, assign final severity, set disposition (Apply / ADR / Defer / Reject)
                                │
  Phase 4: apply      corrective doc edits + Proposed ADRs for architectural decisions
```

Each finding uses one template (mirroring the corpus's own explainability-first `reason`/severity
style): **ID · Location · Decision under review · Flaw · Reasoning/evidence · Severity · Proposed fix.**

The reviewers were told the v1 locked decisions (rule-based not ML; double progression; RIR; rotation
tiers; pure-function engines) are **constraints, not targets** — they critique execution *within* them
and may flag a locked decision as internally unsupported, but proposing to discard one is an ADR, not
an edit.

## How to read this folder

| File | What it is |
|---|---|
| **`flaw-register.md`** | **Start here.** The master, deduped, severity-ranked register with a disposition per finding. |
| `findings/L1..L6` | Raw per-lens red-team findings (Phase 1 output), full reasoning. |
| `peer-review.md` | Phase 2 round-robin verdicts (what got downgraded, what was missed). |
| `adr/ADR-NNN-*.md` | Proposed architectural decisions for the items that need sign-off. |

Applied corrective edits live in the source docs themselves, each under a dated
**"Adversarial Review Amendments (2026-06-26)"** section that cross-references the register IDs.

## Headline results

- **~100 findings** (75 from the 6 lenses + 25 MISSED in peer review), **0 rejected** as false — every
  one had a real doc basis. Peer review **downgraded 19** inflated severities and surfaced the 25 misses.
- **5 Critical:**
  1. **L1-1** — MEV/MAV/MRV volume landmarks are referenced as load-bearing thresholds everywhere but
     never numerically defined → the headline "adaptive volume" engine is unbuildable as written.
  2. **L2-2** — no `Affinity` or `Technique` Prisma model → two committed features can't persist.
  3. **L3-6** — the weekly per-muscle decision tree is additive `if`s, so a global volume cut and a
     per-muscle volume add both emit for the same muscle; the stated precedence isn't enforced.
  4. **L3-9** — "never again" (hard exclude) and "coverage is non-negotiable" are mutually
     unsatisfiable when a user bans every option in a required movement pattern.
  5. **L6-6** — the app auto-prescribes load increases with only a self-reported pain toggle as the
     safety gate and no consult-a-professional nudge on the load path: the top real-injury/liability vector.
- **The single biggest cross-cutting theme:** the *engines* are well-specified as pure functions, but
  the **data model, the orchestration between engines, and the numeric constants** that make them run
  are under-specified — three of the five Criticals and a large share of the Highs live in that seam.

## Caveat

Findings are spec-completeness and design critiques against *planning documents* ("no code has been
written"). "Unbuildable" means "cannot be built from the doc as written," not "the idea is wrong." The
review is deliberately adversarial; the corpus is unusually strong for a first draft, which is exactly
why it was worth stress-testing this hard.
