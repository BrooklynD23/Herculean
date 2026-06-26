# L4 — Product / PRD & Scope (Adversarial Red-Team)

Audited: docs/planning/PRD.md, docs/features/feature-tracker.md, docs/features/sprint-plan.md (+ CLAUDE.md, Technical-Architecture.md, Business-Case.md for cross-checks).

---

```
ID: L4-1      Location: docs/planning/PRD.md#10 (Success metrics); feature-tracker.md#3
Decision/claim under review: Five success metrics with hard numeric targets — "Next prescription view rate > 60%", "Deload acceptance rate > 50%", "Workouts logged/active user/week >= 2.5", "Onboarding completion > 70%", "Week-4 retention > 35%".
Flaw: Unmeasurability. Not one of these is instrumented anywhere in the feature set. There is NO analytics-event / telemetry / funnel-tracking feature (F-001..F-033 contains none; grep for "instrument|telemetry|analytics event|funnel" across docs returns zero product-analytics capability). F-018..F-021 are *training* analytics (e1RM, volume), not *product* analytics. "Next prescription view rate" and "Deload acceptance rate" require event capture (screen-view events, accept/snooze click events) that no feature builds. "Onboarding completion rate" and "Week-4 retention" require a funnel/cohort pipeline that does not exist.
Reasoning/evidence: feature-tracker §7 ties each business objective to F-xxx features but maps "Onboarding completion >70%" to F-001 (the form itself, which does not emit completion telemetry) and engagement to F-005/F-008 (which write SetLogs, not analytics events). The metrics are presented as ship gates in sprint-plan §Overview ("Ship Gate: >60% view next prescription", ">35% retention") yet nothing in any sprint produces the data to evaluate the gate. The gates are therefore un-passable as written.
Severity: Critical
Proposed fix: Add an explicit F-0xx "Product analytics / event instrumentation" feature (PostHog/Amplitude or self-hosted events) scheduled in Milestone 1, OR demote every numeric target to "qualitative goal, instrumentation TBD" and remove them from sprint Ship Gates. An ADR on the analytics stack is warranted.
```

```
ID: L4-2      Location: docs/planning/PRD.md#10; feature-tracker.md#3
Decision/claim under review: Targets ">35% W4 retention", ">50% deload acceptance", ">60% prescription view", ">=2.5 logged/week" presented as "Target (early)".
Flaw: Unjustified / pulled-from-air targets. No baseline, no benchmark source, no rationale for any specific number. "Deload acceptance > 50%" and "prescription view > 60%" in particular are novel metrics with no industry comparable; picking 50/60 is arbitrary. There is no plan for how a solo dev with zero users sets, let alone validates, an "early" target.
Reasoning/evidence: PRD §10 column header is literally "Target (early)" with bare numbers and a "Why it matters" column that justifies the *metric's relevance* but never the *threshold*. Contrast F-002's target (">=3 per cell") which has an engineering rationale; these have none.
Severity: Medium
Proposed fix: Label these "directional hypotheses, not pass/fail gates" until a beta cohort exists; cite a source (e.g. fitness-app retention benchmarks) or mark explicitly as guesses to be recalibrated post-beta.
```

```
ID: L4-3      Location: feature-tracker.md#5 F-003; feature-tracker.md#8 gap #1; sprint-plan.md#Sprint 2
Decision/claim under review: F-003 Plan generator is P0 Phase 1 with acceptance "Generates valid periodized plan for ALL goal/experience/days combinations" — yet §8 gap #1 admits "Plan generation algorithm's split-selection logic is high-level (Architecture §3.1)... Can't implement F-003 without detailed rules."
Flaw: Direct self-contradiction / unbuildable-as-specified. The acceptance criterion demands universal correctness over the full combinatorial input space (4 goals × 3 experience × ~5 day-counts × equipment × timeframe), while the tracker's own gap list states the core algorithm needed to build it does not yet exist. A P0 Milestone-1 feature is gated on an unwritten spec the doc itself flags as missing.
Reasoning/evidence: sprint-plan Sprint 2 schedules F-003 with one bullet ("split selection, pattern allocation, exercise selection, phase stamping") and Sprint-1 DoD "Plan is periodized correctly for ALL goal/experience/days combinations" — committing to exhaustive correctness on top of admittedly-undefined rules. "Valid for ALL combinations" is also untestable: the combination space is unenumerated and there is no oracle defining "valid."
Severity: Critical
Proposed fix: Block F-003 on writing the detailed split-selection spec/pseudocode FIRST (promote gap #1 to a Sprint-0 deliverable). Rewrite the acceptance criterion to enumerate a finite matrix of supported combinations with a concrete validity checklist (correct day count, no equipment-impossible exercises, phase map sums to timeframe), not "ALL ... combinations."
```

```
ID: L4-4      Location: feature-tracker.md#8 (gap #4); F-001/F-002/F-003
Decision/claim under review: §8 lists "UserProfile.equipment is String[] but exercise DB uses specific equipment tags — vocabulary mismatch" as a generic "gap," not phase-tagged, implicitly deferrable.
Flaw: Mis-ranked severity — this is MVP-blocking, not "later." Equipment is the join key between onboarding (F-001), exercise selection in the plan generator (F-003: "exercise selection... equipment-aware") and the DB (F-002). If the onboarding free-string equipment vocabulary doesn't match the DB's equipment enum, F-003 cannot filter exercises and produces invalid plans — failing F-003's own acceptance and the Milestone-1 ship gate.
Reasoning/evidence: F-003 depends on F-001 + F-002; F-002 acceptance is "≥3 per (pattern × equipment profile) cell" — that cell is *defined by* the equipment vocabulary. A mismatch invalidates the coverage gate too. The §8 table gives it the same flat weight as cosmetic gaps like "repeat last set interaction undefined."
Severity: High
Proposed fix: Promote to a Sprint-1 blocker; define a single shared equipment enum (ADR) consumed by Zod onboarding schema, exercise seed, and generator before any of F-001/F-002/F-003 start.
```

```
ID: L4-5      Location: feature-tracker.md#8 (whole table); PRD §6/§11
Decision/claim under review: All 12 gaps in §8 are presented in one flat table with no severity/phase ranking ("Issues discovered during feature extraction that need specification").
Flaw: Incoherent prioritization. MVP-blocking gaps (split-selection #1, equipment vocab #4, "complete week" trigger mechanics #8) sit beside genuinely-deferrable polish (data export format, email notifications, analytics empty states). Treating them as equivalent hides three Phase-1/Phase-3 blockers. Gap #8 ("'Complete week' trigger mechanics undefined — manual vs cron vs automatic?") directly blocks the weekly-review/deload flow yet PRD §11 risk table and Technical-Architecture claim "no background jobs for v1" — so the trigger MUST be user-driven, but that decision is unmade.
Reasoning/evidence: Tech-objective "Sub-second engine, no background jobs for v1" conflicts with an undefined "complete week" trigger; if there's no cron, weekly review (F-016/F-017, Phase 4-5) and even deload offers must be synchronously user-triggered, an unscoped UX decision.
Severity: High
Proposed fix: Re-tag every §8 gap with (a) blocking phase and (b) severity. Resolve #1, #4, #8 before their dependent sprints. Make the "no background jobs → user-triggered week completion" decision an explicit ADR.
```

```
ID: L4-6      Location: feature-tracker.md#4 (Tech objective "≥3 per pattern×equipment"); sprint-plan.md#Sprint 1 (one task line)
Decision/claim under review: Exercise DB curation (F-002) is a single Sprint-1 task line: "Curated exercises.seed.json covering every pattern × equipment profile (>= 3 per cell)" + "CI validation gate."
Flaw: Infeasibility / dishonest labor estimate for a solo builder. "≥3 per (pattern × equipment profile) cell" with rich per-exercise metadata (movement pattern, weighted muscle emphasis, fatigue/stability/skill tags, equipment, contraindications, joint stress — per F-002 description) is hundreds of hand-curated, evidence-checked entries. The sprint plan allots it one bullet inside a foundation sprint that ALSO does scaffolding, Prisma schema, auth, and CI — with no acknowledgement that catalog curation is a multi-week content project, not a coding task. PRD §11 even names "Exercise DB too small" as a top risk, yet the plan doesn't budget the mitigation.
Reasoning/evidence: e.g. ~7 patterns × ~4 equipment profiles × 3 = ~84 minimum, realistically far more once contraindications/skill tiers are honored; each needs muscle-emphasis weights and joint-stress data. No sprint capacity, no curation tooling scheduled here (F-030 variant tooling is dumped to Phase 6+, see L4-9).
Severity: High
Proposed fix: Split F-002 into "schema + CI gate" (Sprint 1) and "catalog curation" (its own milestone/parallel content track with an explicit entry count and per-entry time estimate). Be honest in sprint-plan that this is content labor, not engineering.
```

```
ID: L4-7      Location: PRD §4/§10; feature-tracker §2/§7; Business-Case §6
Decision/claim under review: Persona thesis "Ian/Rachel will log if logging is fast" + metric ">=2.5 workouts logged/week" + retention thesis "every change explained drives W4 retention >35%".
Flaw: Circular dependency / chicken-and-egg the plan never acknowledges. The retention promise depends on the adaptive value (explanations, progression) being visible; the progression engine (F-008) requires logged history; logging volume (>=2.5/wk) is itself a goal that depends on users staying (retention). The TRUE MVP (Milestone 3) only "becomes real" once data accrues over multiple weeks — but the W4-retention bet is being made on a value prop that, by construction, is invisible until ~week 2-3 of consistent logging.
Reasoning/evidence: feature-tracker §7 "Core engagement loop: Logger(F-005) → Progression(F-008) → Explanation(F-009) → Logger" — the loop only closes after enough sets are logged for F-008 to act (F-011 "sparse data handling" exists precisely because early sessions have no signal). So the differentiator is dormant during exactly the window (week 1) where most churn happens. No cold-start / first-session "wow" is specified to bridge the gap.
Severity: High
Proposed fix: Add a cold-start value moment (e.g. credible plan + a simulated/example "this is how it'll adapt" preview) so value is felt pre-data. Acknowledge the dependency in PRD risks and stop treating W4 retention as independently achievable from logging volume.
```

```
ID: L4-8      Location: sprint-plan.md#Overview; CLAUDE.md#77 (Conventions)
Decision/claim under review: CLAUDE.md: "Milestones map 1:1 to the 6-phase roadmap." Sprint-plan Overview maps Milestone N ↔ Phase N for N=1..6.
Flaw: The 1:1 claim is technically honored at the milestone level but breaks at the feature level, and one mapping is internally inconsistent. (a) F-016/F-017 (Weekly review) are tagged "Phase 4-5" in feature-tracker but scheduled entirely in Milestone 4 / Sprint 10 — a feature straddling two phases placed wholly in one milestone breaks the clean mapping. (b) F-022 (Affinity) and F-023 (Technique catalog) are tagged "Phase 4-5" but both land in Milestone 5 / Sprint 13 (Phase 5), while their dependency F-013 is Phase 4 — fine, but the "4-5" tag is meaningless. (c) F-029 Autoregulation is tagged "Phase 4+" in feature-tracker but scheduled in Milestone 6 (Phase 6+) sprint-plan — a real phase mismatch. (d) F-030 is tagged "Phase 1+" in feature-tracker (see L4-9) but scheduled in Milestone 6.
Reasoning/evidence: feature-tracker F-029 row says Phase "4+"; sprint-plan Milestone 6 "Future Sprints" lists Autoregulation F-029. feature-tracker F-030 row says Phase "1+"; sprint-plan lists it under Milestone 6. The "1:1" convention is asserted as a locked rule but the artifacts disagree on which phase several features belong to.
Severity: Medium
Proposed fix: Pick one phase per feature (no "4-5"/"4+"/"1+" ranges), reconcile F-029 and F-030 phase tags between the two docs, and either soften the CLAUDE.md "1:1" claim or make the feature phase-tags actually consistent with milestone placement.
```

```
ID: L4-9      Location: feature-tracker.md#5 F-030 (Phase "1+"); sprint-plan.md#Milestone 6
Decision/claim under review: F-030 "Variant generation tooling — Script to generate exercise variants from base movements × modifiers" is phase-tagged "1+" (i.e. as early as Phase 1) but scheduled only in Milestone 6 (Phase 6+, "not yet scheduled").
Flaw: Contradiction + hidden critical dependency. If variant tooling is the realistic way to build the hundreds-of-entries exercise DB (F-002, see L4-6), then it is effectively a Phase-1 prerequisite — yet it's parked in the unscheduled Phase-6 backlog. Either the DB is curated fully by hand (L4-6 infeasibility stands) or F-030 is secretly on the MVP critical path. The "1+" tag admits this tension; the schedule ignores it.
Reasoning/evidence: F-030 depends on F-002 in the tracker, but logically F-002's curation could depend on F-030. This is a circular/inverted dependency. Phase tag "1+" vs Milestone-6 placement is a direct schedule contradiction.
Severity: Medium
Proposed fix: Decide: if variant tooling is needed to make the catalog tractable for a solo dev, pull F-030 into Milestone 1 as curation infrastructure; otherwise fix its tag to Phase 6 and own the manual-curation cost in F-002.
```

```
ID: L4-10      Location: feature-tracker.md#5 (F-022 affinity, F-023 technique catalog); F-016 weekly-review; PRD §6 P1 "fast follow"
Decision/claim under review: F-022 affinity (explicit + implicit signals, time decay, explore/exploit), F-023 technique catalog (15-30 gated intensity techniques), and F-016 weekly-review (per-muscle + per-exercise decisions, MEV/MAV/MRV, conflict resolution) are framed as P1 "fast follow."
Flaw: Scope-creep mislabel — these are mega-projects, not fast follows. F-022 is a recommender system (decay curves, explore/exploit bandit-style balancing, implicit-signal inference) — exactly the kind of statistical machinery the "rule-based, not ML" foundational decision tried to avoid, smuggled in under "affinity." F-023 requires ~15-30 techniques EACH with experience/phase/mechanic gating rules — substantial sports-science content curation plus gating logic. F-016 conflict-resolution across safety/recovery/volume/variety with MEV/MAV/MRV bands per muscle is arguably harder than the entire progression engine. Each gets a single sprint (13, 13, 10 respectively).
Reasoning/evidence: CLAUDE.md foundational decision #1 "Rule-based, not ML"; F-022's "explore/exploit + implicit behavior + decay" is borderline-ML personalization. Sprint 13 bundles affinity scoring AND technique catalog AND affinity integration in one sprint — undeliverable for a solo dev. PRD §6 labels F-007 (variation engine bundle) "fast follow."
Reasoning continues: "Fast follow" sets a false expectation with users/stakeholders that these arrive shortly after MVP.
Severity: High
Proposed fix: Reclassify F-016, F-022, F-023 from "fast follow" to "major post-MVP initiatives," give each its own milestone, and reconcile F-022's explore/exploit/decay with the "no ML" decision (either keep it deterministic or get an ADR allowing statistical personalization).
```

```
ID: L4-11      Location: sprint-plan.md (Definitions of Done across milestones)
Decision/claim under review: Several DoD items are subjective/untestable: "Logging is faster than a notes app" (F-005), "Works well on mobile (one-handed, gym lighting)", "credible periodized plan", "dense but readable", "Plan is periodized correctly for ALL ... combinations."
Flaw: Non-testable acceptance criteria. "Faster than a notes app," "credible," "well on mobile," "readable" have no measurement procedure, no threshold, no test harness. A DoD checkbox you can't objectively check is not a gate. Contrast the strong progression DoD ("golden table reproduces exactly," ">90% coverage," "deterministic") — the logger and generator DoDs fall far short.
Reasoning/evidence: sprint-plan M2 DoD "[ ] User can log a full workout without using a keyboard" (testable, good) sits next to "[ ] Works well on mobile (one-handed, gym lighting)" (not testable). M1 DoD "[ ] Plan is periodized correctly for ALL goal/experience/days combinations" is unverifiable without an enumerated matrix + oracle (ties to L4-3).
Severity: Medium
Proposed fix: Replace each subjective DoD with a measurable proxy: "<N taps / <X seconds to log a standard 3-set exercise (timed test)"; "all interactive targets >=44px, passes axe a11y check, manual one-handed test on 375px viewport"; "plan validity = automated checker over an enumerated combination matrix." 
```

```
ID: L4-12      Location: PRD §3 non-goals ("RIR not %1RM"); F-018 / Spec 02 §4 (e1RM)
Decision/claim under review: Brief's hypothesis that %1RM "appears in e1RM tracking despite 'RIR not %1RM' positioning" — i.e. a non-goal violation.
Flaw: NOT a real violation (recording an honest null finding to pre-empt a weak critique). The non-goal is specifically about *requiring max testing / %1RM-based prescription* (PRD §16 "won't and shouldn't max out"; foundational decision #3 "RIR-based effort instead of %1RM TESTING"). F-018 computes *estimated* 1RM (Epley/Brzycki from reps×load×RIR) purely for trend charts and a sanity guardrail — it never asks the user to test a max nor prescribes from %1RM. Spec 02 §4 and progressive-overload.md §3 are explicit: "We never require a true max test." So e1RM-for-tracking is consistent with the positioning.
Reasoning/evidence: progressive-overload.md:13 "RIR regulates effort, not %1RM. We never require a true max test"; F-018 uses e1RM only for charts + >7% jump guard. No prescription path consumes %1RM.
Severity: Low
Proposed fix: None required. Optionally add a one-line note in PRD §10/UIUX clarifying "estimated 1RM is a derived progress indicator, not a prescription input or a max-test requirement" to forestall exactly this confusion.
```
