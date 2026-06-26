# Lens L2 — Software Architecture & Engineering — Adversarial Findings

Repo: /home/user/Herculean. Reviewer mandate: break the design before it breaks the builder.

---

ID: L2-1      Location: Technical-Architecture.md#5 (Data model) vs exercise-database.md#3
Decision/claim under review: "Prisma schema is the source of truth for the data model" (CLAUDE.md), and the Architecture §5 schema lists a 12-field `Exercise` model.
Flaw: The Architecture §5 `Exercise` model and the Spec 01 §3 `Exercise` model are two materially different schemas, both presented as authoritative. Architecture's `Exercise` has NO `slug`, NO `mechanic`, `forceType`, `plane`, `unilateral`, `kineticChain`, `muscleEmphasis`, `skillRequirement`, `loadIncrement`, `romCategory`, `setupTimeSec`, `contraindications`, `jointStress`, `regressionOfId`, `progressionOfId`, `substituteIds`, `cues`, `version`, `status`. Every one of these fields is consumed by an engine: `similarity()` reads mechanic/plane/romCategory/stabilityDemand (Spec 01 §4); substitution filters on `contraindications`/`jointStress` (Spec 05 §4); weekly review reads `muscleEmphasis` for fractional volume (Spec 03 §2); progression reads `loadIncrement` (Spec 02 §3). The "source of truth" schema cannot build the product.
Reasoning/evidence: CLAUDE.md convention "Exercise DB uses `slug` (not `id`) for cross-referencing" is literally impossible against Architecture §5 — that model has no `slug` column. Spec 01 §3 fixes it but Architecture §5 is the doc engineers will run `prisma migrate` from.
Severity: Critical
Proposed fix: Replace Architecture §5 `Exercise` block with the Spec 01 §3 model verbatim and declare Spec 01 §3 the canonical `Exercise` schema. ADR to designate one file as the single Prisma source.

---

ID: L2-2      Location: Technical-Architecture.md#5 vs catalog-recommendations.md#5, feature-tracker.md#8
Decision/claim under review: Affinity scores (F-022) and the Technique catalog (F-023) are shipping features with engine modules (`engine/affinity`, `content/catalog`).
Flaw: No `Affinity` and no `Technique` Prisma model exists. The schema cannot persist per-user/per-item affinity at three granularities (item, pattern, technique-category — Spec 06 §5.2), nor the ~15-30 techniques with gating fields. Feature-tracker §8 flags both; CONFIRMED and EXTENDED below.
Reasoning/evidence: Spec 06 §5.2 requires affinity at item/pattern/category level with per-signal decay timestamps; §5.1 lists 7 distinct signals each needing storage or derivation. Spec 06 §4 `Technique` type has 14 fields. None modeled. F-022/F-023 are unbuildable as-is.
Severity: Critical
Proposed fix: Add `Technique` model (mirror Spec 06 §4 type) and `Affinity` model: `(userId, itemType[exercise|technique], itemKey[slug|patternKey|categoryKey], granularity, score, lastSignalAt, neverAgain Boolean)`. ADR for the affinity-signal source-of-truth (derived vs materialized).

---

ID: L2-3      Location: variation-substitution.md#3.2 / weekly-analysis.md#2 / exercise-database.md#7
Decision/claim under review: Rotation staleness check `weeksSinceRotation >= tierWindow` (Spec 05 §3.2); `ExerciseWeekStat.weeksSinceRotation` (Spec 03 §2); per-exercise "exposures per slug" tracking (Spec 01 §5).
Flaw: There is nowhere in the data model to store rotation state. `weeksSinceRotation`, the tier assignment ("stored on the `ProgramExercise`" per Spec 05 §2 — but `ProgramExercise` has no `tier` field), exposure counts per slug, and last-rotated week are all assumed-persistent but absent from the schema. Without persisted tier + rotation cursor, the rotation engine cannot compute staleness or enforce the stagger invariant ("no two tiers rotate same week," Spec 05 §7) across weeks.
Reasoning/evidence: `ProgramExercise` (Arch §5) has order/targetSets/repMin/repMax/targetRir/restSeconds/prescribedLoad — no `tier`, no `weeksSinceRotation`, no `lastRotatedWeek`, no `sourceExerciseSlug` lineage. Spec 05 §2 explicitly says tier is "stored on the `ProgramExercise`" — contradicted by the actual model.
Severity: High
Proposed fix: Add `tier String`, `weeksSinceRotation Int`, `rotatedFromSlug String?` to `ProgramExercise`; add an `ExerciseExposure` aggregate or derive exposures from SetLog joins. Update Spec 03's `weeksSinceRotation` to point at the real column.
ADR not needed; schema edit.

---

ID: L2-4      Location: exercise-database.md#5,7 / variation-substitution.md#6 / CLAUDE.md
Decision/claim under review: "Log every substitution/rotation the engines make with the candidate scores" (Spec 01 §7); `SubstitutionResult` output contract (Spec 05 §6); per-exercise acceptance-rate and stall-rate telemetry (Spec 01 §7); affinity's "swap-away rate" signal (Spec 06 §5.1).
Flaw: No table stores substitution/rotation decisions or their telemetry. The affinity engine's strongest implicit signal ("swap-away rate," Spec 06 §5.1) has no source data. Catalog-health telemetry (acceptance/stall rate, §7) cannot be computed. The user-facing "disliked exercises won't be re-suggested" guarantee (Spec 05 §7) has no persistence for the avoided/disliked list — `UserProfile` has `injuries[]` but no `avoidedExercises[]`, yet `findSubstituteExercise` takes `avoidedExercises` as a param (Arch §3.4).
Reasoning/evidence: Engine signature `findSubstituteExercise(params: { ..., avoidedExercises: string[] })` requires a persisted source; none in schema. Spec 06 §8 "never re-suggest" requires durable storage.
Severity: High
Proposed fix: Add `SubstitutionLog` model `(userId, programExerciseId, fromSlug, toSlug, trigger, candidateScores Json, accepted Boolean, createdAt)`. Add `avoidedExercises String[]` (or a `UserExerciseExclusion` table to carry the "never again" hard-exclude). Derive swap-away rate from this log.

---

ID: L2-5      Location: CLAUDE.md (locked decision 5) / Technical-Architecture.md#39, weekly-analysis.md#8
Decision/claim under review: "Engines are pure functions — no side effects, no DB calls inside" combined with "Sub-second engine computation, no background jobs for v1."
Flaw: Purity is achievable but the docs misrepresent the hard part. The weekly-review and analytics engines require a substantial *aggregation* layer (build `WeeklySummary` from raw SetLogs across a week, compute e1RM regression slopes per anchor, fractional per-muscle volume via `muscleEmphasis`, fatigue load Σ(sets×fatigueCost×stabilityDemand)). That aggregation is non-trivial DB-bound work that the architecture never names as a component, never assigns to a phase, and never tests. "Purity" is preserved only by pushing all the genuinely complex query/aggregation logic into an unspecified "thin wrapper" (Spec 03 §8) — which is neither thin nor specified. The hard 90%-coverage target (feature-tracker §4) applies to the pure core but the untested wrapper is where the real bugs (wrong joins, week-boundary off-by-one, fractional-volume math) will live.
Reasoning/evidence: Spec 03 §8 "DB reads/writes happen in a thin wrapper around it" — but §3 derived signals require multi-table aggregation + linear regression. That is the opposite of thin. No build-order item (Arch §9) covers the aggregation layer.
Severity: High
Proposed fix: Add an explicit `lib/aggregation/` (or `lib/repositories/`) layer to Arch §3/§9 with its own test budget; specify week-boundary semantics (timezone, week start). Pure-function claim stays but must be scoped to the engine core, not the data assembly.

---

ID: L2-6      Location: Technical-Architecture.md#59,322 vs feature-tracker.md#4, weekly-analysis.md#8
Decision/claim under review: "Sub-second engine computation, no background jobs for v1" (feature-tracker §4) vs "a 'complete week' action (or Vercel Cron nightly check)" (Arch §6, Spec 03 §8).
Flaw: Direct contradiction. "No background jobs for v1" is a locked technical objective, but weekly-review's trigger is specified as a Vercel Cron nightly job in two places. You cannot both forbid background jobs and depend on a nightly cron. Additionally, a nightly cron that "fires when a program week elapses" must scan ALL users' programs every night — an N-user fan-out on serverless with a per-invocation timeout (Vercel default 10s Hobby / 60-300s Pro), cold starts, and no batching strategy specified. At any real scale this blows the timeout.
Reasoning/evidence: feature-tracker §4 row "Sub-second engine computation | No background jobs for v1". Arch §6 and Spec 03 §8 both invoke Vercel Cron. Gap #8 ("'Complete week' trigger mechanics undefined") confirms the trigger is genuinely unspecified.
Severity: High
Proposed fix: ADR to pick ONE trigger model. Recommend user-action "complete week" as v1 (honors "no background jobs"), with cron deferred. If cron is kept, specify per-user fan-out via a queue and document timeout/cold-start handling. Reconcile feature-tracker §4 wording.

---

ID: L2-7      Location: weekly-analysis.md#8 / Technical-Architecture.md#6
Decision/claim under review: "Idempotent — re-running on the same week yields the same adjustment" (Spec 03 §8); idempotence golden test (Spec 03 §9).
Flaw: Idempotency is asserted but not enforceable. The weekly adjustment WRITES into the next `ProgramWeek`/`ProgramExercise` rows (Spec 03 §6, Arch §6). If both the user "complete week" action AND the cron fire (the trigger is ambiguous — see L2-6), or if a retry occurs after a partial write, the same adjustment applies twice (e.g., +2 sets applied twice = +4; rotation applied twice). There is no run-ledger table recording "week N review already executed," so "re-running yields the same adjustment" is true only for the pure function in isolation, NOT for the persisted effect. The pure function is idempotent; the system is not.
Reasoning/evidence: No `WeeklyReviewRun` / run-ledger entity in schema. Spec 03 §8 conflates pure-function determinism with system-level idempotency. The write target is a mutable next-week row, so double application compounds.
Severity: High
Proposed fix: Add `WeeklyReviewRun (programId, weekNumber unique, inputSummary Json, outputAdjustment Json, appliedAt)`. Guard the write transaction with an upsert keyed on (programId, weekNumber). This table also satisfies Spec 03 §8 auditability ("persist input summary + output adjustment").

---

ID: L2-8      Location: progressive-overload.md#11, weekly-analysis.md#10 / no spec
Decision/claim under review: Engine logic is deterministic and every decision carries a stored `reason` for later audit ("audit *why* the app made a call when a user complains," Arch §8; Spec 03 §8 auditability).
Flaw: No engine versioning / decision-reproducibility strategy. The progression and weekly-review constants WILL change (Spec 02 §9 makes aggressiveness/minRIR/deload-cadence configurable; Spec 03 §10 and Spec 02 §11 explicitly anticipate ML-tuning the thresholds later, F-033). A `reason` string persisted in week 3 was produced by engine vX; when a user asks "why did my plan change in week 3?" in week 20, the engine is vY with different constants and the decision is NOT reproducible. Stored `reason` text helps, but any recomputation, regression-corpus replay (Spec 02 §10), or support audit silently uses new logic. No `engineVersion` is stamped on any decision.
Reasoning/evidence: Spec 02 §10 "Regression corpus ... snapshot the decisions; any change to the engine diffs against snapshots" — this protects the dev workflow but says nothing about reproducing a *specific user's historical decision* under the engine version that produced it. No `engineVersion`/`rulesetVersion` column anywhere.
Severity: Medium
Proposed fix: Stamp `engineVersion` (and the resolved config snapshot) onto every persisted ProgressionDecision and WeeklyAdjustment. Keep historical reason strings immutable. ADR on engine-version pinning vs. config snapshotting.

---

ID: L2-9      Location: CLAUDE.md (conventions) / exercise-database.md#6
Decision/claim under review: "Exercise DB uses `slug` (not `id`) for cross-referencing — catalog can be reseeded without orphaning history"; "Never hard-delete; deprecate so historical logs stay interpretable."
Flaw: Slug stability solves orphaning but NOT the mid-program deprecation case. If an exercise is set `status: deprecated` while it is the prescribed anchor in an in-flight `ProgramExercise`, the spec never says what happens to the running program. The progression engine keeps prescribing a deprecated lift; the substitution filter (Spec 05 §4 "difficulty <= level, contraindications...") doesn't filter on `status`, so a deprecated exercise could still be returned as a swap target; coverage property (Spec 01 §6, "≥1 active option") is asserted at seed time, not at the moment of mid-program deprecation. Also: `SetLog.exerciseId` and `ProgramExercise.exerciseId` reference Exercise by `id` (Arch §5 relations), DIRECTLY CONTRADICTING the slug-based cross-referencing convention — reseeding by slug WILL orphan these FK rows because they bind to cuid `id`, not `slug`.
Reasoning/evidence: Arch §5: `ProgramExercise.exercise Exercise @relation(fields: [exerciseId], references: [id])` and `SetLog ... references: [id]`. CLAUDE.md says cross-reference by slug. The schema uses id FKs. Reseed → new `id`s → broken relations. The convention and the schema are mutually exclusive.
Severity: High
Proposed fix: Make `exerciseSlug` the FK/reference everywhere logs/programs touch Exercise, OR upsert-by-slug preserving `id`. Add `status != 'active'` to the substitution filter. Specify in-flight behavior: a mid-program deprecation triggers a substitution at next week's review, not silently. ADR.

---

ID: L2-10      Location: feature-tracker.md#8 (gap #4) / Technical-Architecture.md#5 / variation-substitution.md#4
Decision/claim under review: `UserProfile.equipment String[]` filtered against `Exercise.equipment String[]` via `e.equipment.every(item => userEquipment.includes(item))` (Arch §3.4).
Flaw: Confirmed High, not cosmetic. Two free-form `String[]` columns with no shared enum means the substitution filter is a string-equality trap: "dumbbell" vs "dumbbells", "cable" vs "cable_machine", profile-level "full_gym" (the equipment *profiles* used in coverage §6) vs item-level equipment tags ("barbell","rack"). The `.every(... includes ...)` filter silently returns ZERO candidates on any vocabulary drift → coverage fallback fires (Spec 05 §7 "keep original, flag catalog gap") for what is actually a typo, masking the bug as a content gap. The coverage requirement is defined per *equipment profile* (full_gym/dumbbells_only/home_minimal) but UserProfile stores a flat equipment list — there is no mapping from profile to the item-level tags the filter compares.
Reasoning/evidence: Gap #4 flags the mismatch. Spec 01 §6 uses profiles; Arch §3.4 filter uses item-level set membership. The two vocabularies are never reconciled. Zod is named for validation but no equipment enum is defined.
Severity: High
Proposed fix: Define a single `Equipment` enum (Zod + Prisma) and a profile→equipment-set mapping. Validate both columns against it at seed and onboarding. ADR for the equipment vocabulary.

---

ID: L2-11      Location: feature-tracker.md#8 (gap #7) / Technical-Architecture.md#5 / progressive-overload.md#3
Decision/claim under review: Loads stored as `Float` (`SetLog.weight`, `ProgramExercise.prescribedLoad`); `increment` "e.g. 5 lb upper, 10 lb lower" (Arch §3.2); `loadIncrement (lb/kg)` (Spec 01 §2.3).
Flaw: No unit system stored anywhere. `weight: Float` has no associated unit. Two users (one lb, one kg) write into the same `SetLog.weight Float` column with no discriminator. `round_to_increment()` (Spec 02 §3) snaps "to the smallest plate the user actually has" — but the user's plate inventory and unit preference are not in `UserProfile`. e1RM math, "+5 lb" reason strings, and the >7% e1RM guardrail all assume a unit that isn't recorded. A kg user gets "+5 lb" reason text and lb-sized increments.
Reasoning/evidence: Gap #7 flags it. `UserProfile` has no `unitSystem`. Reason strings in Arch §3.2 hardcode "lb". `loadIncrement` is "lb/kg" but the per-user unit is undefined.
Severity: Medium
Proposed fix: Add `unitSystem "lb"|"kg"` to UserProfile; store all weights canonically (e.g. kg) and convert at display; parameterize reason strings. Optionally add available-plate set for `round_to_increment`. Quick schema edit.

---

ID: L2-12      Location: feature-tracker.md#8 (gap #2) / Technical-Architecture.md#5 / F-026 (PWA offline)
Decision/claim under review: PWA / offline logging with sync (F-026, Phase 6); multi-device logging.
Flaw: `SetLog` and `WorkoutLog` have no client-generated idempotency key, no version/vector clock, no `updatedAt`, no device id. Offline-then-sync (F-026) or two open tabs both writing sets → either duplicate SetLog rows (no unique constraint on (workoutLogId, exerciseId, setNumber)) or last-write-wins data loss. The progression engine then reads corrupted/duplicated set arrays and prescribes off bad data. Gap #2 flags the missing conflict strategy; the schema actively prevents a clean fix because there's no dedupe key.
Reasoning/evidence: `SetLog` PK is a server cuid; `setNumber` is not unique-constrained per (workoutLog, exercise). Offline clients can't generate server cuids, so sync must invent matching logic with nothing to match on. Gap #2 confirms no conflict-resolution spec.
Severity: Medium (High if PWA pulled forward)
Proposed fix: Add a client-supplied `clientId String @unique` (idempotency key) to SetLog/WorkoutLog now, even before F-026, plus `updatedAt`. Add unique `(workoutLogId, exerciseId, setNumber)`. ADR on sync/conflict strategy before building F-026.

---

ID: L2-13      Location: progressive-overload.md#5,10 / weekly-analysis.md#2,4 / feature-tracker.md#5 (F-016/F-019)
Decision/claim under review: ">90% engine unit coverage"; golden-table tests; volume logic uses MEV/MAV/MRV bands per muscle per experience level.
Flaw: The golden tests and volume engine depend on constants that are NOWHERE defined. MEV/MAV/MRV are referenced as "conservative per-experience defaults (configurable)" (Spec 02 §5) and a `targetBand {mev,mav,mrv}` per muscle (Spec 03 §2) — but no spec provides the actual numbers, per muscle × experience level. Likewise `minRIR(phase)` has values (Spec 02 §3) but `MRV proxy`, fatigue-load threshold (Spec 02 §6 "above threshold"), decay function (Spec 06 §5.2), `w_*` scoring weights (Spec 06 §6), and the PRD §7 "golden table" itself are all referenced but not present in scope. You cannot write a golden test against an undefined expected value, so the 90% target is blocked on missing data, not missing code.
Reasoning/evidence: Spec 02 §10 "the §7 PRD progression table ... must reproduce exactly" — that table is in PRD.md (not provided here) and the MEV/MAV/MRV bands have no home at all. Spec 03 §4 "volume >= MRV proxy" with `proxy` undefined. No constants file specified in build order.
Severity: High
Proposed fix: Create a single versioned `constants/` (or `engine/config.ts`) defining MEV/MAV/MRV per muscle×experience, fatigue thresholds, scoring weights, decay params — with citations. Make it the input to golden tests. Without it, F-008/F-016/F-019 are untestable. ADR + content task.

---

ID: L2-14      Location: Technical-Architecture.md#2,7,8 / CLAUDE.md
Decision/claim under review: "Auth.js or Supabase Auth"; "PostgreSQL (Supabase or Neon)"; "row-level checks ... Supabase RLS if using Supabase"; local "SQLite or local Postgres."
Flaw: Three unresolved either/or forks at the foundation, and they are not independent — they change the architecture. (a) Supabase Auth + RLS gives DB-enforced row isolation; Auth.js + Neon gives NO RLS, so isolation must be hand-enforced in every server action (the schema has `userId` FKs but no documented enforcement pattern). The security model literally differs by which fork you pick, yet F-012's acceptance criterion ("users only access their own data") has no specified mechanism. (b) "SQLite locally, Postgres in prod" breaks `String[]` and `Json` columns — SQLite has neither native array nor jsonb; `muscleEmphasis Json`, `jointStress Json`, and every `String[]` (equipment, muscles, injuries) won't behave the same, so local tests can pass while prod differs. Build order step 1 ("Schema + migrations") cannot start until this is resolved.
Reasoning/evidence: Arch §8 "Local | SQLite or local Postgres." Prisma's SQLite connector does not support scalar lists (`String[]`) — it's a documented limitation. The entire Exercise model leans on `String[]`/`Json`. RLS-vs-app-layer isolation is unspecified (F-012 has no mechanism).
Severity: High
Proposed fix: ADR to lock Auth + DB now (recommend committing to one stack). Mandate local = Postgres (Docker), drop SQLite — `String[]`/`Json` make SQLite untenable. Specify the row-isolation mechanism (RLS policy set OR a mandatory `where: { userId }` repository guard) as a testable convention.

---

ID: L2-15      Location: weekly-analysis.md#3,4 / Technical-Architecture.md#39
Decision/claim under review: Weekly review reads "aggregate adherence + performance trend + average RIR + pain" and computes e1RM slope via linear regression "across anchors" (Spec 03 §3) — all inside a "pure function."
Flaw: Purity leaks at the trend computation. `performanceTrend` (improving/flat/declining) is the sign of an aggregate e1RM regression "across anchors" — but which anchors, over what lookback window, with how many prior weeks, is data the single-week `WeeklySummary` does not contain. The pure function `weeklyAdjustment(summary)` is given one week; the trend it depends on requires multi-week history. So either the summary must be pre-fattened with cross-week regression results (pushing real logic into the unspecified wrapper, see L2-5), or the function secretly needs more than its declared input. The interface as specified (`weeklyAdjustment(userWeek)` in Arch §3.3, one week) cannot produce `performanceTrend` which is inherently multi-week.
Reasoning/evidence: Arch §3.3 `weeklyAdjustment(userWeek)` takes a single week but branches on `userWeek.performanceTrend` (a multi-week derivative) and `weeklyAnalysis.md §3` defines trend as "sign of aggregate e1RM slope across anchors" — a regression over multiple exposures/weeks. The input contract is under-specified for its own logic.
Severity: Medium
Proposed fix: Either widen the input contract to `weeklyAdjustment(summary, history: WeekTrend[])` and keep it pure, or define precisely what pre-computed trend fields the wrapper injects (and test them separately). Document the lookback window. Reconcile Arch §3.3's single-arg signature with Spec 03's multi-week dependencies.

---
