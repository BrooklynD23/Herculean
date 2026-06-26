# ADR-011: Monetization line, moat, and time-to-value

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L6-2, L6-3 (High), L6-1, L4-10, L4-M4 (Medium)
**Affects:** `docs/planning/Business-Case.md`, `docs/planning/PRD.md`, `docs/features/feature-tracker.md`

## Context

Three coupled business problems. **(1) Freemium contradiction (L6-2):** Free = "generate + log + basic
progression," Pro = analytics + variation + affinity. But "adaptation is THE differentiator" — so either
the free tier already delivers the core value (no reason to convert) or the differentiator is paywalled
(the acquisition pitch is false for free users). **(2) Time-to-value vs retention cliff (L6-3, L4-7):**
the adaptive "magic" (first increase wk4; plateau needs 3 exposures; deload needs 2 weeks) lands at or
after the W4 retention point the product is measured against — the differentiator is dormant exactly when
users churn. **(3) Moat (L6-1):** the docs concede the rules are "copyable" and fall back to curation +
UX discipline, the most imitable moat category, and circular (it needs the retention it's meant to
create). All paid value also sits in the latest, least-certain milestones (L4-M4); affinity's
explore/exploit + decay also graze the "no ML" line and are mislabeled "fast follow" (L4-10).

## Decision

1. **Resolve the free/Pro line** with an explicit principle: *the free tier must not close the adaptive
   loop on its own.* Either gate one clearly-adaptive hook (e.g. weekly review / deload reasoning) as the
   conversion trigger, or move to a flat subscription and drop freemium. Justify $7–9 feature-for-feature
   vs ≥2 named incumbents, or lower the anchor (Overload is web-only, no video/nutrition).
2. **Engineer an early aha** so value is felt before logging accrues: a credible day-1 *projected*
   progression/explanation from onboarding inputs. Re-baseline the PMF signal to W8/W12 if needed.
3. **Name one defensible wedge** (continuously-tuned substitution graph that improves with aggregate
   outcomes, or switching-cost/history depth, or an underserved niche) and quantify it; reposition
   "explainability" as a trust/conversion feature, not a moat.
4. Reclassify F-016/F-022/F-023 from "fast follow" to **major post-MVP initiatives** (own milestones);
   keep affinity deterministic or get an ADR explicitly permitting statistical personalization.

## Consequences

- Forces an honest monetization and defensibility story before build, rather than discovering at M5 that
  100% of paid value sits in the riskiest, latest work behind a churn cliff.
