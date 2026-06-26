# Peer-Review Log — Round-Robin Adversarial Challenge

Phase 2 of the review. Each lens's raw findings (in `findings/`) were handed to a *different*
reviewer whose job was to challenge them: confirm, downgrade an inflated severity, reject a false
positive, or add an issue the original lens missed. Verdicts here are what drive the final
severities and dispositions in `flaw-register.md`. No finding was rejected outright — every one had
a real doc basis — but 19 were downgraded and 25 new (MISSED) issues were surfaced.

---


Reviewer stance: skeptical of the FINDINGS. Each verdict below was rendered after reading the cited doc.

---

L1-1: VERDICT — CONFIRM (Critical)
Reasoning: The claim is exactly right and central. `MuscleWeekStat.targetBand: { mev, mav, mrv }` (weekly-analysis.md §2) and every volume branch in progressive-overload.md §5 and weekly-analysis.md §4 compare `weeklySets` to MAV/MRV, yet progressive-overload.md §5 only says "conservative per-experience defaults (configurable)" with no table, and exercise-database.md §6 validation only requires weights "sum sanely." No per-muscle × per-experience integer table exists anywhere in the six docs. The headline adaptive-volume engine genuinely cannot be evaluated as specified. This is the strongest finding in the set; confirm hard.

L1-2: VERDICT — DOWNGRADE to Medium
Reasoning: The literature critique is correct (Epley was fit to reps-to-failure, and `reps + rir` additive substitution is unvalidated), but the finding overstates severity by underweighting the doc's own framing. progressive-overload.md §4 explicitly titles Algorithm B "(tracking & sanity-checks)" and states "Not used to *prescribe* (we autoregulate by RIR)... used to **measure progress** and **catch absurd jumps**." For a coarse within-user *trend* indicator (the doc's stated use), RIR-adjusted Epley is a defensible, widely-used heuristic — the directional signal survives even if the absolute number is biased. The reviewer's own proposed fix ("mark e1RM as a low-precision trend indicator never used as a hard gate") is largely what the doc already says. The one legitimately High sub-claim — that e1RM nonetheless silently gates the 7% guardrail and feeds plateau slope — is real but is better captured under L1-7 and L1-6. As a standalone "the formula is wrong" finding, Medium.

L1-3: VERDICT — CONFIRM (High)
Reasoning: All three sub-claims check out. (a) progressive-overload.md §3 step 3 gates `increase_weight` on `every set.rir >= minRIR(phase)` with `minRIR(intensification)=0–1`, so a lifter grinding to RIR 0 still clears the floor and gets load added — autoregulation backwards. (b) "0–1" is a range fed to a function the spec insists is "pure" (§3, §8, §10) — a scalar is required; genuine implementability blocker. (c) PRD §8 lists base "2–3", overload "1–2", deload "3–4" vs the spec's single floors 2/1/3 — real source-of-truth inconsistency. Note one minor imprecision in the finding: it doesn't mention intensification, where PRD §8 says "0–2" vs spec "0–1" — another mismatch that actually *strengthens* the finding. High is right.

L1-4: VERDICT — DOWNGRADE to High
Reasoning: The substance is correct and well-argued: weekly-analysis.md §3 defines `Fatigue load = Σ (sets × fatigueCost × stabilityDemand)` over two ordinal 1–5 tags (exercise-database.md §2.3), with no units, no normalization, and the deload threshold ("adherence-adjusted fatigue load above threshold", progressive-overload.md §6) undefined. The double-counting argument (stability demand is a component of fatigue cost) is plausible. But "Critical" is overstated relative to L1-1: fatigueLoad is only ONE of four independent deload triggers (progressive-overload.md §6 lists "ANY" of: 2+ anchors plateaued, declining 2 weeks, fatigue load, scheduled deload), so the deload system still functions without it — unlike the volume engine in L1-1, which has no fallback. It is a real, fixable metric-design flaw, not a system-wide blocker. High.

L1-5: VERDICT — CONFIRM (High)
Reasoning: Correct and precise. progressive-overload.md §5 and weekly-analysis.md §2 sum `weeklySets = Σ(completedSets × muscleEmphasis)` with fractional credits (chest 1.0 / front_delts 0.5 / triceps 0.3 from exercise-database.md §2.2) and compare directly to MEV/MAV/MRV bands that the literature defines in hard sets. The units-mismatch / systematic-undercount argument is sound, and the spec does claim this makes volume math "accurate and honest" (exercise-database.md §2.2 "volume math is accurate"; §5.1 "fractional and honest") — an unsupported precision claim worth flagging. This is tightly coupled to L1-1 (if the bands were defined in fractional currency the mismatch dissolves), but it stands as an independent calibration flaw. High.

L1-6: VERDICT — DOWNGRADE to Medium
Reasoning: The core statistical objection is valid — a linear-regression slope over n=3 noisy e1RM points is essentially two endpoints, and "3 exposures" for a 1×/week anchor is an eager 3-week horizon (progressive-overload.md §6). But the finding overstates the false-positive rate by mis-reading the conjunction. Plateau requires ALL THREE: e1RM slope ≤ 0 AND reps-at-fixed-load did not increase AND avgRIR ≤ 1. The reviewer's own "rep-accumulation phase" counter-scenario (reps climbing) fails the second clause and so will NOT fire — the reviewer concedes this mid-paragraph ("if reps are climbing the plateau won't fire"), which undercuts the "frequent false positives" claim. The conditions are conservative-by-conjunction, not trigger-happy. Real issue (short noisy window) but Medium, not High; and plateau here only feeds a *suggested* rotate/deload with accept/snooze (progressive-overload.md §6), not a silent action.

L1-7: VERDICT — CONFIRM (Medium)
Reasoning: Accurate. progressive-overload.md §4 sets a 7% e1RM week-over-week cap with no citation, while §3 step 3 / §3 `round_to_increment` snap to "the smallest plate the user actually has." On light loads the minimum legal plate jump can exceed 7% e1RM (the reviewer's +5 on 40 lb = 12.5% example is correct in spirit), so the guard can fire on the smallest possible progression with nothing smaller to cap to. The interaction with RIR-driven e1RM noise (catches measurement noise, not over-eager beginners) is also fair. Severity Medium is appropriately calibrated — it degrades light-load progression but doesn't break the engine. Confirm.

L1-8: VERDICT — CONFIRM (Medium)
Reasoning: I reproduced the math. Range [8,12], week-3 sets 12,12,11: INCREASE needs every set ≥ 12 → fails (11); REDUCE needs count(reps<8) ≥ ceil(3/2)=2 → fails; ADD_REP needs `median(12,12,11)=12 within [8,12)` → 12 excluded → falls to HOLD = "keep weight." So the golden row passes only via the half-open interval coincidence, exactly as the finding states. The `median` vs "all sets" critique is legitimate: progressive-overload.md §1 principle 1 and §3 say "hold until *all* sets reach the top," but step 5 keys on median, which masks a collapsed last set (the 12,12,7 example). The §8 edge-case table even treats "12,4,11" as a mis-log, confirming median is the wrong central statistic here. Medium is right — it's a correctness/robustness flaw at boundary cases, not a system blocker.

L1-9: VERDICT — DOWNGRADE to Low
Reasoning: Two claims, unequal merit. The "no cited basis / gym-lore cadence" point is fair but minor (the reviewer itself calls it "a Low flag"). The "unsatisfiable stagger invariant" escalation is overstated. The windows are RANGES (anchor 4–8, secondary 4–6, accessory 2–4), and the spec's hard rule (variation-substitution.md §2) is to "stagger windows so at most one tier turns over at a time" — ranges give the scheduler *freedom* to choose non-colliding rotation weeks (e.g. anchor at 7, secondary at 5, accessory at 3), which makes the invariant easier to satisfy, not harder. The reviewer asserts unsatisfiability "by adversarial program lengths" without demonstrating one; rotation also only fires when window AND a staleness signal agree (variation-substitution.md §3.2), further decoupling collisions. The overlap does not prove the invariant unconstructible. Real-but-minor heuristic-sourcing gap → Low.

L1-10: VERDICT — CONFIRM (High)
Reasoning: Genuine cross-spec contradiction. weekly-analysis.md §4 hard-codes `if trend flat AND avgRIR >= 3 -> increase_intensity (lower RIR target / +load)` with no phase awareness, while progressive-overload.md §3 sets `minRIR(base)=2` and PRD §8 sets base RIR target "2–3" and deload "3–4." A base-phase lifter at avgRIR 3 is on-prescription, yet the weekly engine reads RIR ≥ 3 as slacking and pushes harder — directly overriding the periodization the same system claims to respect. In deload (RIR 3–4 by design) the branch would actively fight recovery. The finding even matches the doc's stated value (weekly-analysis.md §4 prose "effort low, output flat -> push harder"). High.

L1-11: VERDICT — DOWNGRADE to Low
Reasoning: The reviewer concedes the gating direction is "largely defensible," and the remaining points are weak. (1) The "where failure is safe" wording: catalog-recommendations.md §4 says reserve high-fatigue techniques for "isolation/accessory work where failure is safe — not for heavy compound anchors where they wreck recovery and form." Read in context this is a *relative* risk claim (safer than failing a loaded compound), not "no recovery cost" — the parenthetical about wrecking recovery shows the author knows failure has cost. Borderline pedantic. (2) The "almost never in deload" vs test "none prescribed in deload" contradiction is real but trivially the kind of prose/test wording gap that's a copy-edit, and the `phaseFit` enum (`base|overload|intensification`, §4) structurally CANNOT encode deload, so the engine behavior is already deterministic ("none in deload") regardless of the prose adverb — meaning the test will pass. The "no numeric fatigue threshold for high-fatigue" point is real but duplicates L1-4 and is addressable via the existing `fatigueModifier` field (§4). Net: minor wording/consistency nits → Low.

L1-12: VERDICT — DOWNGRADE to Low
Reasoning: The "expected first-set RIR is undefined" point is technically true (progressive-overload.md §7 says "much lower than expected for prescribed load" with no stored expectation function), but §7 is explicitly an "Optional intra-session adjustment ... Conservative by default; togglable in settings" and "Phase-gated (enabled in overload/intensification, off during deload)" — and the prescription DOES store a target RIR per exercise (PRD §7 "target RIR per exercise"), so "expected" has an obvious natural reference (target RIR ± tolerance) that the finding even proposes itself. So it's an under-specification of an optional feature, not an unimplementable core gate. The one-variable-guardrail conflict is plausible but soft: §7 says "+1 rep target OR a micro-load bump within guardrails" — it changes one variable per branch, and the trend-pollution concern (untagged autoreg sets corrupting e1RM/plateau) is a real but speculative integration risk. Optional feature, self-evident fix → Low.

---

## MISSED — sports-science / domain flaws L1 failed to find

L1-M1: Deload trigger "2+ anchor lifts plateaued in the same week" inherits the n=3 plateau noise AND is structurally near-impossible to satisfy as written.
Location: progressive-overload.md §6 (Deload trigger), §6 plateau definition.
Flaw: A program-level deload fires if "2+ anchor lifts plateaued in the same week." But plateau is per-exercise over "its last 3 exposures," and most anchors are trained 1×/week (variation-substitution.md §2 anchors = squat/bench/deadlift/row). For two anchors to BOTH satisfy slope≤0 AND reps-flat AND avgRIR≤1 in the SAME calendar week is a narrow coincidence — the trigger will rarely fire when it should, while the false-positive risk from L1-6 means when it does fire it may be noise. The deload system thus leans on the weaker triggers (scheduled deload, 2-week decline) and the undefined fatigueLoad (L1-4), leaving autoregulated deload effectively inert.
Reasoning: This is the interaction L1 missed — it critiqued plateau detection (L1-6) and fatigueLoad (L1-4) in isolation but never noticed that 3 of the 4 deload triggers are compromised, leaving only "scheduled deload week" (which makes the whole system non-adaptive, contradicting the PRD's headline "your plan reacts to you").
Severity: Medium.
Proposed fix: Make the anchor-plateau deload trigger a rolling/aggregate signal (e.g. "≥2 anchors plateaued within a 2-week window") and define fatigueLoad concretely so autoregulated deload doesn't collapse onto the fixed phase map.

L1-M2: Sparse-data guard `sets logged < ceil(targetSets/2)` lets a half-logged session drive a real load increase.
Location: progressive-overload.md §3 step 2; §8 edge-case "Partial log."
Flaw: With targetSets=3, ceil(3/2)=2, so logging only 2 of 3 sets clears the sparse guard and proceeds to full progression. The INCREASE branch then requires "every set.reps >= repMax" — but "every set" now means every *logged* set, i.e. just 2 sets. A lifter who logs two strong sets and skips a likely-failing third gets a load increase off incomplete evidence, the opposite of the conservative-default principle (§1 principle 5). Double progression's safety depends on ALL working sets hitting top reps; deciding on a 2/3 subset breaks that for the most common logging-laziness case.
Reasoning: L1-8 critiqued median masking a failing set but missed that the sparse guard + "every *logged* set" together let a missing set be silently treated as if it didn't need to hit top reps — a domain-safety hole distinct from the median issue.
Severity: Medium.
Proposed fix: Require a full set count (or near-full, e.g. logged ≥ targetSets) before allowing INCREASE specifically; keep the ceil(targetSets/2) threshold only for HOLD/diagnostic decisions, not for load increases.

L1-M3: Deload prescription lacks any re-entry / progression-resumption rule, risking a post-deload load cliff.
Location: progressive-overload.md §6 (Deload prescription: "volume −30% to −50%, load −5% to −15%, RIR floor raised to 3–4"); PRD §8 deload row.
Flaw: The deload cuts load 5–15% and volume 30–50% for the deload week, but no doc specifies how the engine resumes afterward — does it re-progress from the reduced load (losing weeks of gains) or restore the pre-deload load? A deload's training purpose is to shed fatigue then return to (or above) prior loads; if the next-session engine simply applies double progression to the deloaded weight, the lifter spends 1–2 weeks re-climbing to where they were, defeating the deload's intent.
Reasoning: L1 scrutinized deload *triggers* (L1-4, L1-6) but never checked the deload *exit*, which is the part with direct training-science consequence (supercompensation timing).
Severity: Medium.
Proposed fix: Specify post-deload resumption — restore pre-deload working load (not the deloaded value) at the deload's raised RIR, then resume normal progression; store the pre-deload baseline so the engine can return to it.

L1-M4: e1RM blends Epley and Brzycki by simple average without noting they diverge oppositely with reps, biasing the "progress" chart users see.
Location: progressive-overload.md §4 ("Also store a Brzycki estimate; use the average for charts").
Flaw: Epley over-estimates 1RM at high reps; Brzycki under-estimates at high reps (and they nearly agree near 1RM). Averaging them is a reasonable bias-reduction *trick*, but with the RIR-inflated `effectiveReps` from L1-2 (e.g. 12 reps + 3 RIR = 15), both formulas are pushed far outside their ~10-rep validity, where the average of two large-but-opposite errors is unstable, not stable. The chart the user reads as "your strength trend" (weekly-analysis.md §7 "Estimated 1RM per anchor over time") can move from rep-distribution and RIR-estimation artifacts rather than real strength change.
Reasoning: L1-2 flagged the additive-RIR input but treated the Epley/Brzycki average as merely "not fixing" the input; it missed that averaging two formulas fed an out-of-range rep count is its own precision claim the spec makes implicitly by charting it as a trend line.
Severity: Low.
Proposed fix: Cap effectiveReps (~10–12) before either formula, and label the chart as an estimate band, not a point line; consider showing rep-PR / load-PR trends alongside e1RM so the user has a non-modeled progress signal.

---


Reviewer challenged: each L2-n verified by reading the cited docs directly. Verdicts below.
Recurring caveat applied throughout: all docs are pre-code ("Planning and specification. No code has been written" — CLAUDE.md §Current Phase), and Technical-Architecture.md is "Status: Draft v1." This caps the *real-world* severity of "the schema can't build X" findings: nothing has been migrated yet, so these are spec-completeness gaps, not shipped bugs. Several findings also overstate "two authoritative conflicting schemas" when Spec 01 §2 explicitly frames itself as an extension.

---

L2-1: VERDICT — DOWNGRADE to High
Reasoning: The reviewer's premise that there are "two materially different schemas, both presented as authoritative" is overstated. Spec 01 §2 states verbatim: "The v1 `Exercise` type is the floor. **This spec extends it.**" and §3 is titled "Extended schema." So Spec 01 §3 is *explicitly* the canonical superset, not a rival. The factual core is still correct and unfixed — Architecture §5's `Exercise` block genuinely lacks `slug` and the engine-consumed fields, and CLAUDE.md's "Exercise DB uses `slug` (not `id`)" convention cannot run against Arch §5 — so this is a real, must-fix doc inconsistency. But "Critical" implies a build-blocking contradiction with no resolution in the doc set; the resolution exists (Spec 01 §3 + the explicit "floor/extends" language). It is a High-severity reconciliation gap (Arch §5 must be replaced/annotated to point at Spec 01 §3), not a Critical unbuildable conflict. The proposed fix is sound.

L2-2: VERDICT — CONFIRM (Critical for spec-completeness; note pre-code framing)
Reasoning: Verified — no `Affinity` and no `Technique` Prisma model exist anywhere in Architecture §5, while Spec 06 §4 defines a 14-field `Technique` type and §5.2 requires affinity at three granularities (item/pattern/category) with decay timestamps, and F-022/F-023 are committed P1 features (feature-tracker §5). feature-tracker §8 independently flags BOTH ("Technique catalog ... has no Prisma model"; "`Affinity` model not in Prisma schema"). This is the genuine "data model under-specified" root and the most defensible Critical in the set. One nuance the reviewer slightly overstates: Spec 06 §5.2 models affinity as a partly *derived* quantity (decay applied at read time, behavior signals computed from logs), so not every signal needs its own column — the proposed `Affinity` table is one valid design, not the only one. Severity stands.

L2-3: VERDICT — CONFIRM
Reasoning: Verified and not double-counting L2-1/L2-2 (this is rotation *state* on `ProgramExercise`, a different model). Spec 05 §2 states tier is "stored on the `ProgramExercise`," but Arch §5's `ProgramExercise` has only order/targetSets/repMin/repMax/targetRir/restSeconds/prescribedLoad — no `tier`, no `weeksSinceRotation`, no last-rotated cursor. Spec 03 §2 `ExerciseWeekStat.weeksSinceRotation` and Spec 05 §3.2's `weeksSinceRotation >= tierWindow` both depend on persisted state that the schema lacks. Direct doc-level contradiction (Spec 05 §2 vs Arch §5). High is correct.

L2-4: VERDICT — DOWNGRADE to Medium
Reasoning: The substitution-log gap is real (Spec 01 §7 "Log every substitution/rotation ... with the candidate scores"; Spec 06 §5.1 lists "swap-away rate" sourced from "substitution logs"; no such table in Arch §5). But the reviewer overstates the `avoidedExercises` half: that is a *function parameter* (Arch §3.4 `findSubstituteExercise(params: { ..., avoidedExercises })`), and Spec 06 §8 / §5.3 describe "never again" as an affinity hard-exclude — which the (missing) Affinity model from L2-2 already covers. So this finding partially double-counts L2-2's affinity-persistence gap. The unique, non-duplicated part is the decision/telemetry log feeding acceptance-rate/stall-rate/swap-away signals; those signals are explicitly P1/quarterly-report tier (Spec 01 §7 "quarterly catalog health"), not P0 launch-blocking. Real gap, but Medium given overlap with L2-2 and the non-MVP timing.

L2-5: VERDICT — DOWNGRADE to Medium
Reasoning: The aggregation layer is genuinely under-named — Spec 03 §8 says "DB reads/writes happen in a thin wrapper," and the wrapper does carry multi-table aggregation + e1RM regression, so "thin" is understated and Arch §9 build order doesn't enumerate it. Valid observation. But it overlaps heavily with L2-15 (same "wrapper hides the multi-week trend work" point) and is partly answered already: Spec 03 §7 names `computeAnalytics(logs)` and Arch §3.5 names the analytics service as a real component that does this aggregation. The 90%-coverage target (feature-tracker §4) is scoped to "engine modules," which the docs consistently define as the pure core — so the claim that coverage "applies to the untested wrapper" is the reviewer's inference, not a doc contradiction. This is a documentation-altitude gap (name the layer, specify week-boundary semantics), not a High design flaw. Medium.

L2-6: VERDICT — CONFIRM
Reasoning: Verified contradiction. feature-tracker §4 row: "Sub-second engine computation | No background jobs for v1." Spec 03 §8 and Arch §6 both offer "Vercel Cron nightly check that fires when a program week elapses." feature-tracker §8 gap "'Complete week' trigger mechanics undefined" confirms it's genuinely unresolved. The reviewer's fan-out/timeout escalation is well-reasoned and the recommended resolution (user-action "complete week" for v1) honors the locked objective. High is appropriate — this blocks a build decision in Phase 4. Note: Arch §2 hedges cron as "if background jobs are ever needed," so the docs lean toward user-action; that strengthens the fix but does not erase the §6/§8 contradiction.

L2-7: VERDICT — CONFIRM (Medium-High; Medium defensible)
Reasoning: Verified. Spec 03 §8 asserts "Idempotent — re-running on the same week yields the same adjustment" and §6 writes adjustments into the *next* `ProgramWeek`/`ProgramExercise` (mutable rows), with no `WeeklyReviewRun`/run-ledger entity in Arch §5. The reviewer correctly separates pure-function determinism (true) from system-level idempotency of a mutating write (not guaranteed) — double application compounds (+2 sets twice = +4). This is a real, well-argued gap. I'd accept Medium rather than High: it is *conditional* on the L2-6 dual-trigger ambiguity or a partial-write retry, and the §9 "Idempotence" golden test plus a single-trigger resolution (L2-6) substantially de-risk it. Severity is borderline; leaving the reviewer's High stands but flagging it as the softest of the High-rated items.

L2-8: VERDICT — CONFIRM
Reasoning: Verified. Spec 02 §9 makes aggressiveness/minRIR/deload-cadence configurable; Spec 02 §11 and Spec 03 §10 (F-033) anticipate ML-tuning the constants later. The regression corpus (Spec 02 §10) snapshots decisions for the dev workflow but says nothing about reproducing a *specific user's historical* decision under the engine version that produced it, and no `engineVersion`/`rulesetVersion` column exists in Arch §5. Arch §8 explicitly promises auditing "why the app made a call when a user complains." Medium is well-calibrated — this is a forward-looking auditability gap, not a launch blocker. Confirmed.

L2-9: VERDICT — CONFIRM (the FK half is Critical-adjacent; keep High)
Reasoning: Verified and this is the sharpest catch in the set. Arch §5 literally has `exercise Exercise @relation(fields: [exerciseId], references: [id])` on `ProgramExercise` AND `SetLog`, while CLAUDE.md conventions mandate "Exercise DB uses `slug` (not `id`) for cross-referencing — catalog can be reseeded without orphaning history," and Spec 01 §6 says migrations "upsert by `slug`." Reseeding regenerates cuid `id`s → these FK rows orphan. The convention and the schema are mutually exclusive, exactly as claimed. The deprecation-mid-program sub-point is also valid: Spec 05 §4's filter (same pattern, equipment, avoided, difficulty, contraindications) does NOT filter on `status`, so a `deprecated` exercise can be returned as a swap. High is correct; arguably the FK-orphan half alone justifies it.

L2-10: VERDICT — CONFIRM (Medium-High; Medium defensible)
Reasoning: Verified. Arch §3.4 filter is `e.equipment.every(item => userEquipment.includes(item))` — set membership across two free-form `String[]` columns with no shared enum; feature-tracker §8 explicitly flags "`UserProfile.equipment` is `String[]` but exercise DB uses specific equipment tags — Vocabulary mismatch." Spec 01 §6 defines coverage per *equipment profile* (`full_gym`/`dumbbells_only`/`home_minimal`) while the filter compares item-level tags, with no profile→tag mapping anywhere. Coverage fallback (Spec 05 §7 "keep original, flag catalog gap") would indeed mask a vocab typo as a content gap. Real and well-evidenced. I'd lean Medium (it's a content/validation discipline problem fixable with one Zod enum + a mapping, and is a known gap), but the reviewer's High is defensible given the silent-failure mode. Confirmed.

L2-11: VERDICT — CONFIRM
Reasoning: Verified. feature-tracker §8 flags "Unit system preference (lb/kg) not specified." `UserProfile` (Arch §5) has no `unitSystem`; `SetLog.weight`/`ProgramExercise.prescribedLoad` are bare `Float`; Arch §3.2 reason strings hardcode "lb" ("e.g. 5 lb upper"); Spec 02 §3 `round_to_increment` snaps to "the smallest plate the user actually has" with no plate-inventory field. Medium is correctly calibrated (clean additive schema fix, not a blocker). Confirmed.

L2-12: VERDICT — CONFIRM
Reasoning: Verified. feature-tracker §8 flags "No multi-device / session conflict resolution strategy." Arch §5 `SetLog` has server-cuid PK, no `clientId`/idempotency key, no `updatedAt`, no unique constraint on `(workoutLogId, exerciseId, setNumber)`; F-026 (PWA/offline sync) is a committed Phase-6 feature. Offline clients can't mint server cuids, so sync has nothing to dedupe on — the reasoning holds. The reviewer's own "Medium (High if PWA pulled forward)" calibration is exactly right given F-026 is Phase 6. Confirmed.

L2-13: VERDICT — DOWNGRADE to Medium
Reasoning: The factual claim is correct — MEV/MAV/MRV bands per muscle×experience, the fatigue-load threshold (Spec 02 §6 "above threshold"), decay params (Spec 06 §5.2), and the scoring weights `w_*` (Spec 06 §6) have no numeric home, and Spec 03 §4 references an undefined "MRV proxy." But the reviewer overstates "the 90% target is blocked": Spec 02 §5 explicitly frames these as "conservative per-experience defaults (configurable) ... guardrails, framed to the user as 'recommended range,' not law" — i.e. they are intentionally deferred-to-implementation tunables, and the PRD §7 golden table (which the reviewer admits is "not provided here") may well contain the progression numbers. Calling F-008/F-016/F-019 "untestable" conflates "constants not yet centralized in a docs file" with "constants cannot exist." It is a real content/constants-file gap (no `engine/config` named in build order) but Medium, not High — golden tests can be written the moment constants are chosen, and choosing them is normal implementation, not a spec contradiction.

L2-14: VERDICT — CONFIRM
Reasoning: Verified and arguably under-rated. Arch §2 leaves Auth ("Auth.js **or** Supabase Auth") and DB ("Supabase **or** Neon") as live forks; Arch §7 says "row-level checks ... Supabase RLS *if using Supabase*"; Arch §8 says "Local | SQLite or local Postgres." The SQLite point is a genuine technical landmine: Prisma's SQLite connector does not support scalar lists (`String[]`), and the entire `Exercise`/`UserProfile` model leans on `String[]` plus `Json` (`muscleEmphasis`, `jointStress`) — so "SQLite locally, Postgres in prod" would not even migrate, let alone behave identically. F-012's acceptance criterion ("Users only access their own data") has no specified enforcement mechanism, and the mechanism genuinely differs by fork (RLS vs hand-rolled `where: { userId }`). Build order step 1 ("Schema + migrations") cannot begin until resolved. High is right; this is a strong MISSED-adjacent infra catch the reviewer did capture.

L2-15: VERDICT — DOWNGRADE to Low (and flag as duplicate of L2-5)
Reasoning: This substantially double-counts L2-5 (both say the multi-week aggregation/trend work is hidden in the "thin wrapper"). On the merits it is also the weakest standalone finding: Arch §3.3's `weeklyAdjustment(userWeek)` is illustrative pseudocode, and Spec 03 §2 already defines the real input type `WeeklySummary`, whose `perExercise: ExerciseWeekStat[]` carries `e1RMSlope` ("regression over recent exposures") and `repsAtLoadTrend` as *pre-computed fields*. So Spec 03 §3's `performanceTrend` is explicitly derived from pre-aggregated per-exercise slopes that the summary already contains — the "input contract can't produce its own output" claim is contradicted by Spec 03 §2. The only legitimate residue is "document the lookback window," which is a minor spec note. Low, and should be merged into L2-5.

---

## MISSED — architecture/data/infra flaws L2 did not catch

L2-M1: Secrets / environment management entirely unspecified
Location: Technical-Architecture.md §8 (Environments & ops), §2 (stack)
Flaw: No `.env`/secrets strategy anywhere. The stack depends on `DATABASE_URL`, Auth.js secrets + OAuth client IDs/secrets, and (if Supabase) service-role keys — none are named, no env-var inventory, no preview-vs-prod separation, no secret rotation, no mention of `.env.example`. Arch §8's per-environment table lists Local/Preview/Production but assigns no config/secret boundaries; Neon branch DBs (§8) imply per-PR connection strings with no documented injection path.
Reasoning: This is foundational infra that blocks build-order step 2 (Auth) and step 1 (DB connection), and is a security surface (service-role keys bypass RLS). Its total absence is more concrete than several confirmed findings.
Severity: Medium
Proposed fix: Add a §8 subsection: env-var inventory (`DATABASE_URL`, `DIRECT_URL` for Prisma+pooled Postgres, `NEXTAUTH_SECRET`, OAuth creds, optional `SUPABASE_SERVICE_ROLE_KEY`), `.env.example` checked in, and a rule that service-role keys are server-only. ADR if Supabase is chosen (service key vs RLS interaction).

L2-M2: Prisma + serverless connection pooling not addressed
Location: Technical-Architecture.md §1/§2 (Vercel serverless + Prisma + Postgres)
Flaw: Vercel serverless functions each open their own Prisma client; without a pooler (PgBouncer / Neon pooled endpoint / Prisma Accelerate) and the `directUrl` migration split, concurrent invocations exhaust Postgres connections. The architecture pairs "serverless scales to zero" (§2) with raw Prisma + Postgres and never mentions pooling — a classic Prisma-on-Vercel production failure mode.
Reasoning: This bites at modest concurrency (well below 10k users), independent of the cron fan-out (L2-6). It is an unforced, well-known infra omission.
Severity: Medium
Proposed fix: Mandate a pooled connection (Neon pooled URL or Supabase pooler) for the runtime and `directUrl` for `prisma migrate`; document `globalThis` Prisma-client singleton pattern. One paragraph in §2/§8.

L2-M3: Seed/migration workflow has no idempotency or environment guard, and seed validation isn't wired to deploy
Location: exercise-database.md §6, catalog-recommendations.md §3.4, Technical-Architecture.md §9 step 1
Flaw: Seeds "upsert by `slug`" (Spec 01 §6) and a CI validation gate is described — but there's no spec for *when* seeding runs in prod (deploy hook? manual?), no guard against running the destructive/large seed against production, and the CI gate (Spec 01 §6) is never tied into Arch's build order or a deploy pipeline. Variant generation (Spec 06 §3.2) lands rows in `status: draft`; nothing in the schema or ops doc enforces that drafts are excluded from user-facing queries at runtime (it's asserted in prose only).
Reasoning: Reseeding is the central durability claim of the whole `slug` design (L2-9), yet the operational mechanics of reseeding prod safely are unspecified — a data-loss / draft-leak risk.
Severity: Medium
Proposed fix: Specify a `prisma db seed` flow that is upsert-only and environment-gated; add a runtime `where: { status: 'active' }` default to all catalog reads (and test it); wire the Spec 01 §6 CI gate into the deploy pipeline in Arch §9.

L2-M4: No `userId` on `Program` / no documented cross-cutting authorization guard
Location: Technical-Architecture.md §5 (Program model), §7, feature-tracker.md F-012
Flaw: `ProgramWeek`, `ProgramWorkout`, `ProgramExercise`, and `SetLog` reach the user only transitively (SetLog has `userId`, but ProgramWeek/Workout/Exercise do not). F-012 requires "users only access their own data," but a server action mutating a `ProgramExercise` (the weekly-review write target, Spec 03 §6) must join up three levels to verify ownership, and no repository/authorization convention is specified (this is the app-layer half of L2-14's RLS fork). An IDOR on `programExerciseId` is the natural failure mode.
Reasoning: Distinct from L2-14 (which is about *which stack*); this is that even within a chosen stack, the ownership-check pattern across nested program rows is undefined, and the nesting makes it easy to get wrong.
Severity: High
Proposed fix: Mandate a repository guard that resolves ownership to `userId` on every program/log mutation (e.g. `assertOwnsProgramExercise(userId, id)`), make it a tested convention, and/or denormalize `userId` onto child rows for cheap RLS/where-clauses.

L2-M5: No rate limiting / abuse controls on auth and mutation endpoints
Location: Technical-Architecture.md §7 (Security), §1 (server actions)
Flaw: §7 covers auth, Zod validation, PII, and a health disclaimer — but nothing on rate limiting, brute-force protection on the email/OAuth login, or write-amplification limits on logging endpoints. On Vercel serverless with no edge throttling, the login and set-logging actions are open to abuse and cost-amplification.
Reasoning: Standard production security control entirely absent from an otherwise-detailed §7; cheap to add, real exposure.
Severity: Low
Proposed fix: Add rate limiting (Vercel middleware / Upstash ratelimit) on auth and high-frequency mutation endpoints to §7; note login throttling explicitly.

L2-M6: Observability claim is unfalsifiable / has no error budget or alerting path
Location: Technical-Architecture.md §8 (Observability), §7
Flaw: §8 promises "a logging wrapper around engine decisions so you can audit *why* the app made a call" and "Add Sentry ... once you have users." But there is no spec for WHERE engine-decision logs persist (the `reason` strings live on rows, but the candidate-scores/telemetry have no home — see L2-4), no alerting threshold, no PII-scrubbing rule for logs that may carry health/injury data, and Sentry is deferred past the point where the riskiest code (the engine) ships. "Audit why" is asserted but the L2-4 substitution/decision log that would make it true does not exist.
Reasoning: Connects L2-4 and L2-8 to an ops gap: the auditability promise (Arch §8, Spec 03 §8) is structurally unbacked, and health data in logs is a privacy concern §7 doesn't address.
Severity: Medium
Proposed fix: Specify a decision-log sink (table or structured-log store), a PII/health-data scrubbing rule for §7, and bring Sentry in from first deploy of the engine, not "once you have users."

---

## Summary

- CONFIRMED (unchanged severity): L2-2, L2-3, L2-6, L2-7, L2-8, L2-9, L2-10, L2-11, L2-12, L2-14 (10)
- DOWNGRADED: L2-1 (Critical→High), L2-4 (High→Medium), L2-5 (High→Medium), L2-13 (High→Medium), L2-15 (Medium→Low, duplicate of L2-5) (5)
- REJECTED: none (0) — every finding has a real doc-level basis; the corrections are severity/over-statement, not false positives.
- Key over-statements flagged: L2-1's "two authoritative schemas" ignores Spec 01 §2's explicit "floor / this spec extends it"; L2-13's "untestable" ignores Spec 02 §5's "configurable defaults"; L2-15 is contradicted by Spec 03 §2's pre-computed `e1RMSlope` and double-counts L2-5; L2-4 partially double-counts L2-2's affinity persistence.
- Most important MISSED issue: L2-M4 (High) — no `userId` on nested Program rows and no documented per-request ownership/authorization guard, so F-012's "users only access their own data" has no enforcement mechanism even after the L2-14 stack fork is resolved (IDOR risk on `programExerciseId`). Runner-up infra catches L2 missed entirely: secrets/env management (L2-M1) and Prisma-on-serverless connection pooling (L2-M2).

---


Reviewer stance: adversarial. Each verdict re-traces the cited decision tree against the
actual spec text. Skeptical of THE FINDINGS, not the docs.

---

L3-1: VERDICT — DOWNGRADE to High
Reasoning: The two-writer claim is real but the chosen trigger is not a true conflict. Trace the
output contracts: Sub-Spec 02 ProgressionDecision writes `nextWeight` (load); Sub-Spec 03
WeeklyAdjustment writes `muscleChanges.setDelta` (volume) + `intensityChanges` + `rotations`. The
finding's headline trigger — "increase_weight (§3) AND reduce_volume (§4) on the same exercise" —
is *load up + sets down*, which are two DIFFERENT fields/attributes and a perfectly coherent
prescription (heavier, fewer sets), not a contradictory write to one row-field. The genuine
overlap is narrower and more damning: weekly §4 emits `increase_intensity (lower RIR target /
+load)`, i.e. it ALSO writes load, directly into the lane §1's scope boundary reserves for the
per-session engine ("per-session load/rep decisions live in Sub-Spec 02"). So the scope boundary
is asserted in §1 and then violated by §4's own "+load" action — a real precedence gap on the load
field. The boundary does NOT resolve it because §4 reaches into load. But because the field
collision is the intensityChanges/+load case (not the volume-vs-load case the finding leads with),
and no spec states weekly is authoritative, this is a serious-but-not-Critical underspecification.
Downgrade to High; the proposed-fix direction (single write authority, candidate-then-commit) is
correct.

L3-2: VERDICT — DOWNGRADE to Medium
Reasoning: The half-open `[repMin, repMax)` hole is real and reachable. Trace `[repMax,repMax,repMax,repMin-1]`:
median = avg(2nd,3rd) = repMax, which is NOT in `[repMin,repMax)`, so a 3/4-maxed session routes to
Step 6 HOLD with no add_rep. Confirmed coverage hole. But the severity is overstated: HOLD =
keep_weight is a SAFE, non-harmful verdict (no wrong load, no injury, no compounding). Trigger A
("all repMax but rir<minRIR → holds forever") is actually defensible engine behavior — you do NOT
add load at the top of the range when effort is already maxed (RIR<minRIR); HOLD is arguably
correct there, and the §1 principle "hold load until all sets reach top at acceptable effort"
*supports* holding, not adding. So one of the two triggers is a non-bug. The remaining real issue
is missed add_rep guidance on partially-maxed sessions — a UX/coverage gap, not a correctness
hazard. Medium.

L3-3: VERDICT — CONFIRM (High)
Reasoning: Traced targetSets=2, reps=`[repMax, repMin-1]`. Step 3 fails (set 2 < repMax). Step 4:
count(reps<repMin)=1, ceil(2/2)=1, 1>=1 → reduce_weight FIRES. So one good set + one missed set in
a 2-set scheme prescribes a load cut. Meanwhile §8 row "wildly inconsistent / outlier → treat low
as failed set; hold load" gives the OPPOSITE verdict for the same input, and §8 is prose never
wired into the §3 tree (no outlier step exists before Step 4). Two rules, opposite answers, real.
ceil(targetSets/2) genuinely over-fires at small targetSets. High stands.

L3-4: VERDICT — CONFIRM (Medium)
Reasoning: ceil(N/2) (Step 2 sparse) vs "≥ half" (§8) diverge for even N. Traced targetSets=4:
sparse fires when logged<2; §8 "decide if ≥half(=2)" admits a decision at exactly 2/4 = 50%. So at
exactly 50% logged on even schemes the engine will decide — potentially increase_weight off 2 of 4
sets. The two phrasings use different operators and only coincide for odd N. Real operator
inconsistency; correctly scoped as Medium (ambiguity, not active hazard).

L3-5: VERDICT — DOWNGRADE to Medium
Reasoning: The core mechanism is real: plateau needs 3 consecutive same-slug exposures (§6);
accessories rotate every 2-4 weeks (Sub-Spec 05 §2); plateau swap resets baseline to confidence=low
1 exposure (§5/§8). These three clocks are unreconciled and the spec never defines e1RM slope for
n<3 points. BUT the finding overstates "dead code" — the §4 PER-EXERCISE plateau branch gates on
`skillRequirement low` and is primarily aimed at secondaries/anchors with ≥3-exposure windows, and
Sub-Spec 05 §3.2 has a SEPARATE staleness-driven (calendar) rotation path for accessories that does
NOT depend on plateau detection. So accessories already rotate via staleness, not plateau — the
plateau branch being inapplicable to accessories is not "dead," it's correctly not their path. The
genuine, unresolved gap is the undefined slope behavior for n<3 (spurious ≤0 → false plateau on
noise) and exposure-persistence-across-swap being unstated. That's a real but lower-severity
spec hole. Medium.

L3-6: VERDICT — CONFIRM (Critical)
Reasoning: Traced §4. Global gates are labeled "evaluated first" but each emits independently;
PER-MUSCLE is four separate `if`s. adherence=0.55 → "reduce_volume across the board"; same run, an
improving priority muscle with volume<MAV → "add 1-2 sets." Both land in `muscleChanges[]` (§6 is a
LIST). The stated invariant "never apply a volume increase AND a deload to the same muscle" names
DELOAD only — it does NOT cover the adherence-driven reduce_volume + add_sets collision. So the
contradiction is permitted by the structure and uncaught by the one stated guard. "Evaluated
first" implies but never states suppression of lower-precedence adds. The precedence is informally
stated, not implemented — exactly the finding's claim. Implementable? Yes (short-circuit), but as
written the spec produces contradictory output. Critical stands.

L3-7: VERDICT — DOWNGRADE to High → CONFIRM at High (no change in severity, confirming)
Reasoning: "No double-disruption" lives in Sub-Spec 05 §7 but the rotation entries are produced by
Sub-Spec 03 §4 PER-EXERCISE branch, which has no reference to whether the same muscle got a
setDelta<0 earlier in the SAME tree run. §6 emits `rotations[]` and `muscleChanges[]` in one
WeeklyAdjustment with no cross-check. Traced: chest reduce_volume (12→9) + a stale chest accessory
past its window → both appended, exactly what §7 forbids. The "stagger invariant" (§2) is about
cross-week generation-time scheduling, a different concern, so it does not cover this within-week
collision. Genuine cross-spec guard gap. High is appropriate (this is one disruptive-but-recoverable
week, not a data-integrity or safety failure). CONFIRM at High.

L3-8: VERDICT — DOWNGRADE to Medium
Reasoning: The range/normalization observations are correct: fatigueCost is 1–5 raw (Sub-Spec 01
§2.3), affinity is signed [-1,+1] (§5.2), similarity is [0,1] (§4), and the formula sums them with
no stated per-term normalization, so `- w_fatigue*fatigueCost` operates on a 1–5 magnitude against
0–1 terms. Real. BUT two of the finding's sub-claims are weaker than presented: (a) the
"similarity/goalFit explodes as goalFit→0" reading is almost certainly a notation/label artifact
("right movement & stimulus") not a literal division the authors intend to ship — flagging it as a
correctness bug is speculative; (b) §7.4 explicitly states w_affinity is CAPPED "so preference
can't override safety, coverage, or progression fit," and §7.1/§7.2 add coverage and anchor hard
guards above the score — so "fit dominates" is enforced by guardrails OUTSIDE the linear formula,
not solely by the weights. The finding treats the score formula as the sole arbiter when the spec
layers hard guards on top. The legitimate, actionable core (specify normalization, define
noveltyBonus/measurabilityFit ranges, disambiguate the slash) is a spec-precision gap = Medium.

L3-9: VERDICT — CONFIRM (Critical)
Reasoning: Traced the collision. §5.1 table: "Don't show again" = "hard exclude (see guardrails)";
§5.3: explicit "never again" is "the one true hard exclude"; §8 UX: "never again → hard exclude."
Sub-Spec 05 §4 FILTER hard-drops "not in user's avoided/disliked list." So never-again DOES feed
the same hard filter as other avoided items — it is not a separate soft path. If all 3 viable
options in a required pattern are never-again'd, the FILTER returns ∅. §7.1 coverage fallback says
pick "least-disliked VIABLE" — but viability was already destroyed by the hard filter; and Sub-Spec
05 §7 coverage fallback says "keep the ORIGINAL" — which is itself never-again. Two non-negotiable
invariants (coverage §7.1; never-again hard-exclude §5.3) are mutually unsatisfiable on this input
with no stated tiebreak. The finding correctly identifies that §7.1's "down-weighted" (soft)
language silently assumes the dislikes were soft, not hard. Critical stands.

L3-10: VERDICT — CONFIRM (High)
Reasoning: §8 asserts idempotence but lists TWO triggers (user "complete week" OR Vercel Cron) with
no dedupe key. §6 writes into the NEXT ProgramWeek/ProgramExercise rows; §6 output uses `setDelta`
(a RELATIVE delta). The pure `weeklyAdjustment(summary)` is deterministic, but idempotence of the
durable EFFECT is unproven: if the second trigger recomputes the summary from state that now
includes the first write (or re-counts completedSessions), inputs differ and a relative setDelta of
-3 applied twice = -6. §8/§9 conflate "pure function determinism" with "operation idempotence."
The finding's fix (idempotency key programId+weekNumber, compute summary from immutable logged data
only, make setDelta absolute) is exactly right. High stands.

L3-11: VERDICT — CONFIRM (High)
Reasoning: `minRIR(phase)` is given as `intensification=0–1` — a RANGE — while Step 3's gate
`every set.rir >= minRIR(phase)` needs a SCALAR. Undefined which value applies; if 0, the effort
gate is effectively disabled (rir>=0 always true) and any repMax session bumps load regardless of
proximity to failure. Separately: Algorithm A has only PAIN and SPARSE as STOP gates — there is NO
`if phase==deload` short-circuit, whereas weekly §4 explicitly has `if phase == deload -> hold
everything`. minRIR=3 in deload does not prevent Step 3: an over-performing user logging all-repMax
at rir>=3 satisfies `rir >= minRIR(3)` and Step 3 prescribes increase_weight DURING a deload,
contradicting §1.1/§6 intent. The two engines disagree on whether deload blocks per-session
progression. Both sub-claims trace cleanly. High stands.

L3-12: VERDICT — CONFIRM (Medium)
Reasoning: `round_to_increment` direction is genuinely unspecified (§3 says only "snaps to
loadIncrement and smallest plate"). Traced: currentWeight=100, loadIncrement=10, deload −5% =
100→95; snapping 95 to a 10 lb grid is 90 or 100 depending on direction — if nearest, →100 = NO
reduction, violating the §10 property test "deload always lowers load." Same for reduce 0.95 on
small loads. Real interaction between percentage ops and a coarse discrete grid the spec elsewhere
insists on. The §4 "which e1RM estimate does the 7% cap use" point is also valid (Epley vs Brzycki
average unstated). Correctly scoped Medium; fix (floor for reduce/deload, guarantee ≥1 increment
drop) is sound.

L3-13: VERDICT — CONFIRM (Medium)
Reasoning: Re-verified the weight sum: 0.40+0.20+0.10+0.10+0.10+0.05+0.05 = 1.00 exactly. Correct.
The dead-weight claim also traces: Sub-Spec 05 §4 FILTER step 1 includes "same movementPattern" as
a HARD constraint, and Sub-Spec 01 §4 says candidates are pre-filtered before scoring and that this
similarity() is what the substitution + weekly engines call. So in that path `a.movementPattern ===
b.movementPattern` is always true → the +0.40 (the "dominates" term, per the comment) is a constant
on every survivor, compressing the discriminating range to [0.40,1.0] and leaving only 0.60 of real
spread. The dominant weight contributes zero ranking power post-filter. Math right, mechanism right.
Medium is appropriate (mis-tuned ranking, not a hazard).

L3-14: VERDICT — DOWNGRADE to Medium → CONFIRM at Medium
Reasoning: The four PER-MUSCLE conditions are written as independent `if`s and are NOT a partition.
Re-traced the finding's own self-correction (which is honest): the "improving + ≥MRV" double-fire
is impossible (volume<MAV and volume≥MRV can't co-occur since MRV>MAV — correct). The real residual
issues survive: (1) GAP — `trend flat AND 1 < avgRIR < 3` (e.g. avgRIR=2) matches neither the
RIR>=3 nor RIR<=1 branch → no rule, undefined hold. (2) A muscle that is `flat AND avgRIR<=1`
(branch 3: hold/reduce_volume) AND `volume>=MRV proxy` (branch 4: reduce_volume/deload) fires BOTH
→ duplicate/competing-magnitude entries into muscleChanges[]. Same-direction but redundant/ambiguous.
Real partition defect. Medium is right — output is degraded/ambiguous but not contradictory in
direction (unlike L3-6, which crosses sign). CONFIRM at Medium.

---

## MISSED — logic/edge-case flaws L3 did not catch

L3-M1: Location — progressive-overload.md §3 Step 3 vs §4 e1RM >7% cap
Flaw: Step 3 unconditionally sets `nextWeight = round_to_increment(currentWeight + increment)` and
sets action=increase_weight. §4 says "if a proposed increase_weight implies an e1RM jump >7%
week-over-week, cap the increment and lower confidence." But §4 is described as a separate
"sanity-check" algorithm with NO defined hook back into the Step 3 output — there is no step in the
§3 tree that calls the §4 cap, and ProgressionDecision has no field carrying the capped value back.
Triggering input: a beginner on a small-loadIncrement accessory (loadIncrement low relative to
currentWeight) where +1 increment is itself <7%, fine — but a heavy-anchor mis-log (e.g. logged
weight double the real value) yields a huge e1RM jump; Step 3 still emits the raw
currentWeight+increment with no cap applied, because nothing wires §4 into §3.
Reasoning: Same class of "prose rule not wired into the executable tree" as L3-3 (§8 outlier), but
L3 only flagged the §8 case, not the §4 cap. The cap is the spec's stated guard against mis-logged
data and over-eager beginners and it has no insertion point.
Severity: High
Proposed fix: Add an explicit Step 3b in the §3 tree: after computing nextWeight, compute projected
e1RM delta; if >7%, set nextWeight to the largest increment keeping delta ≤7% (or hold) and
confidence=low. Make §4 a callable gate inside the tree, not a sidecar.

L3-M2: Location — progressive-overload.md §3 Step 1 (PAIN GATE) vs §2 SetPerformance contract
Flaw: Step 1 `if painReported -> action=swap_exercise`. But `painReported` is a separate scalar
INPUT to Algorithm A (see the INPUT line), while pain is actually captured per-session via logs and,
per weekly §2, as `painFlags[]` with jointStress. There is no defined mapping from a per-set or
per-session pain signal to the scalar `painReported`, and no threshold (one twinge on one set =
swap the whole exercise?). Triggering input: user logs mild discomfort on the final set only; if
that sets painReported=true, Step 1 fires swap_exercise and discards ALL other progression signal
for a session that was otherwise a clean increase.
Reasoning: The pain gate is binary and unthresholded, and there is a contract mismatch between the
rich jointStress/painFlags model (Sub-Spec 01 §2.4, weekly §2) and Algorithm A's single boolean.
Over-triggering swap_exercise is a worse UX failure than a missed add_rep (L3-2) yet L3 didn't flag
the input-contract gap.
Severity: Medium
Proposed fix: Define painReported as derived (e.g. jointStress severity ≥ threshold, or explicit
"pain" chip from §8 UX), distinct from generic soreness; specify per-joint, not whole-session,
gating so only the flagged movement is swapped.

L3-M3: Location — weekly-analysis.md §4 PER-EXERCISE plateau branch vs §3 derived signals
Flaw: The plateau branch gates on `skillRequirement low` ("if plateaued AND skillRequirement low ->
rotate"). For a HIGH-skillRequirement exercise that genuinely plateaus, NO branch fires (the else is
"hold"). So a high-skill anchor that has truly stalled (3 exposures, e1RM slope ≤0, avgRIR ≤1) is
held indefinitely with no rotation and no deload escalation from the per-exercise path — the
skill-gate, intended to avoid rotating away a skill-limited lift too early (Sub-Spec 01 §5 Q3),
permanently suppresses rotation even after the stall is confirmed real over 3 exposures.
Reasoning: §5 Q3 says "high skillRequirement + early weeks → likely skill, hold and coach; low skill
+ flat e1RM → real plateau." But §4 only encodes the low-skill arm; the "high skill but now
confirmed-plateaued after early weeks" transition is never re-evaluated. The skill gate has no
time/exposure escape hatch.
Severity: Medium
Proposed fix: Gate on `skillRequirement low OR weeksInProgram > skillGraceWindow` so a confirmed
plateau on a high-skill lift eventually rotates/deloads instead of holding forever.

L3-M4: Location — exercise-database.md §4 muscleOverlap (cosine) inside similarity()
Flaw: similarity() adds `0.20 * muscleOverlap(...) // cosine on emphasis vectors`. Cosine
similarity of two emphasis vectors is undefined (0/0) when either vector is the zero vector, and is
high even when MAGNITUDES differ wildly (cosine ignores magnitude). Triggering input: a candidate
whose muscleEmphasis is a strict scaled-down subset of the original (e.g. original {chest:1.0,
tris:0.3}, candidate {chest:0.5, tris:0.15}) returns cosine = 1.0 (identical direction) even though
it trains the muscle at half the emphasis — overstating similarity. Also any candidate with an
empty/all-zero emphasis (data error) yields NaN that propagates into finalScore.
Reasoning: L3-13 noted muscleOverlap and normDiff are "different metrics summed as commensurable"
but stopped there; it missed the concrete NaN-on-zero-vector failure and the magnitude-blindness
that mis-ranks subset-emphasis candidates. This is a runtime correctness bug, not just a scaling
nit.
Severity: Medium
Proposed fix: Guard zero vectors (return 0 overlap, not NaN); consider a magnitude-aware metric
(e.g. weighted Jaccard or 1 - normalized L1 distance) so half-emphasis ≠ full-emphasis.

L3-M5: Location — progressive-overload.md §3 Step 3 `every set.completed` vs §8 partial-log
Flaw: Step 3 increase requires `every set.completed`. §8 "Partial log: decide only on logged sets
if ≥ half." These interact badly: a partially-logged session where the logged sets all hit repMax
at good RIR but one set has `completed:false` (or is simply blank) can NEVER increase — Step 3's
`every set.completed` over the logged subset fails if any logged set is marked incomplete, and the
blank sets aren't "completed" either. Triggering input: 4 logged of 4, 3 maxed-and-completed, 1
logged but completed:false → Step 3 fails on the incomplete flag; Step 4 (below repMin) likely
fails; falls to add_rep/hold. Reasonable — BUT the interaction of `completed:false` with the SPARSE
count (Step 2 counts "sets logged," not "sets completed") is unspecified: does an incomplete-but-
logged set count toward `ceil(targetSets/2)` for the sparse gate? If yes, a session of all-incomplete
logged sets passes the sparse gate then makes a real decision on garbage.
Reasoning: "logged" vs "completed" are conflated across Step 2 (logged) and Step 3 (completed) with
no definition of how an incomplete-but-logged set is counted by the sparse guard. L3-4 looked at the
logged-count threshold but missed the logged-vs-completed semantic split.
Severity: Medium
Proposed fix: Define the sparse gate over COMPLETED sets, not merely logged rows; specify that
incomplete sets are excluded from both the count and the decision (or treated as failed sets per §8
outlier handling).

---


Verified against PRD.md, feature-tracker.md, sprint-plan.md, plus CLAUDE.md, Technical-Architecture.md, exercise-database.md.

---

L4-1: VERDICT — DOWNGRADE to High
Reasoning: The core claim survives scrutiny but the "zero analytics capability" wording is slightly overstated. I scanned F-001..F-033: none builds product-analytics event capture. The two telemetry mentions elsewhere do NOT cover the PRD §10 metrics: exercise-database.md §7 telemetry is engine-decision auditing (substitution/rotation acceptance, stall rate — "curation signals"), explicitly internal tuning, not "next prescription view rate" or "deload acceptance rate" funnel events; Technical-Architecture.md:344 "Vercel Analytics + logging wrapper" is page-view/web-vitals + an engine-decision audit log, not cohort-retention or screen-view/click-event instrumentation. So no feature produces the data for >60% view-rate, >50% deload-acceptance, >70% onboarding-completion, or >35% W4 retention; the sprint Ship Gates (sprint-plan §Overview) are genuinely un-evaluable as written. This is a real, MVP-relevant gap. But "un-passable / Critical" is too strong: these are post-launch measurement gates, not build blockers — the MVP ships and functions without them; adding event instrumentation is a bounded, well-understood task. High, not Critical.

L4-2: VERDICT — CONFIRM
Reasoning: PRD §10 column header is literally "Target (early)" with bare numbers and a "Why it matters" column that justifies relevance, not threshold (verified lines 157-163). feature-tracker §3 reproduces them as hard targets with no rationale/source column. Contrast F-002's ">=3 per cell" (feature-tracker:71) which carries an engineering rationale. Medium is appropriate — this is a framing/discipline flaw, not a build blocker.

L4-3: VERDICT — DOWNGRADE to High
Reasoning: The contradiction is real and verified: F-003 acceptance is "Generates valid periodized plan for all goal/experience/days combinations" (feature-tracker:72) and Sprint-1 DoD repeats "Plan is periodized correctly for all ... combinations" (sprint-plan:43), while §8 gap #1 admits split-selection logic "is high-level... Can't implement F-003 without detailed rules" (feature-tracker:157). Genuine self-contradiction worth flagging. But the reviewer's own characterization undercuts Critical: a missing detailed spec for a P0 feature is a normal pre-sprint deliverable (Sprint 2 is where F-003 is built; the gap can be closed in Sprint 0/1), and "all combinations" is loose-DoD wording, not proof the feature is unbuildable. This is a real specification-sequencing risk, but Critical overstates it. High.

L4-4: VERDICT — CONFIRM
Reasoning: Verified the equipment vocabulary mismatch is the join key: F-001 onboarding equipment is multi-select/String[] (PRD §5; feature-tracker:70), F-002 coverage cell is "(pattern x equipment profile)" with named profiles full_gym/dumbbells_only/home_minimal (exercise-database.md:150), and F-003 does "equipment-aware exercise selection" depending on F-001+F-002 (feature-tracker:72). A vocabulary mismatch genuinely breaks F-003 filtering and the F-002 coverage gate, and §8 lists it flat with cosmetic gaps (feature-tracker:160). High is correct — MVP-blocking but resolvable with a shared enum ADR, not Critical.

L4-5: VERDICT — DOWNGRADE to Medium
Reasoning: The factual core holds: §8 is one flat table with no severity/phase ranking (feature-tracker:151-168), mixing blockers (split-selection #1, equipment #4) with deferrable polish (export format, email). The "complete week trigger" sub-claim also verifies — Technical Objective is "no background jobs for v1" (feature-tracker:57) yet gap #8 leaves the week-completion trigger undefined (feature-tracker:164), implying it must be user-driven, an unmade decision. However, this finding substantially overlaps L4-3 and L4-4 (which already escalate the specific blockers individually); as a standalone "the table isn't ranked" meta-finding its independent severity is Medium — a documentation-hygiene issue. Double-counting the same blockers at High inflates the picture.

L4-6: VERDICT — DOWNGRADE to Medium
Reasoning: Verified: F-002 catalog (rich per-exercise metadata per feature-tracker:71 / exercise-database.md) is compressed into one Sprint-1 bullet alongside scaffolding/Prisma/auth/CI (sprint-plan:24-31), and PRD §11 names "Exercise DB too small" a top risk (PRD:173) without budgeting the mitigation. The labor-vs-estimate concern is fair. But the reviewer's headline "Infeasibility / dishonest" and severity High lean on an unstated assumption that the catalog must be exhaustive at launch; the doc only requires ">=3 per cell" coverage (~84 entries minimum, the reviewer's own number), which is a multi-day content task, not multi-week-blocking. This is a schedule-honesty / estimation flaw — Medium. (Note: this is exactly the "infeasible-for-solo overstated as severe" pattern the brief flagged.)

L4-7: VERDICT — CONFIRM
Reasoning: The circular dependency is real and verified: feature-tracker §7 defines the loop "Logger(F-005) → Progression(F-008) → Explanation(F-009) → Logger" (feature-tracker:144), F-008 depends on logged history, and F-011 "sparse data handling" exists precisely because early sessions lack signal (feature-tracker:80). The W4-retention bet (PRD:162) rests on adaptive value that is by construction invisible until ~2-3 weeks of logging, with no cold-start "wow" specified. High is defensible — this is a genuine product-strategy gap, not just documentation. Confirmed at High.

L4-8: VERDICT — CONFIRM
Reasoning: Cross-checked all four sub-claims. CLAUDE.md:77 asserts "Milestones map 1:1 to the 6-phase roadmap." (a) F-016/F-017 tagged "Phase 4-5" (feature-tracker:90-91) but scheduled wholly in Milestone 4/Sprint 10 (sprint-plan:145-151) — confirmed. (b) F-022/F-023 tagged "4-5" (feature-tracker:96-97) land in Milestone 5/Sprint 13 (sprint-plan:185-191) — confirmed, "4-5" tag is meaningless. (c) F-029 tagged "4+" (feature-tracker:108) but scheduled Milestone 6/Phase 6+ (sprint-plan:216) — confirmed real mismatch. (d) F-030 tagged "1+" (feature-tracker:109) but Milestone 6 (sprint-plan:217) — confirmed. The "1:1" convention is honored at milestone-grain only; feature phase-tags genuinely disagree with milestone placement. Medium is right — a consistency/traceability defect, not a build blocker.

L4-9: VERDICT — CONFIRM
Reasoning: Verified F-030 "Variant generation tooling" tagged "1+" (feature-tracker:109) yet parked in Milestone 6 "not yet scheduled" (sprint-plan:208-217), and its stated dependency is F-002 (feature-tracker:109) while logically F-002's hand-curation could depend on F-030 — an inverted/circular dependency. The schedule contradiction (1+ vs Milestone 6) is concrete. Medium is appropriate; ties correctly to L4-6's curation-labor concern.

L4-10: VERDICT — DOWNGRADE to Medium
Reasoning: Two parts. The factual claims verify: F-022 affinity carries "explicit + implicit signals; time decay; explore/exploit" (feature-tracker:96), F-023 is ~15-30 gated techniques (feature-tracker:97), F-016 does per-muscle/per-exercise conflict resolution across MEV/MAV/MRV (feature-tracker:90), and Sprint 13 bundles affinity-scoring + technique-catalog + affinity-integration in one sprint (sprint-plan:185-191) — heavy. The "fast follow" label is PRD §6 P1 wording (PRD:100-103). BUT the strongest sub-claim — that F-022's "explore/exploit + decay" violates the "rule-based, not ML" decision — is overstated: explore/exploit and time-decay are deterministic heuristics (epsilon-greedy / decay curves are not learned models), so this is a labeling-tension worth an ADR, not a foundational-principle violation. The scope-creep-mislabel point is valid but is a P1/post-MVP estimation concern with no MVP impact; Medium fits better than High.

L4-11: VERDICT — CONFIRM
Reasoning: Verified subjective DoD items: "Logging is faster than a notes app" (feature-tracker:74), "Works well on mobile (one-handed, gym lighting)" (sprint-plan:76), "credible periodized plan" (feature-tracker:122), "dense but readable" (sprint-plan:183), "periodized correctly for all ... combinations" (sprint-plan:43). These sit beside genuinely testable DoDs ("log without using a keyboard", sprint-plan:72; ">90% coverage / golden table reproduces exactly", sprint-plan:113-118). The contrast is real; non-measurable gate checkboxes are a legitimate QA flaw. Medium is correct.

L4-12: VERDICT — CONFIRM (as a correctly-recorded null finding)
Reasoning: The reviewer rejects the %1RM-non-goal-violation hypothesis, and that rejection is correct. PRD non-goal/foundational stance is about not requiring max testing / %1RM-based prescription (PRD:16 "won't and shouldn't max out"; anti-persona "powerlifters needing %1RM block periodization", PRD:59). F-018 computes estimated 1RM (Epley/Brzycki) only for trend charts + a >7% jump guard (feature-tracker:92), never prescribing from %1RM. Honest null finding; Low/no-action is right. Keeping it documented is good adversarial hygiene.

---

## MISSED — product/scope flaws L4 did not catch

L4-M1: VERDICT — new finding
Location: sprint-plan.md §Milestone 3 ("TRUE MVP"); PRD §12 ("Ship Phases 1-3 as the true MVP"); PRD §11 risks
Flaw: No kill / pivot / rollback criteria at any milestone gate. Milestone 3 is declared "where the product becomes real," yet there is no defined cut line for "what if Phase 3 reveals the rule-based engine produces bad/untrusted prescriptions?" The PRD §11 risk table lists risks but no decision rule (e.g. "if golden table can't be made to feel credible to N test users, halt and rethink the model"). Each milestone has a "Ship Gate" framed as a forward metric, never a stop/rollback condition.
Reasoning: For a solo dev betting everything on the adaptive engine being the differentiator, the highest-leverage risk is the engine being subtly wrong after months of build. With no pre-committed kill criteria, the plan has no off-ramp; sunk-cost continuation is the default failure mode. This is a more serious scope-governance gap than several confirmed Medium findings.
Severity: High
Proposed fix: Add explicit per-milestone exit/kill criteria (and a rollback definition) — e.g. M3 gate: "double-progression reproduces the golden table AND >=X of Y dogfood weeks felt correct to the builder/testers, else freeze and revise the progression model before M4."

L4-M2: VERDICT — new finding
Location: sprint-plan.md Milestone 4 Sprint 10 (F-016 weekly review) vs Milestone 3 dependencies
Flaw: Hidden dependency-ordering risk / partial cycle around "deload." F-010 deload detection is delivered in Milestone 3 (Sprint 7), but the richer fatigue/volume signals that justify a deload (MEV/MAV/MRV, weekly trend) live in F-016 weekly-review, scheduled a whole milestone later (Sprint 10). So M3's deload is built on a thinner signal than M4 will later define, risking a rework of the deload logic when F-016 lands — an implicit backward dependency the sprint plan does not flag.
Reasoning: The plan asserts clean forward dependencies (F-010 depends only on F-008), but deload quality is coupled to weekly aggregation that arrives later; this is the kind of ordering hazard L4-8/L4-9 hunt for but missed here.
Severity: Medium
Proposed fix: Either scope M3 deload explicitly as "v1 e1RM-slope-only, to be superseded by F-016 signals," or note the expected M4 rework so it is budgeted.

L4-M3: VERDICT — new finding
Location: PRD §4 anti-persona ("total novices who won't log anything") vs feature-tracker §6 Returning Rachel + F-011/F-023
Flaw: Anti-persona leakage. "Returning Rachel" (beginner/early-intermediate after a break) and the conservative-defaults/sparse-data machinery (F-011, F-023 "beginners get straight sets only") shade heavily toward the very beginners the PRD declares anti-persona. The boundary between "secondary persona Rachel" and "anti-persona total novice" is undefined, so onboarding/plan-generation has no rule for who to refuse or down-scope.
Reasoning: An undefined persona boundary leaks scope into beginner hand-holding features that compete for the same solo-dev budget as the intermediate differentiator; the docs optimize for two directions at once without saying where Rachel stops and the anti-persona begins.
Severity: Medium
Proposed fix: Define the Rachel/anti-novice cut explicitly (e.g. "supports returning lifters with prior training base; does not target never-trained users") and ensure F-001 onboarding routes/declines accordingly.

L4-M4: VERDICT — new finding
Location: feature-tracker §7 ("free tier includes generate + log + basic progression") vs Business-Case freemium gating (analytics/variation/affinity behind Pro)
Flaw: Monetization/MVP-value tension unexamined in scope. The free tier is Phases 1-3 (generate + log + progression); the paid "wow" features (analytics F-018-021, variation F-013-014, affinity F-022) are all Phase 4-5. This means the MVP that ships (Phases 1-3) contains zero monetizable surface, and the features that justify payment are exactly the later, heaviest, schedule-risk features (see confirmed L4-10). Revenue is gated behind the most at-risk work.
Reasoning: A scope plan where 100% of paid value sits in the latest, least-certain milestones is a business-scope risk the PRD/tracker never surfaces; it compounds L4-7's retention concern (free users may churn before paid value appears).
Severity: Medium
Proposed fix: Either pull one lightweight paid hook earlier or explicitly accept "MVP is free, monetization begins at M5" as a stated, risk-acknowledged decision.

---


Reviewer stance: skeptical of the FINDINGS, not the docs. Verified against UIUX-Spec.md, PRD.md, catalog-recommendations.md §8, progressive-overload.md, weekly-analysis.md.

---

L5-1: VERDICT — DOWNGRADE to High
Reasoning: The doc-accuracy half of this finding is CONFIRMED: `SetPerformance.rir` is non-optional (progressive-overload §2), step 3 gates on `every set.rir >= minRIR(phase)`, and §3's only sparse guard is a COUNT guard ("sets logged < ceil(targetSets/2)"), NOT a missing-FIELD guard — so there is genuinely no documented engine path that runs without per-set RIR. The tension with "faster than a notes app" (UIUX §1.1, F-005) is real and unreconciled. However, "Critical" overstates it for two reasons: (1) at planning stage this is a design-reconciliation gap (needs an ADR), not a shipped defect that breaks users; the proposed fix is itself "write an ADR," which is High-grade work, not a fire. (2) Part of the argument ("garbage RIR if users default the slider") is a behavioral hypothesis, not a doc contradiction — the pre-fill copies "last session's numbers" (UIUX §3.3) and the spec never says it pre-fills RIR (see L5-9, which the author themselves flags as undecided). The hard, defensible core — mandatory per-set RIR with no degraded-data branch vs. an explicit speed/zero-keyboard promise — is a legitimate High. Downgrade.

L5-2: VERDICT — DOWNGRADE to Medium
Reasoning: Factually CONFIRMED that §6 lists six states with a one-line tone/intent each and zero component/copy/placement. But the prompt's own test applies: this is "not yet wireframed," not "a spec gap that blocks a decision." UIUX is "Draft v1" and §6 is explicitly a forward-looking checklist titled "States to design (don't skip these)" — i.e. the doc is correctly flagging these AS work-to-do, which is the right behavior at planning stage, not a defect. The author's strongest sub-point (confidence=low is high-frequency, emitted on EVERY ProgressionDecision per progressive-overload §2, and sparse is the entire first 2-3 week new-user window) is valid and is why this isn't a clean REJECT — an undesigned but guaranteed-100%-of-users first-run state warrants Medium. But "High" treats absence-of-wireframe as a blocking spec defect, which over-reads a draft. Downgrade to Medium.

L5-3: VERDICT — CONFIRM (High)
Reasoning: Verified: `WeeklyAdjustment` (weekly-analysis §6) returns `muscleChanges[]`, `intensityChanges[]`, `rotations[]` each with per-element `reason`, plus `deloadReason`, and the §5 worked example alone emits 4 reason lines for ONE muscle. UIUX §5 mandates ReasonBanner "consistent styling everywhere" with no hierarchy/dedup/stacking limit, directly tensioning principle 5 ("no clutter") and principle 2. This is a genuine spec gap that DOES block a build decision (an engineer cannot lay out the weekly screen without a density rule), not merely an unwireframed state. Note the proposed fix is partly already enabled — `summaryHeadline` exists in §6 — which strengthens the finding (the hero field exists but the spec never says to demote the rest). High is correct.

L5-4: VERDICT — CONFIRM (High)
Reasoning: Verified: progressive-overload §6 asserts deload is "Always offered with a reason and accept/snooze control (never silently forced)" and lists "scheduled deload week reached (phase map)" as a trigger; UIUX has no deload-OFFER screen (§6 only specifies the deload-WEEK amber tint). "Snooze" semantics are genuinely undefined — and critically, the spec gives two trigger CLASSES (fatigue-detected vs scheduled-periodization) with no statement of whether a scheduled phase deload is even snoozable, which is a real decision-blocking ambiguity, not taste. Deload-acceptance-rate >50% is a named success metric (PRD §10), so the one interaction producing that metric being unspecified is a legitimate High. Confirm.

L5-5: VERDICT — CONFIRM (Medium)
Reasoning: Verified: UIUX §3.1 lists 8 steps; only "Starting strength" is marked optional, the other 7 gate plan generation; Injuries is "chips + free-text" (PRD §5 confirms "multi-select + free text", example "no overhead pressing") — free-text on the keyboard-averse device is real. Onboarding completion >70% is a named metric (PRD §10). The "skip where sensible / never block on optional" mitigation in §3.1 is real but thin. The severity is appropriately Medium (not a safety/data-integrity issue; a funnel-optimization concern with a standard fix). One caution: the "long funnel hurts >70%" claim leans on general consumer-onboarding priors rather than anything doc-specific — defensible as Medium, would be overstated at High. Confirm at Medium.

L5-6: VERDICT — DOWNGRADE to Low
Reasoning: Several sub-claims are CONFIRMED by docs: catalog §8 does pile 👍/👎 on the exercise card post-set AND on session-end, long-press chips map to DIFFERENT consequential engine responses (§5.1/§5.3: pain→safety, "never again"→the one true hard exclude), and §5.1 itself admits "most users won't rate diligently." The destructive-mistap concern ("never again" with no specified undo) is legitimate and overlaps L5-8's mis-tap thesis. BUT the severity is inflated by a design-taste argument: §8 explicitly says grading is "optional / never mandatory," so it does not actually contradict the speed promise the way mandatory RIR (L5-1) does — an optional, ignorable thumbs widget is not the same defect as a required judgment per set. The genuinely actionable, doc-grounded residue is narrow: (a) accidental "never again" needs a confirm/undo, (b) keep destructive grading off the active set card. That is a Low-severity spec refinement, not a Medium product flaw. Most of the "card is now busy" argument is the same point as L5-8 and is taste-flavored. Downgrade to Low.

L5-7: VERDICT — DOWNGRADE to Low
Reasoning: Verified the factual basis: UIUX §5 defines `RirSlider` (0-5), §1.4/§7 list "sliders" as a minimal-typing primitive alongside "screen-reader labels on every input," and RIR is a 6-value discrete, decision-critical input (progressive-overload §3 gates on it). The argument that a discrete decision-critical value is better served by a segmented/stepper control than a drag-slider is reasonable. HOWEVER this is substantially a design-taste / implementation-choice opinion dressed as a defect: the spec already says "steppers/sliders over text fields" and "≥44px, SR labels on every input" (§7) — the accessibility GOALS are stated; the slider-vs-segment choice is an implementation detail an engineer can resolve without a spec change, and a 6-step slider with snap-to-tick is a legitimate pattern, not a contradiction. No doc actually claims the slider is continuous or unlabeled. This is a worthwhile design note (the proposed ADR is good) but not a Medium defect. Downgrade to Low.

L5-8: VERDICT — CONFIRM (High)
Reasoning: Verified: §3.3 genuinely co-locates per-set row (weight/reps/RIR/complete), auto-starting RestTimer, "Substitute exercise" (SubstituteSheet bottom-sheet per §5), "flag pain toggle on the set," "add note," "repeat last set" — plus the §8 grading widget. The load-bearing claim is doc-accurate and severe: progressive-overload §3 step 1 makes `painReported` a hard STOP that forces `swap_exercise`, and weekly-analysis §4 global gate queues a swap on pain. So an accidental pain toggle adjacent to the complete button doesn't just corrupt one input — it forces the user's exercise to be swapped, mid-workout, unrequested. The spec gives no thumb-zone/z-order/"what shows when" rule, while principle §1.5 demands "no clutter during a working set" — the §3.3 control list contradicts §1.5 by its own contents. This is a decision-blocking layout gap with a safety-relevant failure mode, not taste. High is correct (arguably the strongest finding in the set).

L5-9: VERDICT — CONFIRM (Medium)
Reasoning: These are the doc's OWN admitted gaps (feature-tracker §8 — not re-read here but quoted consistently and the three items are independently corroborated: "repeat last set" appears in UIUX §3.3 with no interaction spec; session-end summary is named in §3.3/Flow D but never detailed; Progress page §3.4 charts have no empty/error states). The "repeat last set copies RIR?" question is a genuine fork that compounds L5-1, and analytics empty-state hitting 100% of week-1 users is correct (every new user has no chart data). These are real spec-completion gaps. Medium is right — they're known, bounded, and fixable without new features; none is individually a blocker on the scale of L5-3/L5-4/L5-8. Confirm. (Minor: this finding partly overlaps L5-1 and L5-2; not double-counting severity, just flag the dependency.)

L5-10: VERDICT — CONFIRM (Low)
Reasoning: Verified: UIUX §3.5 says "warn when an edit will reduce measurability (e.g., swapping an anchor mid-block) — but allow it" with no copy/component/mechanism; F-024 "guardrails warn but allow." The consequence is real — progressive-overload §6 plateau/deload logic depends on anchor stability for e1RM slope, and weekly-analysis §4 explicitly holds anchors "for measurability," so an anchor swap genuinely orphans that lift's trend. "Warn but allow with an undesigned warning = allow silently" is a fair characterization. The author correctly self-limits to Low given P2 priority. Confirm at Low — accurate scope and severity.

---

## MISSED ISSUES (UX flaws L5 did not catch)

L5-M1: VERDICT — Data loss on mid-workout app kill / no offline logging
Location: PRD §6 P2 item 12 ("PWA / offline logging" deferred to P2); UIUX §3.3 (workout page); PRD §11 risk row 1 ("Users don't log consistently → engine has no data").
Flaw: Offline/PWA logging is explicitly deferred to P2, yet the MVP (Phases 1-3) ships the logger and progression engine. Gyms have notoriously poor connectivity (basements, dead zones). There is NO spec for what happens if the network drops or the browser tab is killed mid-session: are logged sets persisted locally and synced, or lost? A user who logs 18 sets and loses them on a backgrounded-tab kill or a failed save will not return — and the lost session also silently starves the engine (the exact PRD §11 risk).
Reasoning: This is more severe than several confirmed L5 findings because it's a data-INTEGRITY failure on the core engagement surface, not a layout nit, and it hits the primary persona (Ian "will actually log sets") in the primary environment (mid-gym). The spec optimizes logging SPEED obsessively but never addresses logging DURABILITY.
Severity: High
Proposed fix: Specify mid-session persistence for MVP even without full PWA: write each set to local storage / IndexedDB on complete, optimistic UI, background sync with conflict resolution, and an explicit "unsynced — will save when back online" state. Pull a minimal offline-write guarantee out of P2 into P0/P1.

L5-M2: VERDICT — Network-failure UX has no spec on any write surface
Location: UIUX §3.3 (set complete → save), §3.1 (onboarding "Generating your plan…" transition), Flow D (weekly rollover "confirm to proceed").
Flaw: Every write moment — completing a set, "Generating your plan," confirming the weekly adjustment, saving the session-end summary — assumes the happy path. No loading/error/retry state is specified for any of them. "Generating your plan…" with a dead network leaves a new user stuck on a spinner at the highest-intent moment (just finished 8 onboarding steps); a failed weekly-rollover confirm could leave the plan in an ambiguous state (weekly-analysis §8 says the engine is idempotent, which is good, but the UI never surfaces retry).
Reasoning: Complements L5-9's "no error states for charts" but is broader — L5-9 only flags READ surfaces (analytics); the WRITE surfaces are where failure actually costs data and trust. Undesigned failure UX on a write that mutates the plan is worse than on a read.
Severity: Medium
Proposed fix: Define loading/error/retry for every server action: optimistic with rollback on set-complete; a retriable error state on plan generation and weekly confirm; lean on the documented idempotence (weekly §8) so retry is safe.

L5-M3: VERDICT — "Complete week" / weekly rollover has no timezone or boundary definition
Location: weekly-analysis §8 ("Trigger: on 'complete week' (user action) OR a scheduled Vercel Cron nightly check that fires when a program week elapses"); UIUX Flow D.
Flaw: Two competing triggers (manual "complete week" vs nightly cron when "a program week elapses") with no defined week boundary, no timezone anchor, and no rule for what happens if BOTH fire (user manually completes Saturday night; cron also fires for that week). A user training across a timezone change, or who logs a make-up session after the cron rolled the week, can get a week closed early, double-processed, or split. Idempotence (§8) protects against double-WRITE of the same week, but not against the cron and the user disagreeing on WHICH sessions belong to the week.
Reasoning: This is a subtle correctness bug the L5 lens (UX-focused) missed because it lives at the engine/UX seam. It can produce a wrong weekly adjustment (the trust-critical output) from a boundary dispute, not from a bad algorithm.
Severity: Medium
Proposed fix: Define the week as a closed interval in the user's stored timezone; make manual "complete week" authoritative and have cron only fire as a fallback for never-completed weeks; specify how late/make-up sessions after rollover are attributed (next week vs reopen).

L5-M4: VERDICT — First-session / no-history experience contradicts the "what to beat" UI
Location: UIUX §3.3 ("Previous performance inline 'last: 10,10,9 @ 135'"), §3.3 ("Pre-fill each set with last session's numbers"); progressive-overload §8 ("First-ever exposure (no history)"); §3.1 starting-strength is OPTIONAL.
Flaw: The workout card's core orientation affordances — "previous performance ('last: …')" and "pre-fill with last session's numbers" — have NO defined behavior on the first-ever exposure, which is EVERY exercise in week 1 for EVERY new user. If starting strength was skipped (it's optional), there is no last-session number to pre-fill and no "last:" line to show. The engine has a documented fallback (progressive-overload §8: "conservative bodyweight-derived estimate, confidence=low"), but the UI spec never says what the SetRow shows when there is nothing to pre-fill or compare against — an empty stepper? a guess? a prompt to enter a starting weight inline?
Reasoning: L5-2 flags the "empty/sparse" STATE as undesigned generically; this is the specific, guaranteed, 100%-of-week-1 instance where the two headline speed features (pre-fill, previous-perf) have no input. It's the literal first impression of the core screen.
Severity: Medium
Proposed fix: Specify the first-exposure SetRow: show the engine's conservative starting estimate as the pre-fill with a "starting estimate — adjust to your working weight" hint, replace the "last:" line with a "first time on this — log it to start tracking" note, and offer inline starting-weight entry for users who skipped onboarding's optional step.

L5-M5: VERDICT — Notification / cron-digest delivery has no permission or channel UX
Location: weekly-analysis §6 ("a digest is shown on the weekly-review screen + optional email"), §8 (nightly cron); Business Case §6 (retention loop, referenced).
Flaw: The retention loop depends on the weekly digest reaching the user (email and/or the cron-fired rollover), but there is no spec for the permission/opt-in UX, channel choice, or what the user sees if email is off and they don't open the app — the cron quietly rolls the week and the "review + confirm" (Flow D) the spec says is required never happens. Web push isn't mentioned at all despite being the natural nudge channel for a web app.
Reasoning: A retention mechanism with no delivery/permission UX silently fails for the majority who ignore email. L5 covered in-app explainability density (L5-3) but missed that the explanation has to be DELIVERED to matter.
Severity: Low
Proposed fix: Specify digest delivery: opt-in email at onboarding or first weekly rollover, define the in-app "your week is ready to review" entry point for users who never enabled email, and decide whether the cron auto-applies or only stages the adjustment pending the user's Flow-D confirm.

---


Reviewer-of-the-reviewer stance: skeptical of THE FINDINGS. Each verdict is grounded in the cited doc.

---

L6-1: VERDICT — DOWNGRADE to Medium
Reasoning: The reviewer overstates the gap. Business-Case §3 footnote explicitly names the moat as "product discipline — controlled rotation + explainability + a well-curated exercise DB tuned over time with real usage data," conceding only the *algorithm* (not the whole product) is copyable. The reviewer treats "rules are copyable" as if the doc claimed rules were the moat — it doesn't; the doc already locates defensibility in curation + UX discipline + accumulated DB quality. That those are weak/imitable moats is a fair *strategic* critique, but it is a known-risk-already-named, not an undisclosed contradiction. The circularity point (moat depends on retention the moat creates) is legitimate and worth an ADR, but this is a strategy-quality concern, not a High-severity defect. Downgrade.

---

L6-2: VERDICT — CONFIRM (High)
Reasoning: Real tension. Business-Case §5 recommends freemium with Free = "generate + log + basic progression" while §1/§3 position "adaptation is THE differentiator." If basic progression (the explained UC-3 increase) is free, the aha is given away; if adaptation is gated, the acquisition pitch is false for the free user. §5 itself says "Need enough free value to retain" AND §8 says "Free tier too generous → no conversions" — the doc holds both horns without resolving them. The pricing-vs-thinner-product point ($7-9 anchored against influencer apps that bundle video/nutrition; Overload is web-only, no video, no nutrition per PRD §9) is also fair. High stands.

---

L6-3: VERDICT — CONFIRM (High)
Reasoning: Verified against the docs the reviewer cites. PRD §7 golden table puts the FIRST load increase at week 4; progressive-overload.md §6 requires "last 3 exposures" for plateau and "2 consecutive weeks" for deload. Business-Case §10 sets PMF signal at "week-4 retention >35%." So the earliest adaptive "magic" structurally lands at/after the exact measurement point — a genuine time-to-value vs retention-cliff mismatch baked into the product's own logic. The proposed fix (re-baseline window or synthetic day-1 aha) is sound. High stands.

---

L6-4: VERDICT — CONFIRM (Medium)
Reasoning: Business-Case §9 step 2 ("Concierge MVP for 10–20 users… hand-run the progression decisions if needed") and step 3 (">35% W4 retention") are accurately quoted. At N=10–20 a 35% rate is 3–7 users — statistically meaningless, and the Wizard-of-Oz validity gap (concierge validates founder judgment, not the automated engine that ships) is a real, classic trap for a rules-engine product. Medium is the right severity — it's a methodology flaw, not a safety/launch blocker. Confirm.

---

L6-5: VERDICT — CONFIRM (High)
Reasoning: Business-Case §7 names curation as "the real cost" and "the asset that makes substitutions good," while §8 flags solo bandwidth as a risk — the named moat is the named bottleneck. The substitution engine (variation-substitution.md §4 FILTER step) depends on `contraindications ∩ user injuries == ∅` and `jointStress` tags; mis-tagged contraindications/joint-stress directly feed the safety path (and L6-6/L6-7). That makes under-tagged curation both a delivery risk AND a safety risk, correctly linked. The fix (minimum viable catalog + credentialed S&C sign-off gate on contraindication tags) is appropriately targeted. High stands.

---

L6-6: VERDICT — CONFIRM (Critical), with scope corrected/tightened
Reasoning: The core scope claim is VERIFIED and precise. The progression engine actively prescribes load increases (progressive-overload.md §3 step 3; PRD §7 table week 4). The ONLY safety gate on that path is the self-reported `painReported` boolean (§3 step 1), and §7 autoregulation actively pushes HARDER ("good day → +1 rep or micro-load bump") off a single first-working-set RIR. Critically, the "consult a professional" nudge is ABSENT from the load-increase path: UIUX Flow B (the explained-progression banner) and §3.3 line 70 show only "action + reason" — no safety framing. The professional-input nudge exists ONLY on the pain→swap branch (Flow C, §6 "Pain flagged" state) — i.e. only AFTER something hurts. Onboarding (UIUX §3.1) collects injuries but has NO health-screening gate, NO disclaimer acknowledgment, NO waiver. The only disclaimer is one boilerplate line at Architecture §7.332, not surfaced at any decision point. So the fix is correctly TARGETED, not alarmist: the gap is specifically the absence of a decision-point safety nudge / acknowledged waiver on the LOAD-INCREASE (and autoregulation) path, plus making autoregulation off-by-default for beginners. Critical is justified because this is an automated "lift more" instruction to untrained users (Returning Rachel persona) with a reactive-only brake. Confirm.

---

L6-7: VERDICT — DOWNGRADE to High
Reasoning: The DOCUMENTATION-GAP half of this finding is real and verified: variation-substitution.md §5 (pain row) optimizes for "lowest joint stress on flagged joint" and resets baseline with NO disclaimer text, NO professional nudge, and NO "stop/rest" first-class option — those live only in UIUX Flow C / §6 and PRD §11, not pinned into the engine spec that implements it. UC-5's "keeps training safely instead of abandoning" is indeed retention-framing on a safety decision. All true. BUT the "Critical / practice-of-medicine" severity is risk-counsel overreach: pain-driven exercise substitution with a disclaimer + professional-input nudge is standard, widely-practiced fitness-app behavior, and the spec already routes to "recommend professional input" and "never diagnose" (PRD §11, Arch §7.332). The genuine, actionable defect is the MISSING "stop/rest, this may need assessment" path and the spec-vs-prose disclaimer gap — High-severity and fixable, not a Critical regulatory existential. The reviewer's own strongest fix items (pin disclaimer into Spec 05; add a STOP path; strip retention copy) are High-grade hardening, not Critical. Downgrade to High.

---

L6-8: VERDICT — CONFIRM (High)
Reasoning: ml-form-check.md §3 line 50 / §7 base the privacy + "sidesteps a large class of liability" claim entirely on on-device + keypoint-only storage. In a Next.js/browser (TF.js/WASM) context "on-device by default" is a policy, not an architecturally enforceable property — nothing structurally blocks a future frame-upload path; §10's "privacy test" checks only the default path, not that no path can transmit. The BIPA/GDPR Art. 9 point is legitimate: stored pose keypoints of an identifiable person are plausibly biometric/special-category data, which would make "we only store keypoints" potentially backwards. No DPIA, lawful-basis, or consent flow is specified, and §5.1 opt-in training-data contributions compound it. This is correctly scoped as a feature flagged R&D/NOT-MVP, so High (not Critical) is appropriate. Confirm.

---

L6-9: VERDICT — CONFIRM (Medium)
Reasoning: ml-form-check.md §5.1/§6 contain policy words ("licensed datasets, commissioned filming, consented opt-in," "bias audit before ship") with no owner, budget, benchmark, subgroup taxonomy, or numeric threshold ("no large accuracy gaps" — "large" undefined). §9 admits the true cost is data/labeling "budget for that or don't start it," which against Business-Case §7's "$0–15/mo, the build is time not cash" effectively means unfundable as scoped. Since the feature is explicitly R&D/NOT-MVP, Medium is correct severity — it's a "don't market vaporware as a differentiator" governance issue, not a launch blocker. Confirm.

---

L6-10: VERDICT — CONFIRM (High)
Reasoning: Architecture §7.331 calls PII "minimal (email + training data)," but the collected set includes injuries + per-set pain flags (PRD §5/§7, UIUX §3.1 free-text), body weight (F-027), and R&D body video/keypoints — health/health-adjacent data in GDPR Art. 9 / CCPA SPI territory. The team's own feature-tracker gap #3 concedes the export format is undefined, so the GDPR commitment is unimplemented. No ToS, Privacy Policy, lawful basis, retention policy, or deletion-propagation spec exists anywhere in scope. "Minimal PII" materially understates the regulatory surface. High stands.

---

L6-11: VERDICT — CONFIRM (Medium)
Reasoning: progressive-overload.md §5 explicitly disclaims MEV/MAV/MRV as "conservative per-experience defaults… not claims of precision," yet F-019 sells a Pro analytics chart "vs recommended MEV/MAV/MRV band" against those very constants, and §5 also auto-recommends "add 1–2 sets to lagging-but-responsive muscle" off them. The blended false-precision-marketing + minor-overtraining-risk framing is fair, and the fix (label bands as population guidance, cap volume increases, don't market as personalized) is proportionate. Medium is right. Confirm.

---

L6-12: VERDICT — CONFIRM (Medium)
Reasoning: Business-Case §6 lists only zero-cost organic channels (subreddits/Product Hunt/build-in-public) and "publish exactly when the app adds weight and why" — which does accelerate the L6-1 commoditization risk and hands the copyable ruleset to DIY users. §8 flags solo bandwidth while loading content + curation + build onto one person. No CAC/LTV, no payback math, no second channel; the only retention mechanism (weekly email) is an unspecified gap per feature-tracker. Medium is appropriate for a strategy/planning-completeness gap. Confirm.

---

# MISSED ISSUES (business / safety / privacy flaws L6 did not catch)

---

L6-M1: Minors / under-18 users — no age gate
Location: UIUX §3.1 onboarding; Business-Case §6 GTM (lifting subreddits/Discords/YouTube, audiences that skew young).
Flaw: There is NO age collection, NO age gate, and NO parental-consent flow anywhere in onboarding, yet the app (a) prescribes automated load increases to minors and (b) collects health-adjacent data (injuries, pain, body weight) from them. Under-13 data triggers COPPA (US) and under-16 triggers GDPR-UK/EU child-consent rules; prescribing progressive loading to a developing musculoskeletal system is also a heightened injury/liability surface.
Reasoning: The whole compliance posture (L6-10) and safety posture (L6-6) silently assume adult users, but nothing enforces it; the GTM channels actively recruit a teen-heavy audience.
Severity: High
Proposed fix: Add a date-of-birth / 18+ attestation at onboarding; block or parental-gate under-18; document COPPA/GDPR-child handling in the data-handling spec.

---

L6-M2: No ToS / EULA — liability allocation never established
Location: Cross-cut; nothing in PRD, Business-Case, Architecture §7, or UIUX specifies Terms of Service / EULA.
Flaw: L6-10 mentions "add ToS" inside a privacy fix, but no finding treats the ABSENCE of a Terms of Service / assumption-of-risk agreement as its own defect. Without an accepted ToS containing a limitation-of-liability clause, assumption-of-risk waiver, and arbitration/venue terms, the "not medical advice" disclaimer (Arch §7.332) is unenforceable and the app has no contractual liability shield for the injury exposure in L6-6/L6-7.
Reasoning: A footer disclaimer with no accepted contract provides little legal protection; this is the missing legal foundation under the entire safety risk surface.
Severity: High
Proposed fix: Draft and require click-through acceptance of ToS + assumption-of-risk waiver at signup, as a launch blocker; pair with the health screening from L6-6.

---

L6-M3: Pro-tier payment / PCI scope unaddressed
Location: Business-Case §5 (Pro $7–9/mo) and §7 cost table (no payment line item).
Flaw: A paid subscription tier is core to the business model, but no doc specifies a payment processor, subscription/billing flow, refund/cancellation policy, sales-tax/VAT handling, or PCI-DSS scope. The §7 cost table omits payment-processing fees (~3% + Stripe/processor costs) from the unit economics that L6-2/L6-12 already question.
Reasoning: Monetization is asserted without any billing-stack or compliance plan; under-counted processor fees further weaken the thin margin math.
Severity: Medium
Proposed fix: Add a billing spec (use Stripe/Paddle as merchant-of-record to offload PCI + tax), define refund/cancellation policy, and fold processing fees into the cost model.

---

L6-M4: Exercise-instruction content liability (coaching cues), independent of pain path
Location: ml-form-check.md §4 (pairs feedback with stored coaching `cues`); exercise-database spec `cues` field; UIUX exercise display.
Flaw: L6-6/L6-7 cover load-increase and pain-swap, but the app also ships per-exercise coaching CUES / technique instructions as content. Incorrect or incomplete form instruction (e.g. a cue that contributes to injury on a heavy compound) is a product-content liability distinct from the algorithmic prescription, and the curation is by an unverified solo builder (L6-5). No editorial review gate or content disclaimer is specified for the cue text.
Reasoning: Static instructional content carries its own "negligent instruction" exposure separate from the adaptive engine; it's part of the same under-curation risk but unaddressed by any L6 finding.
Severity: Medium
Proposed fix: Require credentialed review sign-off on coaching cues (same gate as contraindication tags in L6-5); attach the "informational, not coaching" disclaimer to instructional content.

---

L6-M5: ADA / WCAG accessibility as legal risk
Location: UIUX-Spec throughout (RirSlider, steppers, haptics, "zero keyboard" flows, color-coded states — amber deload, green sets).
Flaw: The UX leans on slider/stepper gestures, color-coded states, and "zero keyboard" interactions with no stated WCAG 2.1 AA target, keyboard-navigation, screen-reader, or color-contrast (color-only state signaling) requirements. For a US consumer web product this is an ADA Title III litigation surface (a well-known demand-letter target) and excludes disabled users.
Reasoning: Accessibility is entirely absent from the spec; color-only signaling and gesture-dependent logging are concrete WCAG failures with legal exposure.
Severity: Medium
Proposed fix: Adopt WCAG 2.1 AA as an explicit non-functional requirement; ensure non-color state cues, keyboard operability, and labeled controls; add to launch checklist.

---

L6-M6: No data-breach / incident-response plan; processor DPAs unaddressed
Location: Architecture §7 (security/privacy) and §8 (Supabase/Neon + Vercel).
Flaw: Health-adjacent data (injuries, pain, body weight, future biometric keypoints) is stored on Supabase/Neon + Vercel, but there is NO breach-notification plan (GDPR Art. 33/34 72-hour clock; US state breach laws), no incident-response runbook, and no mention of executing Data Processing Agreements with Supabase/Neon/Vercel/Sentry as sub-processors. L6-10 covers export/delete/retention but not breach response or the sub-processor DPA chain.
Reasoning: Storing special-category data without a breach plan or signed DPAs is a direct compliance gap that export+delete does not cover; the 72-hour notification obligation cannot be met ad hoc.
Severity: Medium
Proposed fix: Execute DPAs with all sub-processors; write a breach-notification + incident-response runbook with the GDPR 72-hour timeline; document data residency.

---

## Summary

- 12 findings reviewed: 9 CONFIRM, 2 DOWNGRADE (L6-1 → Medium; L6-7 → High), 0 UPGRADE, 0 REJECT.
- L6-6 (Critical) confirmed with scope verified: the consult-professional nudge is genuinely absent from the load-increase/autoregulation path (Flow B / §3.3 banner = action+reason only) and present only on the pain→swap branch — fix is targeted, not alarmist.
- L6-7 downgraded: doc-gap (no disclaimer/STOP path in Spec 05, retention-framed safety copy) is real, but pain-substitution-with-disclaimer is standard practice — High, not Critical regulatory existential.
- Most important MISSED issue: L6-M1 — no age gate / minor protection (COPPA/GDPR-child) on an app that auto-prescribes loading and collects health data while recruiting a teen-heavy audience; compounds both the safety (L6-6) and privacy (L6-10) surfaces.

---

