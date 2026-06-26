# Sub-Spec 01 — Exercise Database & Tagging System

**Component:** `lib/engine/exercise-db` + `Exercise` data model + admin/curation tooling
**Derived from:** Architecture §4 (Exercise DB), §3.4 (Substitution)
**Purpose:** Be the single source of truth that makes every downstream decision — generation, substitution, rotation, and **weekly exercise improvement** — principled rather than random. The quality of this database is the real moat; the algorithms are commodity, the curated tags are not.

---

## 1. Design goals

1. **Rich enough tags** that the weekly-analysis engine can reason about *why* an exercise is or isn't working for a user (fatigue, stability, stimulus, skill).
2. **Stable identifiers** so progression can track a lift across weeks even as accessories rotate around it.
3. **Queryable** by every dimension the engines need: movement pattern, muscle emphasis, equipment, fatigue, injury contraindication.
4. **Governed** — versioned, validated, and curated, because a bad tag silently corrupts every plan built on it.

---

## 2. Tag taxonomy (the heart of this spec)

The v1 `Exercise` type is the floor. This spec extends it. Tags fall into four buckets:

### 2.1 Classification tags (what the movement *is*)
| Tag | Type | Drives |
|---|---|---|
| `movementPattern` | enum (14 patterns) | substitution, split balance |
| `mechanic` | `compound` \| `isolation` | exercise ordering (compounds first) |
| `forceType` | `push` \| `pull` \| `static` | push/pull balance checks |
| `plane` | `sagittal` \| `frontal` \| `transverse` | variety scoring, balance |
| `unilateral` | boolean | imbalance correction, fatigue accounting |
| `kineticChain` | `open` \| `closed` | rehab-friendly substitution |

### 2.2 Muscle tags (what it *trains*, and how much)
Move beyond flat `primaryMuscles[]`. Use **weighted emphasis** so volume math is accurate:
```ts
muscleEmphasis: {
  chest: 1.0,        // prime mover, full credit
  front_delts: 0.5,  // significant secondary
  triceps: 0.3       // minor secondary
}
```
This lets the analysis engine compute *fractional* volume per muscle instead of crediting every secondary muscle a full set.

### 2.3 Programming tags (how it *behaves* in a plan)
| Tag | Type | Drives |
|---|---|---|
| `difficulty` | beginner \| intermediate \| advanced | gating by user level |
| `fatigueCost` | 1–5 | weekly fatigue budgeting, deload decisions |
| `stabilityDemand` | 1–5 | swap targeting when a lifter is fatigued/injured |
| `skillRequirement` | 1–5 | beginner filtering, stall-vs-skill disambiguation |
| `progressionType` | load \| reps \| time \| tempo | which progression rule applies |
| `loadIncrement` | smallest sensible jump (lb/kg) | progression step size |
| `romCategory` | short \| medium \| long | stimulus variety |
| `setupTimeSec` | int | session-length fit |

### 2.4 Safety / contraindication tags
| Tag | Type | Drives |
|---|---|---|
| `contraindications` | string[] (injury codes) | exclude on injury flag, e.g. `["lumbar_flexion","overhead"]` |
| `jointStress` | `{ shoulder: 1-5, knee: 1-5, lumbar: 1-5, elbow: 1-5 }` | pain-aware substitution |
| `regressionOf` / `progressionOf` | exercise id | safe up/down-scaling chains |

---

## 3. Extended schema

```prisma
model Exercise {
  id               String   @id @default(cuid())
  slug             String   @unique          // stable human-readable key, e.g. "barbell-bench-press"
  name             String
  // classification
  movementPattern  String
  mechanic         String                    // compound | isolation
  forceType        String
  plane            String
  unilateral       Boolean  @default(false)
  kineticChain     String
  // muscles (weighted)
  muscleEmphasis   Json                       // { muscle: weight }
  primaryMuscles   String[]                    // denormalized for fast filtering
  secondaryMuscles String[]
  // programming
  equipment        String[]
  difficulty       String
  fatigueCost      Int
  stabilityDemand  Int
  skillRequirement Int
  progressionType  String
  loadIncrement    Float?
  romCategory      String?
  setupTimeSec     Int?
  // safety
  contraindications String[]
  jointStress       Json                       // { shoulder, knee, lumbar, elbow }
  regressionOfId    String?
  progressionOfId   String?
  // graph + governance
  substituteIds     String[]                   // curated hand-picked swaps (overrides computed)
  cues              String[]                    // 2-4 coaching cues shown in UI
  version           Int      @default(1)
  status            String   @default("active")// active | deprecated | draft
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
}
```

`slug` (not `id`) is what generation/progression reference internally, so the catalog can be reseeded without orphaning user history.

---

## 4. Substitute resolution (computed + curated)

Two layers:
1. **Curated `substituteIds`** — hand-picked, highest trust, used first.
2. **Computed similarity score** — fallback and discovery. Score each candidate against the original:

```ts
function similarity(a: Exercise, b: Exercise): number {
  let s = 0;
  if (a.movementPattern === b.movementPattern) s += 0.40;   // must-have, dominates
  s += 0.20 * muscleOverlap(a.muscleEmphasis, b.muscleEmphasis); // cosine on emphasis vectors
  if (a.mechanic === b.mechanic) s += 0.10;
  s += 0.10 * (1 - normDiff(a.stabilityDemand, b.stabilityDemand));
  s += 0.10 * (1 - normDiff(a.fatigueCost, b.fatigueCost));
  if (a.plane === b.plane) s += 0.05;
  if (a.romCategory === b.romCategory) s += 0.05;
  return s; // 0..1
}
```
Candidates are pre-filtered by equipment availability, injury contraindications, and difficulty ≤ user level *before* scoring. This is the function the substitution engine and weekly-improvement engine both call.

---

## 5. How tags drive weekly exercise improvement

This is the connective tissue to Sub-Spec 03. Each week the analysis engine asks four questions, all answered by tags:

1. **Is a muscle under/over-served?** Sum `muscleEmphasis` × completed sets per muscle → compare to that muscle's target volume band. Tags make the volume math fractional and honest.
2. **Is fatigue accumulating faster than stimulus?** Weight session fatigue by `fatigueCost` × `stabilityDemand`; if the user's performance trend is flat/declining while fatigue load is high, prefer lower-`fatigueCost` substitutes of the same pattern.
3. **Is a stall skill-related or capacity-related?** High `skillRequirement` + early program weeks → likely skill; hold and coach. Low skill + flat e1RM → real plateau; rotate or deload.
4. **Is variety stale?** Track exposures per `slug`; when a secondary/accessory crosses its rotation window (Sub-Spec 05), pick a same-pattern swap that maximizes novelty (`plane`/`romCategory` differs) while preserving measurability.

The engines never "pick a random new exercise." Every change is a tag-justified move, and the justification is surfaced to the user as the reason string.

---

## 6. Seeding & curation governance

- **Seed format:** a versioned `exercises.seed.json` checked into the repo; migrations load/upsert by `slug`.
- **Coverage requirement (launch blocker):** every `movementPattern` must have ≥3 entries across each equipment profile (`full_gym`, `dumbbells_only`, `home_minimal`). Without this, substitution degrades to "no option found."
- **Validation gate (CI):** a script asserts — every exercise has a valid pattern, `muscleEmphasis` weights sum sanely, `loadIncrement` present for `progressionType: load`, contraindication codes are from the known vocabulary, and every `substituteId`/`regressionOfId` resolves. Fail the build on violation.
- **Versioning:** bump `version` and never hard-delete; set `status: deprecated` so historical logs stay interpretable.
- **Admin tooling (lightweight):** an internal-only CRUD page (or a typed seed-editing workflow) to add/edit exercises with the validation gate inline. Not user-facing.

---

## 7. Data quality & telemetry

- Log every substitution/rotation the engines make with the candidate scores — so you can audit and tune the similarity weights against real outcomes.
- Track per-exercise **acceptance rate** (did the user keep the suggested swap?) and **stall rate** (how often progression stalls on this lift). These become curation signals: a lift with high stall + low acceptance is a tagging or selection problem.
- Surface a quarterly "catalog health" report: coverage gaps, never-selected exercises, frequently-swapped-away exercises.

---

## 8. Testing

- **Schema/seed validation** (CI, above).
- **Unit tests** for `similarity()` and the candidate filter: known pairs must rank as expected (e.g. barbell bench → DB bench scores higher than → push-up for an intermediate with a full gym).
- **Property test:** for any active exercise + any equipment profile, the filter must return ≥1 valid substitute (guards the coverage requirement at runtime).

---

## 9. Out of scope (this component)
- Exercise demonstration video production (link out or static cues in v1).
- User-generated exercises (Phase 6; would need its own moderation + tagging flow).

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **`similarity()` is renormalized for the post-filter path.** Because candidates are pre-filtered to
  `same movementPattern`, the 0.40 movementPattern term is constant and contributes zero ranking power;
  the remaining six weights are renormalized to sum to 1.0 for same-pattern ranking (or a documented
  same-pattern variant is provided). [L3-13]
- **`muscleOverlap` cosine is guarded:** zero/empty emphasis vectors return 0 overlap (not NaN), and a
  magnitude-aware metric (e.g. weighted Jaccard / 1−normalized-L1) is used so a half-emphasis subset
  does not score as identical to a full-emphasis match. [L3-M4]
- **This spec's extended `Exercise` is the canonical schema**; `Technical-Architecture.md` §5 is updated
  to point at it (it previously lacked `slug` and ~18 engine-consumed fields). See **ADR-004**. [L2-1]
- **Equipment vocabulary** — `Exercise.equipment` and `UserProfile.equipment` validate against one shared
  `Equipment` enum, with an explicit `EquipmentProfile → Set<Equipment>` mapping. See **ADR-006**. [L2-10]
- **Volume currency / MEV-MAV-MRV** — moved to the cited constants spec with a unified currency
  (hard sets recommended); a starter per-muscle × per-experience landmark table is provided there as a
  placeholder pending credentialed S&C sign-off. See **ADR-007**, **ADR-008**. [L1-1, L1-5]
- **Seed/migration** — seeding is upsert-by-`slug`, environment-gated; runtime catalog reads default to
  `where: { status: 'active' }` so `draft` variants never leak. [L2-M3]
