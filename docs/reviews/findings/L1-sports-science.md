# Lens L1 — Sports-Science / Domain Validity — Red-Team Findings

Scope: PRD.md, progressive-overload.md, weekly-analysis.md, variation-substitution.md, catalog-recommendations.md, exercise-database.md
Reviewer stance: adversarial. Every training-science claim treated as guilty until cited.

---

ID: L1-1      Location: weekly-analysis.md#2 (MuscleWeekStat.targetBand), §3 (Volume status), progressive-overload.md#5 (Algorithm C), exercise-database.md#6 (volume band)
Decision/claim under review: MEV/MAV/MRV "target bands" `{ mev, mav, mrv }` per muscle drive every volume-adjustment decision (add 1–2 sets if `weeklySets < MAV`; reduce/deload if `weeklySets >= MRV proxy`).
Flaw: The three landmarks are referenced as load-bearing numeric thresholds in at least four places but are NEVER defined with actual numbers anywhere in the docs. progressive-overload.md §5 explicitly hand-waves them as "conservative per-experience defaults (configurable)" and exercise-database.md §6 only says weights must "sum sanely." No per-muscle, per-experience table of integer set counts exists. The entire weekly volume engine — the headline "adaptive" differentiator — is therefore unimplementable as specified: you cannot evaluate `weeklySets < MAV` against an undefined MAV.
Reasoning/evidence: Every volume branch in weekly-analysis.md §4 and progressive-overload.md §5 compares a computed `weeklySets` to mev/mav/mrv. With no source table, two engineers will hardcode different numbers and the "recommended range" shown to users is fabricated. The literature these landmarks come from (Israetel/RP, Schoenfeld dose-response work) gives *ranges per muscle* (e.g. ~10 MEV / ~20+ MRV weekly sets for many muscles) but these are population heuristics with wide individual variance and weak evidence at the MRV end — they must be pinned down AND caveated, not left blank.
Severity: Critical
Proposed fix: Add an explicit per-muscle × per-experience landmark table (integer hard-set counts) to exercise-database.md or a new appendix, cite its source, and frame it as a coarse guardrail. Until that table exists the volume engine cannot be built.

---

ID: L1-2      Location: progressive-overload.md#4 (Algorithm B, e1RM)
Decision/claim under review: `effectiveReps = reps + rir; e1RM = weight * (1 + effectiveReps/30)` — Epley adjusted for proximity to failure by literally adding RIR to reps.
Flaw: Adding RIR to reps and feeding the sum into Epley has no validation in the literature and is dimensionally a guess. Epley/Brzycki were fit to reps-to-failure data only. The premise "reps + rir = reps you could have done" assumes a perfectly linear 1:1 rep↔RIR substitution that holds across the whole rep range — it does not. RIR accuracy is poor in less-experienced lifters (the primary persona "Intermediate Ian," 1–3 yr) and degrades the further from failure you are; the spec's own minRIR table asks for RIR up to 3 (base) where the estimate is most error-prone.
Reasoning/evidence: Epley is already only reasonably accurate to ~10 reps; beyond that it inflates. Pushing effectiveReps to e.g. 12 reps + 3 RIR = 15 drives the estimate well outside the validated band. Worse, this same e1RM feeds (a) the plateau detector's slope and (b) the 7% guardrail — so a noisy, unvalidated input silently gates load increases and deloads. Averaging with Brzycki (§4) does not fix a structurally wrong input; it just blends two formulas fed the same fabricated rep count.
Severity: High
Proposed fix: Cap effectiveReps at ~10–12 before applying Epley, OR use an RIR→%1RM lookup table (e.g. an RPE/RIR load chart) instead of additive reps, and explicitly mark e1RM as a low-precision trend indicator never used as a hard gate. Cite whatever source is chosen.

---

ID: L1-3      Location: progressive-overload.md#3 (minRIR table), PRD.md#8 (periodization RIR column)
Decision/claim under review: `minRIR(phase)`: base=2, overload=1, intensification=0–1, deload=3. Load only increases when *every* set's RIR ≥ minRIR.
Flaw: The gate logic is backwards-fragile and the table contradicts the PRD. (a) Requiring RIR ≥ minRIR to *increase* load means: in intensification (minRIR 0–1) a lifter who grinds to true failure (RIR 0) on every set at top reps still gets a load increase — i.e. the engine rewards maximal fatigue with more load, the opposite of safe autoregulation. (b) "0–1" is a range, not a number; the pure function needs a scalar — undefined behavior. (c) PRD.md §8 lists base RIR as "2–3" and overload as "1–2," but the spec uses single floors 2 and 1; the deload PRD says "3–4" vs spec "3." These are inconsistent source-of-truth values.
Reasoning/evidence: Double-progression best practice gates load increase on hitting top reps with effort *in reserve* (RIR ≥ ~1–2), specifically to avoid progressing into a hole. Setting the floor to 0 in intensification removes that safety margin entirely and conflicts with the deload/fatigue logic elsewhere. The range-vs-scalar gap is an implementability blocker for a "pure function."
Severity: High
Proposed fix: Replace "0–1" with a single integer; reconcile the table against PRD §8 (pick one source of truth); reconsider whether RIR 0 should ever permit a load increase (likely require RIR ≥ 1 even in intensification). State the rationale.

---

ID: L1-4      Location: weekly-analysis.md#3 (Fatigue load), §2; exercise-database.md#2.3 (fatigueCost, stabilityDemand)
Decision/claim under review: `fatigueLoad = Σ (sets × fatigueCost × stabilityDemand)` used as a deload trigger ("adherence-adjusted fatigue load above threshold").
Flaw: This product has no physiological meaning and the operation is invalid. `fatigueCost` (1–5) and `stabilityDemand` (1–5) are ordinal hand-assigned ratings, not ratio quantities — multiplying two ordinal scales and summing the products is not a defined arithmetic on ordinal data. There are no units, no normalization, and no defined "threshold." Also it double-counts: stability demand is already a major driver of fatigue cost, so multiplying them squares an overlapping construct, over-penalizing free-weight compounds (high on both) versus machines. It ignores load, proximity to failure (RIR), and the muscle group — a real fatigue model's dominant inputs.
Reasoning/evidence: There is no established "fatigue load" metric of this form in the literature. Tonnage (sets×reps×load) and session-RPE×duration (Foster's method) are the validated session-load constructs; neither resembles sets×ordinalA×ordinalB. Because the deload trigger threshold is also undefined (see L1-1 pattern), this entire trigger is both meaningless and unimplementable.
Severity: Critical
Proposed fix: Replace with a defensible session-load metric (e.g. set-volume weighted by sRPE, or simple weekly hard-set count vs MRV) with stated units and a defined threshold, OR demote fatigueLoad to a relative within-user trend signal only (never an absolute threshold) and stop multiplying two ordinal scales. Cite the chosen model.

---

ID: L1-5      Location: progressive-overload.md#5 (Algorithm C), weekly-analysis.md#2, exercise-database.md#2.2 & §5
Decision/claim under review: `weeklySets = Σ (completedSets × muscleEmphasis[muscle])` — fractional set counting (chest 1.0, front_delts 0.5, triceps 0.3) compared directly against MEV/MAV/MRV bands.
Flaw: Volume landmarks in the literature are defined in **hard sets** (a set taken near failure counts as 1 set for each muscle worked, roughly), not in fractional emphasis credits. Comparing a fractionally-summed volume to a hard-set-defined band is a units mismatch that systematically *under*-counts secondary-muscle volume. E.g. triceps getting 0.3 per pressing set will read as far below MEV even when pressing volume is substantial, causing the engine to pile on direct triceps work and overshoot true MRV.
Reasoning/evidence: The MEV/MAV/MRV framework (the very framework this spec invokes) counts fractional/indirect volume crudely — typically full sets for direct work and roughly half-credit at most for indirect — and explicitly warns that secondary involvement is hard to quantify. A bespoke 1.0/0.5/0.3 weighting is not how the landmarks were calibrated, so the comparison is apples-to-oranges. The spec even calls this "accurate" and "honest" (exercise-database.md §2.2) — that's an unsupported precision claim.
Severity: High
Proposed fix: Either (a) define the MEV/MAV/MRV bands in the *same* fractional currency you sum (recalibrate the numbers to fractional credits), or (b) count hard sets per muscle to match the literature bands and use emphasis only as a tiebreaker. Drop the "accurate/honest" framing.

---

ID: L1-6      Location: progressive-overload.md#6 (Plateau detection)
Decision/claim under review: Plateau = over last 3 exposures, e1RM slope ≤ 0 AND reps-at-fixed-load did not increase AND avgRIR ≤ 1.
Flaw: 3 exposures is too short a window and will produce frequent false positives, especially given the noisy e1RM input (L1-2). A lifter holding load during the normal double-progression rep-accumulation phase (weeks where the model deliberately keeps weight while grinding reps up) can trivially show flat e1RM and reps-at-*fixed*-load not increasing for 3 sessions and avgRIR ≤ 1 in late overload — yet that is the system working as designed, not a plateau. The condition "reps-at-fixed-load did not increase" directly contradicts the intended double-progression behavior where reps *do* climb across the cycle; if reps are climbing the plateau won't fire, but the e1RM-slope and avgRIR conditions are redundant/conflicting with that. Also "3 exposures" for an anchor trained 1×/week = 3 weeks, far too eager to declare a stall and rotate/deload.
Reasoning/evidence: A true strength plateau is conventionally judged over a longer horizon (several weeks of genuinely stalled top-set performance after deload/technique check), not 3 sessions. Linear regression slope over n=3 noisy points is statistically meaningless (essentially driven by 2 endpoints). Combined with the e1RM noise, this risks rotating anchors the spec elsewhere insists on protecting for measurability.
Severity: High
Proposed fix: Lengthen the window (e.g. 3–4 weeks of genuinely stalled *and* deload-confirmed performance), require a minimum number of data points for the regression, and reconcile the "reps did not increase" clause with the double-progression cycle so normal mid-cycle holds don't trip it.

---

ID: L1-7      Location: progressive-overload.md#4 (7% guardrail)
Decision/claim under review: If a proposed increase implies an e1RM jump > 7% week-over-week, cap the increment and lower confidence.
Flaw: 7% is an unsourced magic number, and it is also internally inconsistent with the load model. Double progression adds a *fixed plate increment* (e.g. +5 lb on a 100 lb lift = 5% load jump but a larger e1RM jump after resetting reps to repMin). For a beginner/light-load lifter, the smallest available plate jump (e.g. +5 lb on a 40 lb dumbbell movement = 12.5%) will *routinely* exceed 7% even though it is the minimum legal increment — so the guardrail fires on the smallest possible progression and has nothing to cap it to. The guardrail assumes a continuous load space that the discrete-plate constraint (round_to_increment) contradicts.
Reasoning/evidence: There is no literature basis for "7% e1RM/week" as a ceiling. e1RM week-over-week noise from RIR mis-estimation alone (L1-2) can exceed 7% without any real strength change, so the guard will mostly catch measurement noise, not "over-eager beginners," and will block legitimate minimum-increment progress on light lifts.
Severity: Medium
Proposed fix: Replace the e1RM-% guard with a guard on *load* increment relative to current load with a floor exception for "smallest available plate," cite or remove the 7% figure, and account for the repMin reset inflating e1RM deltas.

---

ID: L1-8      Location: progressive-overload.md#3 (Algorithm A, step 5 add_rep)
Decision/claim under review: ADD REPS branch fires when `median(set.reps) within [repMin, repMax)`; precedence is increase → reduce → add_rep → hold.
Flaw: Using the **median** discards the per-set structure double progression depends on. Double progression requires *all working sets* to reach repMax before load goes up; median masks a failing last set. Example range [8,12], sets = 12,12,7: median 12, not ≥ repMax on all sets, so it falls through to add_rep "aim for +1" — but one set already collapsed to 7 (a fatigue signal). Conversely sets = 12,12,11 (the PRD's own week-3 golden case) has median 12 = repMax, which is NOT "within [repMin, repMax)" (half-open excludes repMax), so add_rep doesn't fire and it lands in HOLD — fine — but the golden table week 3 "12,12,11 → keep" only works by luck of the half-open interval, not by intent. The interval boundary and the median both make the branch behave unpredictably at the exact cases the golden tests assert.
Reasoning/evidence: The spec mandates the PRD §7 table reproduce "exactly" (testing §10). Week 3 = 12,12,11: increase fails (not all ≥12), reduce fails, add_rep needs median∈[8,12) → median is 12, excluded → hold. It happens to give "keep weight," but this is fragile coupling between a half-open interval and median, not a principled rule. Any set distribution with median exactly at repMax behaves differently than the prose ("hold load until *all* sets reach top of range") promises.
Severity: Medium
Proposed fix: Gate the increase on min(set.reps) ≥ repMax (matches "all sets"); define add_rep on the same all-sets/“not yet all at top” basis rather than median; make the interval boundaries explicit and test the exact golden-table rows for the intended *reason*, not just the action.

---

ID: L1-9      Location: variation-substitution.md#2 (rotation tiers), PRD.md (referenced throughout)
Decision/claim under review: Rotation windows: anchors hold 4–8 wk, secondaries 4–6 wk, accessories 2–4 wk.
Flaw: These windows are presented as principled tiers but have no cited basis, and they overlap incoherently (anchor 4–8 and secondary 4–6 overlap entirely on 4–6; secondary 4–6 and accessory 2–4 overlap on 4). With overlapping windows the "stagger so at most one tier turns over per week" hard rule (§2, tested as an invariant §8) is not guaranteed to be satisfiable — if anchor, secondary, and accessory windows can all land on week 4, the scheduler may be unable to stagger them. The spec asserts an invariant it never proves is constructible from the chosen windows.
Reasoning/evidence: Exercise-rotation cadence has weak direct evidence; the "every 4–6 weeks" heuristic is gym-lore, not a validated dose. That alone is a Low flag, but the un-proven stagger invariant against overlapping ranges is a real implementability gap: the test "no two tiers rotate in the same week" can be made unsatisfiable by adversarial program lengths.
Severity: Medium
Proposed fix: Either pick non-overlapping nominal cadences (e.g. anchor 8, secondary 5, accessory 3) or specify a concrete staggering algorithm and prove the invariant holds for all supported timeframes (4/8/12/16 wk). Mark the windows as heuristic, not evidence-based.

---

ID: L1-10      Location: weekly-analysis.md#4 (per-muscle tree) vs progressive-overload.md#3 (minRIR) and #5
Decision/claim under review: Weekly tree branch: "if trend flat AND avgRIR >= 3 → increase intensity (lower RIR target / +load)." Meanwhile minRIR(base)=2 means base phase target effort is already ~RIR 2.
Flaw: Contradiction between the per-session gate and the weekly gate. In the base phase the session engine will not increase load unless RIR ≥ 2 (minRIR), and the periodization table sets base RIR at 2–3. So a base-phase lifter sitting at avgRIR 3 is *on target*, yet the weekly engine reads avgRIR ≥ 3 as "effort low → push harder" and lowers the RIR target — overriding the phase prescription it is supposed to respect. The two engines disagree about whether RIR 3 in base is "correct effort" or "slacking."
Reasoning/evidence: weekly-analysis.md §4 hard-codes avgRIR ≥ 3 as a slack signal with no phase awareness, but progressive-overload.md §3 and PRD §8 make acceptable RIR phase-dependent (2–3 in base, 3–4 in deload). During base/deload an avgRIR of 3 is exactly the plan. Firing "increase_intensity" there fights the periodization model and could push base-phase or near-deload lifters harder precisely when the program wants them accumulating or recovering.
Severity: High
Proposed fix: Make the weekly intensity branch phase-aware (compare avgRIR to minRIR(phase)+margin, not a hard 3), and gate it off entirely in base and deload phases to match the periodization table.

---

ID: L1-11      Location: catalog-recommendations.md#4 (technique gating), §9 (tests)
Decision/claim under review: "Reserve high-fatigue techniques for isolation/accessory work where failure is safe — not heavy compound anchors"; "almost never in base or deload"; beginners straight-sets only.
Flaw: The gating direction is largely defensible, but two issues: (1) "where failure is safe" overstates the science — training to failure on isolation work still drives meaningful systemic and local fatigue and is not unambiguously "safe"; the claim implies failure has no recovery cost on accessories, which is false. (2) The `phaseFit` model lists only base/overload/intensification (catalog-recommendations.md §4 type) and excludes deload, but the gating prose says "almost never in deload," while §9 test says "none prescribed in deload" — "almost never" vs "none" is a contradiction the tests will fail to satisfy deterministically. Also there is no defined numeric fatigue budget that "high-fatigue technique" is measured against (ties back to the broken fatigueLoad metric, L1-4), so "high-fatigue" is undefined at gating time.
Reasoning/evidence: Failure-proximity training carries fatigue/recovery cost regardless of compound vs isolation (the difference is degree, not presence). The phaseFit enum literally cannot encode "deload" so the engine has no way to express "rarely in deload" — it's all-or-nothing, contradicting the prose. "High-fatigue" needs a threshold on `fatigueModifier` (e.g. ≥ 1.3) to be testable.
Severity: Medium
Proposed fix: Define "high-fatigue technique" by a numeric `fatigueModifier` threshold; reconcile deload to a single rule (the enum already excludes it, so prose should say "never in deload," matching the test); soften "where failure is safe" to "where failure is lower-risk."

---

ID: L1-12      Location: progressive-overload.md#7 (Autoregulation), PRD.md#7 guardrails
Decision/claim under review: Intra-session: if first working set RIR "much lower than expected" → drop load ~5%; "much higher" → +1 rep or micro-load bump.
Flaw: "Much lower/higher than expected for the prescribed load" has no defined expectation function — there is no stored mapping from prescribed load to expected first-set RIR, so "expected" is undefined and the trigger is unimplementable as written. It also silently violates the PRD's own headline guardrail "change only ONE major variable at a time": a good-day branch offers "+1 rep target OR a micro-load bump" — and a within-session load bump after the set is already prescribed conflicts with the between-session double-progression state machine (the next-session engine won't know whether the bump was a real progression or an autoreg blip, corrupting the e1RM trend and plateau detector).
Reasoning/evidence: Autoregulation by first-set RIR requires a reference RIR-at-load expectation that the data model never defines (the prescription stores target RIR per exercise, but "expected first-set RIR for this load" is a different quantity not tracked). Without it, "much lower than expected" can't be computed. The interaction with e1RM tracking (L1-2/L1-6) means autoreg load changes pollute the very trend signals that gate plateau/deload.
Severity: Medium
Proposed fix: Define the expected-RIR-at-load reference explicitly (e.g. derived from prescribed target RIR ± a tolerance), tag autoregulated sets so the trend/plateau engines can exclude or down-weight them, and ensure the good-day branch respects the one-variable guardrail.

---
