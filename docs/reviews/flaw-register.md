# Overload — Adversarial Review: Master Flaw Register

**Date:** 2026-06-26 · **Method:** 6 parallel adversarial reviewers → round-robin peer review → synthesis
(see `README.md`). **Corpus:** the 4 planning docs, 6 specs, feature tracker, sprint plan,
research-architect prompt, and `CLAUDE.md` (post PR #1 merge).

This is the primary artifact. Each row is a deduped, peer-reviewed finding with its **final** severity
(after peer challenge) and a **disposition**:

- **Applied** — a corrective edit was made to the source doc this pass (see the doc's *Adversarial
  Review Amendments* section, dated 2026-06-26).
- **ADR-NNN** — an architectural/strategic decision that needs explicit sign-off; written as a
  Proposed ADR under `adr/` rather than silently changed.
- **Defer** — valid but out of scope for this pass (lower severity / future phase); recorded only.
- **Reject** — peer review killed it (none this round; L4-12 is a deliberately-recorded null).

Raw per-lens findings: `findings/L1..L6`. Peer verdicts & MISSED additions: `peer-review.md`.

## Severity summary (post peer-review)

| Severity | Count | IDs |
|---|---|---|
| **Critical** | 5 | L1-1, L2-2, L3-6, L3-9, L6-6 |
| **High** | 28 | L1-3, L1-4, L1-5, L1-10, L2-1, L2-3, L2-6, L2-7, L2-9, L2-10, L2-14, L2-M4, L3-1, L3-3, L3-7, L3-10, L3-11, L3-M1, L4-1, L4-3, L4-4, L4-7, L4-M1, L5-3, L5-4, L5-8, L5-M1, L6-2, L6-3, L6-5, L6-8, L6-10, L6-7, L6-M1, L6-M2 |
| **Medium** | ~40 | (see table) |
| **Low** | ~10 | L1-9, L1-11, L1-12, L1-M4, L2-15, L2-M5, L5-6, L5-7, L5-10, L5-M5 |
| **Null** | 1 | L4-12 |

> The High count in the table body exceeds the 28 headline because several Highs are cross-lens
> duplicates folded into one disposition (e.g. equipment vocabulary L2-10 ≡ L4-4; weekly idempotence
> L2-7 ≡ L3-10). Duplicates are noted in the Notes column and share an ADR/Applied target.

---

## CRITICAL

| ID | Lens | Title | Location | Raw→Final | Disposition | Notes |
|----|------|-------|----------|-----------|-------------|-------|
| L1-1 | Sci | MEV/MAV/MRV volume landmarks referenced everywhere but never numerically defined → volume engine unbuildable | weekly-analysis §2/§3, progressive-overload §5, exercise-database §6 | Crit→**Crit** | **ADR-007** + Applied (starter table) | The single strongest finding; the headline "adaptive" engine can't be evaluated without it. Ties L1-5, L2-13, L6-11. |
| L2-2 | Arch | No `Affinity` and no `Technique` Prisma model → F-022/F-023 cannot persist | Technical-Architecture §5 vs catalog-recommendations §4/§5 | Crit→**Crit** | **ADR-004** + Applied (schema) | Confirmed; also flagged by tracker §8. Root "data model under-specified." |
| L3-6 | Algo | Weekly per-muscle tree is additive `if`s; global `reduce_volume` + per-muscle `add sets` both emit for one muscle; stated precedence not enforced | weekly-analysis §4 | Crit→**Crit** | Applied (if/else-if + short-circuit) | The invariant names only deload, not adherence-cut. Contradictory output. |
| L3-9 | Algo | "Never again" hard-exclude vs "coverage non-negotiable" are mutually unsatisfiable when a user bans every option in a required pattern → filter returns ∅ | catalog-recommendations §5.3/§7 + variation-substitution §4 | Crit→**Crit** | **ADR-002** + Applied (precedence) | Two hard invariants collide with no tiebreak. |
| L6-6 | Safety | App auto-prescribes load increases (and autoregulation "good-day bump"); only safety gate is a self-reported pain toggle; no consult-professional nudge on the load path; no health screen/waiver | progressive-overload §3/§7, PRD §7, UIUX Flow B | Crit→**Crit** | **ADR-008** + Applied (disclaimer/screen) | Highest real-injury & liability vector. Beginners (Rachel) mis-rate RIR. |

---

## HIGH

| ID | Lens | Title | Location | Raw→Final | Disposition | Notes |
|----|------|-------|----------|-----------|-------------|-------|
| L1-3 | Sci | `minRIR(phase)` gate is backwards (RIR 0 still permits load increase in intensification); "0–1" is a range, not a scalar; contradicts PRD §8 (2–3/1–2/3–4) | progressive-overload §3, PRD §8 | High→**High** | Applied | Implementability blocker + source-of-truth conflict. |
| L1-4 | Sci | `fatigueLoad = Σ(sets×fatigueCost×stabilityDemand)` multiplies two ordinal scales; no units, no threshold; double-counts stability | weekly-analysis §3 | Crit→**High** | Applied (demote to relative trend) | Peer: only 1 of 4 deload triggers, so not system-blocking. |
| L1-5 | Sci | Fractional set-counting (`muscleEmphasis` credits) compared to hard-set-defined MEV/MAV/MRV bands → units mismatch, undercounts secondaries | progressive-overload §5, exercise-database §2.2 | High→**High** | **ADR-007** + Applied | Tied to L1-1; resolve in same constants ADR. |
| L1-10 | Sci | Weekly "avgRIR≥3 → push harder" branch is phase-unaware; fights base/deload prescription (RIR 3 is on-target there) | weekly-analysis §4 vs progressive-overload §3 | High→**High** | Applied | Cross-engine contradiction. |
| L2-1 | Arch | Two `Exercise` schemas presented as authoritative; Architecture §5 lacks `slug` + ~18 engine-consumed fields | Technical-Architecture §5 vs exercise-database §3 | Crit→**High** | Applied | Peer: Spec 01 §2 says it "extends" — resolution exists, so reconciliation not contradiction. |
| L2-3 | Arch | Rotation state (`tier`, `weeksSinceRotation`, last-rotated) assumed persistent but absent from `ProgramExercise` | variation-substitution §2, weekly-analysis §2 | High→**High** | **ADR-004** + Applied | Spec 05 §2 says tier "stored on ProgramExercise" — it isn't. |
| L2-6 | Arch | "No background jobs for v1" vs weekly-review "Vercel Cron nightly" — direct contradiction + N-user fan-out timeout | feature-tracker §4 vs Technical-Architecture §6 | High→**High** | **ADR-003** | ≡ L4-5 (trigger), L5-M3 (timezone). |
| L2-7 | Arch | Idempotency asserted but no run-ledger; weekly write to next-week rows double-applies on dual trigger/retry | weekly-analysis §8 | High→**High** | **ADR-003** + Applied | ≡ L3-10. |
| L2-9 | Arch | `slug` cross-ref convention vs schema FKs by `id`; reseed orphans logs; deprecated exercises not filtered from swaps | CLAUDE.md vs Technical-Architecture §5, variation-substitution §4 | High→**High** | **ADR-004** + Applied (status filter) | Sharpest data-integrity catch. |
| L2-10 | Arch | `UserProfile.equipment String[]` vs item-level equipment tags, no shared enum; `.every()` filter silently zeroes candidates, masked as catalog gap | feature-tracker §8, Technical-Architecture §3.4 | High→**High** | **ADR-006** | ≡ L4-4. Profile→tag mapping missing. |
| L2-14 | Arch | Auth/DB/local-DB forks unresolved and not independent; SQLite can't do `String[]`/`Json`; row-isolation mechanism unspecified | Technical-Architecture §2/§7/§8 | High→**High** | **ADR-005** | Blocks build-order step 1. |
| L2-M4 | Arch | No `userId` on nested Program rows; no per-request ownership guard → IDOR on `programExerciseId` | Technical-Architecture §5/§7, F-012 | —→**High** | **ADR-005** + Applied | App-layer half of L2-14. |
| L3-1 | Algo | Per-session progression and per-week review both write load; no precedence/write-authority | progressive-overload §3 vs weekly-analysis §4 | Crit→**High** | **ADR-001** | Peer narrowed to the `intensityChanges +load` lane. |
| L3-3 | Algo | `reduce` fires on `count(<repMin) ≥ ceil(targetSets/2)`; in a 2-set scheme one bad set deloads the weight; contradicts §8 "hold outlier" | progressive-overload §3 vs §8 | High→**High** | Applied (strict majority + wire §8) | |
| L3-7 | Algo | "No double-disruption" is a wish: rotation + volume-cut for same muscle both appended to one `WeeklyAdjustment`, no enforcing post-pass | variation-substitution §7 vs weekly-analysis §6 | High→**High** | Applied (post-pass) | |
| L3-10 | Algo | Weekly idempotence claimed but relative `setDelta` double-applies; no idempotency key | weekly-analysis §8 | High→**High** | **ADR-003** + Applied | ≡ L2-7. |
| L3-11 | Algo | `minRIR(intensification)="0–1"` is a range; per-session tree has no `phase==deload` gate → can increase load mid-deload | progressive-overload §3/§6 | High→**High** | Applied | ≡ part of L1-3; deload-gate is the unique half. |
| L3-M1 | Algo | The 7% e1RM cap (§4) is a sidecar never wired into the §3 tree; no insertion point/field | progressive-overload §3 vs §4 | —→**High** | Applied (Step 3b) | Same class as L3-3. |
| L4-1 | Prod | Every numeric success metric is unmeasurable — no product-analytics/event-instrumentation feature exists; sprint Ship Gates un-evaluable | PRD §10, feature-tracker §3/§7 | Crit→**High** | **ADR-010** | Peer: measurement gap, not a build blocker. |
| L4-3 | Prod | F-003 plan generator is P0 with "valid for ALL combinations" while §8 gap #1 admits split-selection logic is undefined | feature-tracker §5/§8, sprint-plan S2 | Crit→**High** | Applied (sequence + DoD) | Block on writing split-selection spec first. |
| L4-4 | Prod | Equipment vocabulary mismatch is MVP-blocking, mis-ranked as a flat gap | feature-tracker §8 | High→**High** | **ADR-006** | ≡ L2-10. |
| L4-7 | Prod | Circular retention↔logging↔engine: differentiator is dormant in week 1 where churn happens; no cold-start aha | PRD §4/§10, feature-tracker §7 | High→**High** | Applied (cold-start note) | ≡ L6-3 (time-to-value). |
| L4-M1 | Prod | No kill/pivot/rollback criteria at any milestone; no off-ramp if the engine proves subtly wrong | sprint-plan M3, PRD §11 | —→**High** | Applied (kill criteria) | Highest scope-governance gap. |
| L5-3 | UX | No hierarchy/dedup/stacking limit for `reason` banners; weekly screen emits 10–15; "explain everything" inverts to noise | UIUX §3.3/§5, weekly-analysis §6 | High→**High** | Applied (reason-density section) | `summaryHeadline` exists but spec never says to demote the rest. |
| L5-4 | UX | Deload accept/snooze flow asserted but snooze semantics undefined; scheduled-vs-fatigue deload snoozability unstated | progressive-overload §6, UIUX §6 | High→**High** | Applied (deload-offer spec) | Drives the >50% deload-acceptance metric. |
| L5-8 | UX | Pain toggle sits beside Complete in the one-handed thumb zone; accidental tap forces a swap (hard gate) and corrupts engine input | UIUX §3.3/§5, progressive-overload §3 | High→**High** | Applied (thumb-zone + confirm) | Strongest UX finding. |
| L5-M1 | UX | Data loss on mid-workout app/tab kill; offline logging deferred to P2 while MVP ships the logger; gyms have dead zones | PRD §6 (P2), UIUX §3.3, PRD §11 | —→**High** | Applied (mid-session persistence) | Data-integrity on the core surface. |
| L6-2 | Biz | Freemium split contradicts the thesis: if "basic progression" is free the aha is given away; if adaptation is gated the acquisition pitch is false | Business-Case §5 vs §1/§3 | High→**High** | **ADR-011** | Pricing also unjustified vs thinner product. |
| L6-3 | Biz | Time-to-value (first increase wk4, plateau needs 3 exposures) lands at/after the W4 retention cliff it's measured against | PRD §10, progressive-overload §6 | High→**High** | **ADR-011** + Applied (cold-start) | ≡ L4-7. |
| L6-5 | Biz | The named moat (curated DB) is the named bottleneck; under-tagged contraindications/joint-stress feed the safety path | Business-Case §7/§8, variation-substitution §4 | High→**High** | **ADR-008** (S&C sign-off gate) | Delivery risk + safety risk. |
| L6-7 | Safety | Pain → exercise *substitution* with no disclaimer/STOP-rest path in Spec 05; UC-5 uses retention framing on a safety decision | variation-substitution §5, UC-5 | Crit→**High** | **ADR-008** + Applied | Peer: standard practice w/ disclaimer → hardening, not Critical. |
| L6-8 | Safety | "On-device, keypoints-only" privacy is a policy not an enforceable property in a browser; stored pose keypoints are plausibly BIPA/GDPR-Art.9 biometric | ml-form-check §3/§7 | High→**High** | **ADR-008** (Defer w/ feature) | R&D/not-MVP, so High not Critical. |
| L6-10 | Safety | "Minimal PII" understates health-adjacent data (injuries, pain, body weight); export format undefined; no ToS/Privacy Policy/lawful basis | feature-tracker §8, Technical-Architecture §7 | High→**High** | **ADR-008** | |
| L6-M1 | Safety | No age gate / minor protection (COPPA/GDPR-child) while auto-prescribing load and collecting health data; GTM recruits teens | UIUX §3.1, Business-Case §6 | —→**High** | **ADR-008** | Compounds L6-6 + L6-10. |
| L6-M2 | Safety | No ToS/EULA/assumption-of-risk waiver → the "not medical advice" disclaimer is unenforceable; no liability shield | cross-cut | —→**High** | **ADR-008** | Legal foundation under the safety surface. |

---

## MEDIUM

| ID | Lens | Title | Location | Raw→Final | Disposition |
|----|------|-------|----------|-----------|-------------|
| L1-2 | Sci | Epley+RIR additive e1RM unvalidated; cap effectiveReps / use RIR→%1RM table | progressive-overload §4 | High→Med | Applied |
| L1-6 | Sci | Plateau over n=3 noisy points is statistically meaningless; 3 wks too eager | progressive-overload §6 | High→Med | Applied (lengthen window) |
| L1-7 | Sci | 7% e1RM/wk guardrail is unsourced and fires on smallest legal plate jump on light loads | progressive-overload §4 | Med→Med | Applied |
| L1-8 | Sci | `median(reps)` masks a failing set; golden row passes only by half-open-interval luck | progressive-overload §3 | Med→Med | Applied (all-sets gate) |
| L1-M1 | Sci | Deload trigger "2+ anchors plateaued same week" is structurally near-impossible to fire | progressive-overload §6 | —→Med | Applied (rolling window) |
| L1-M2 | Sci | Sparse guard lets a half-logged session drive a real load increase | progressive-overload §3/§8 | —→Med | Applied |
| L1-M3 | Sci | Deload has no re-entry/resumption rule → post-deload load cliff | progressive-overload §6 | —→Med | Applied |
| L2-4 | Arch | No substitution/telemetry log; affinity "swap-away" signal & "never re-suggest" have no storage | exercise-database §7, variation-substitution §6 | High→Med | ADR-004 + Applied |
| L2-5 | Arch | Real DB-bound aggregation layer hidden in an unspecified "thin wrapper," untested | weekly-analysis §8 | High→Med | Applied (name layer) |
| L2-8 | Arch | No engine versioning; historical decisions not reproducible | (no spec) | Med→Med | ADR-004 + Applied |
| L2-11 | Arch | No unit system stored; lb/kg collide in one Float column | Technical-Architecture §5 | Med→Med | ADR-004 + Applied |
| L2-12 | Arch | `SetLog` has no client idempotency key → offline/multi-device dupes or last-write-wins loss | Technical-Architecture §5, F-026 | Med→Med | ADR-004 + Applied |
| L2-13 | Arch | Golden tests & volume engine depend on constants with no numeric home (no `engine/config`) | progressive-overload §5, weekly-analysis §4 | High→Med | ADR-007 + Applied |
| L2-M1 | Arch | Secrets/env management entirely unspecified | Technical-Architecture §8 | —→Med | Applied (env inventory) |
| L2-M2 | Arch | Prisma + serverless connection pooling not addressed → connection exhaustion | Technical-Architecture §1/§2 | —→Med | Applied |
| L2-M3 | Arch | Seed/migration workflow has no idempotency/env guard; drafts may leak to runtime | exercise-database §6, Technical-Architecture §9 | —→Med | Applied |
| L2-M6 | Arch | Observability/audit claim unbacked (no decision-log sink; Sentry deferred past engine ship); health data in logs | Technical-Architecture §8 | —→Med | Applied |
| L3-2 | Algo | Half-open `[repMin,repMax)` routes maxed-but-not-all sessions to silent HOLD with no add-rep guidance | progressive-overload §3 | High→Med | Applied (with L1-8) |
| L3-4 | Algo | Sparse `<ceil(N/2)` vs §8 "≥half" diverge for even N → decision at exactly 50% logged | progressive-overload §3/§8 | Med→Med | Applied |
| L3-5 | Algo | Plateau (3 exposures) vs accessory rotation (2–4 wk) vs swap-reset are three unreconciled clocks; e1RM slope for n<3 undefined | progressive-overload §6, variation-substitution §3/§5 | High→Med | Applied (decouple + null slope) |
| L3-8 | Algo | `finalScore` mixes un-normalized ranges/signs; `similarity/goalFit` slash ambiguous | catalog-recommendations §6 | High→Med | Applied (normalize) |
| L3-12 | Algo | `round_to_increment` direction unspecified → "reduce 5%" can be 0% or wrong-way; breaks "deload always lowers" property | progressive-overload §3/§6 | Med→Med | Applied (floor for reduce) |
| L3-13 | Algo | similarity() 0.40 movementPattern term is constant after the hard pattern filter → zero ranking power | exercise-database §4 | Med→Med | Applied (renormalize post-filter) |
| L3-14 | Algo | Per-muscle branches are non-exclusive `if`s; gap at flat & 1<RIR<3; double-fire flat&≥MRV | weekly-analysis §4 | Med→Med | Applied (with L3-6) |
| L3-M2 | Algo | Pain gate is a binary unthresholded scalar; no mapping from per-set/per-joint pain; over-triggers whole-exercise swap | progressive-overload §3 | —→Med | Applied (derive + per-joint) |
| L3-M3 | Algo | High-`skillRequirement` lift that genuinely plateaus is held forever (skill-gate has no exposure escape) | weekly-analysis §4 | —→Med | Applied (time escape) |
| L3-M4 | Algo | Cosine `muscleOverlap` is NaN on zero vector and magnitude-blind (subset emphasis scores 1.0) | exercise-database §4 | —→Med | Applied (guard + metric) |
| L3-M5 | Algo | "logged" (Step 2) vs "completed" (Step 3) conflated; incomplete-but-logged sets' counting undefined | progressive-overload §3 | —→Med | Applied |
| L4-2 | Prod | Success targets pulled from air (no baseline/benchmark/rationale) | PRD §10 | Med→Med | ADR-010 + Applied (relabel) |
| L4-5 | Prod | §8 gap table is flat/unranked; blockers sit beside polish | feature-tracker §8 | High→Med | Applied (re-rank) |
| L4-6 | Prod | Exercise-DB curation (hundreds of tagged entries) dishonestly scoped as one Sprint-1 bullet | feature-tracker §4, sprint-plan S1 | High→Med | Applied (split + estimate) |
| L4-8 | Prod | Feature↔phase tags ("4-5"/"4+"/"1+") disagree with milestone placement; breaks CLAUDE.md "1:1" | feature-tracker, sprint-plan, CLAUDE.md | Med→Med | Applied (single phase/feature) |
| L4-9 | Prod | F-030 variant tooling tagged "1+" but parked in M6; inverted dependency with F-002 curation | feature-tracker §5, sprint-plan M6 | Med→Med | Applied |
| L4-10 | Prod | F-016/F-022/F-023 mislabeled "fast follow" — they're mega-projects; affinity explore/exploit grazes the "no ML" line | feature-tracker §5, PRD §6 | High→Med | ADR-011 + Applied (reclassify) |
| L4-11 | Prod | Subjective/untestable DoD items ("faster than a notes app", "credible", "readable") | sprint-plan | Med→Med | Applied (measurable proxies) |
| L4-M2 | Prod | M3 deload built on thinner signal than M4's F-016 defines → hidden rework dependency | sprint-plan M3/M4 | —→Med | Applied (note) |
| L4-M3 | Prod | Anti-persona leakage: Rachel + sparse/beginner machinery shade into the "total novice" anti-persona | PRD §4, feature-tracker §6 | —→Med | Applied (define cut) |
| L4-M4 | Prod | 100% of paid value sits in the latest, least-certain milestones (M4-5) | feature-tracker §7 | —→Med | ADR-011 |
| L5-2 | UX | Six failure states named but not designed (component/copy/placement); confidence=low is high-frequency | UIUX §6 | High→Med | Applied (design states) |
| L5-5 | UX | 8-step onboarding (7 mandatory, free-text injuries) vs >70% completion target | UIUX §3.1, PRD §10 | Med→Med | Applied (minimal-viable onboarding) |
| L5-9 | UX | "Repeat last set", session-end summary, analytics empty/error states — doc's own admitted gaps | feature-tracker §8, UIUX §3.3/§3.4 | Med→Med | Applied |
| L5-M2 | UX | No network-failure/loading/error/retry UX on any write surface (set complete, plan gen, weekly confirm) | UIUX §3.1/§3.3 | —→Med | Applied |
| L5-M3 | UX | "Complete week" has no timezone/boundary; manual vs cron can disagree on which sessions belong to the week | weekly-analysis §8, UIUX Flow D | —→Med | ADR-003 + Applied |
| L5-M4 | UX | First-session/no-history: "previous performance" and "pre-fill" have no defined behavior (every wk-1 exercise) | UIUX §3.3, progressive-overload §8 | —→Med | Applied |
| L6-1 | Biz | Stated moat is "copyable"; fallback (curation/UX) is weak & circular (depends on the retention it creates) | Business-Case §3/§8 | High→Med | ADR-011 |
| L6-4 | Biz | N=10–20 concierge cohort is statistically meaningless for a 35% W4 target; validates founder, not the engine | Business-Case §9 | Med→Med | Applied (separate validity Qs) |
| L6-9 | Safety | ML data-acquisition + bias audit are aspirational (no owner/budget/benchmark/threshold); unfundable vs stated cost | ml-form-check §5/§6/§9 | Med→Med | ADR-008 (Defer w/ feature) |
| L6-11 | Biz | MEV/MAV/MRV "made-up defaults" sold as Pro analytics (F-019) = false-precision; also push volume on shaky constants | progressive-overload §5, F-019 | Med→Med | ADR-007 + Applied (relabel) |
| L6-12 | Biz | GTM "publish the rules" accelerates commoditization; only organic channels; no CAC/LTV; email retention unspecified | Business-Case §6/§8 | Med→Med | Applied (note) |
| L6-M3 | Biz | Pro-tier payment/PCI/billing/tax/refunds unscoped; processor fees omitted from margins | Business-Case §5/§7 | —→Med | Applied (note) |
| L6-M4 | Safety | Coaching-cue content liability (negligent instruction) independent of the pain path; no editorial gate | ml-form-check §4, exercise-database `cues` | —→Med | ADR-008 |
| L6-M5 | Safety | No WCAG 2.1 AA target; color-only state signaling + gesture logging = ADA Title III exposure | UIUX throughout | —→Med | Applied (WCAG target) |
| L6-M6 | Safety | No breach/incident-response plan; sub-processor DPAs (Supabase/Neon/Vercel/Sentry) unaddressed | Technical-Architecture §7/§8 | —→Med | ADR-008 |

---

## LOW / NULL

| ID | Lens | Title | Final | Disposition |
|----|------|-------|-------|-------------|
| L1-9 | Sci | Rotation windows overlap (4–8/4–6/2–4); stagger invariant not proven constructible | Low | Applied (non-overlapping nominals) |
| L1-11 | Sci | "Where failure is safe" overstates; "almost never in deload" vs test "none"; `phaseFit` enum can't encode deload | Low | Applied (wording + threshold) |
| L1-12 | Sci | Autoregulation "expected RIR" reference undefined (optional feature) | Low | Applied (define reference) |
| L1-M4 | Sci | Epley/Brzycki average is unstable when fed out-of-range effectiveReps | Low | Applied (with L1-2) |
| L2-15 | Arch | `weeklyAdjustment(userWeek)` single-week input can't produce multi-week `performanceTrend` | Low | Defer (dup of L2-5; Spec 03 §2 pre-computes slope) |
| L2-M5 | Arch | No rate limiting/abuse controls on auth + mutation endpoints | Low | Applied (note) |
| L5-6 | UX | Grading widgets add clutter to the active set card; accidental "never again" needs confirm/undo | Low | Applied (grading at session-end + undo) |
| L5-7 | UX | RIR slider vs 6-segment control for a discrete decision-critical value | Low | ADR-009 |
| L5-10 | UX | Plan-editor measurability warning named, not designed | Low | Defer (P2) |
| L5-M5 | UX | Weekly-digest delivery has no permission/channel UX (email/web-push) | Low | Defer |
| L4-12 | Prod | (NULL) e1RM-for-tracking does NOT violate the "RIR not %1RM" non-goal | Null | Reject — no action (recorded for hygiene) |

---

## Disposition roll-up

- **ADRs written (Proposed):** ADR-001 … ADR-011 (see `adr/`). These gate the 5 Criticals and the
  architectural/strategic Highs.
- **Applied this pass:** corrective edits landed in all 6 specs + the 4 planning docs + feature
  tracker, each under a dated *Adversarial Review Amendments* section (and a few inline contradiction
  fixes). Engine-spec edits are the largest block (progression, weekly-analysis, catalog, exercise-db).
- **Deferred:** L2-15, L5-10, L5-M5 (low / P2 / duplicate).
- **Rejected:** none substantive; L4-12 is a recorded null finding.
