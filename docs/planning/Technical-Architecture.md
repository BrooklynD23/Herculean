# Technical Architecture — "Overload"

**Status:** Draft v1
**Scope:** MVP through Phase 5
**Companion to:** [PRD](PRD.md), [Business Case](Business-Case.md), [UI/UX Spec](UIUX-Spec.md)

---

## 1. Architectural overview

Overload is a **monolithic full-stack Next.js application** for v1. A monolith is the right call for a solo builder: one deploy target, one codebase, shared types end-to-end, and no premature microservice overhead. The "adaptive" logic is a set of pure, well-tested service functions — not a separate system — so it stays cheap to run and trivial to reason about.

```
┌─────────────────────────────────────────────────────────────┐
│                        Client (Browser)                       │
│   Next.js App Router · React · Tailwind · Recharts            │
│   Onboarding · Dashboard · Workout Logger · Progress · Editor │
└───────────────┬─────────────────────────────────────────────┘
                │  (server actions / API routes)
┌───────────────▼─────────────────────────────────────────────┐
│                   Next.js Server (Vercel)                     │
│  ┌────────────┐  ┌─────────────────┐  ┌──────────────────┐  │
│  │ Auth layer │  │  Domain services │  │  Persistence     │  │
│  │ (Auth.js / │  │  • plan generator│  │  Prisma ORM      │  │
│  │  Supabase) │  │  • progression   │  │                  │  │
│  │            │  │  • substitution  │  │                  │  │
│  │            │  │  • weekly review │  │                  │  │
│  │            │  │  • analytics     │  │                  │  │
│  └────────────┘  └─────────────────┘  └────────┬─────────┘  │
└────────────────────────────────────────────────┼────────────┘
                                                  │
                          ┌───────────────────────▼───────────┐
                          │  PostgreSQL (Supabase / Neon)      │
                          │  users, profiles, exercises,       │
                          │  programs, logs, sets              │
                          └────────────────────────────────────┘
```

**Key principle:** the progression/variation/review engines are **pure functions** — given performance data in, they return a prescription decision out. No side effects, no DB calls inside them. This makes them unit-testable in isolation and is the single most important architectural decision in the app.

---

## 2. Tech stack & rationale

| Layer | Choice | Why |
|---|---|---|
| Frontend framework | **Next.js (App Router)** | One framework for UI + backend; server components reduce client JS; great DX |
| Language | **TypeScript** end-to-end | Shared domain types between engine, DB, and UI; the rule logic *needs* strong typing |
| Styling | **Tailwind CSS** | Fast iteration, consistent design tokens, mobile-first |
| Backend | **Next.js server actions + route handlers** | No separate API server to deploy in v1 |
| ORM | **Prisma** | Type-safe schema, painless migrations as the model evolves |
| Database | **PostgreSQL** (Supabase or Neon) | Relational data (programs → weeks → workouts → exercises → sets) maps perfectly to SQL |
| Auth | **Auth.js** or **Supabase Auth** | Email + OAuth; pick Supabase if you also want its Postgres + storage |
| Charts | **Recharts** | Strength trends, volume, adherence with minimal code |
| Hosting | **Vercel** (app) + **Supabase/Neon** (DB) | Zero-config Next.js deploys; serverless scales to zero for a solo budget |
| Validation | **Zod** | Validate onboarding input and API payloads; infer TS types from schemas |
| Testing | **Vitest** (engine units) + **Playwright** (critical flows) | The engines must have tight unit coverage |

**Stack tradeoffs worth knowing:** serverless functions on Vercel are stateless and have execution time limits — fine here because every engine call is fast and synchronous. If background jobs are ever needed (e.g. nightly plateau scans, email nudges), add a scheduled function (Vercel Cron) or Supabase Edge Function rather than a long-running server.

---

## 3. Domain services (the engine layer)

All live under `/lib/engine/` as pure TypeScript modules.

### 3.1 Plan generator — `generateProgram(profile): Program`
Rule-based, not ML. Pipeline:
1. **Pick split** from days/week + experience (full-body → upper/lower → PPL → specialization).
2. **Allocate movement patterns** to days, weighting user's priority muscles.
3. **Select anchor exercises** per pattern from the DB filtered by equipment + injuries.
4. **Assign sets/reps/RIR/rest** from the experience ruleset and current phase.
5. **Stamp the phase map** across the chosen timeframe (accumulation/overload/deload/intensification).

### 3.2 Progression engine — `calculateNextProgression(params): ProgressionDecision`
Double progression. Deterministic. Returns next load, rep range, set count, an `action`, and a human-readable `reason`.

```ts
type SetPerformance = { reps: number; weight: number; rir: number; completed: boolean };

type ProgressionDecision = {
  nextWeight: number;
  nextRepMin: number;
  nextRepMax: number;
  nextSets: number;
  action: "increase_weight" | "keep_weight" | "reduce_weight" | "reduce_volume" | "swap_exercise";
  reason: string;
};

function calculateNextProgression(params: {
  sets: SetPerformance[];
  currentWeight: number;
  repMin: number;
  repMax: number;
  targetSets: number;
  increment: number;       // e.g. 5 lb upper, 10 lb lower
  painReported: boolean;
}): ProgressionDecision {
  const { sets, currentWeight, repMin, repMax, targetSets, increment, painReported } = params;

  if (painReported) {
    return { nextWeight: currentWeight, nextRepMin: repMin, nextRepMax: repMax,
      nextSets: targetSets, action: "swap_exercise",
      reason: "Pain was reported, so this movement should be replaced with a similar pattern." };
  }

  const allSetsHitTopRange = sets.every(s => s.reps >= repMax && s.completed && s.rir >= 1);
  const belowRangeCount = sets.filter(s => s.reps < repMin).length;

  if (allSetsHitTopRange) {
    return { nextWeight: currentWeight + increment, nextRepMin: repMin, nextRepMax: repMax,
      nextSets: targetSets, action: "increase_weight",
      reason: "All sets reached the top of the rep range with acceptable effort." };
  }

  if (belowRangeCount >= Math.ceil(targetSets / 2)) {
    return { nextWeight: currentWeight * 0.95, nextRepMin: repMin, nextRepMax: repMax,
      nextSets: targetSets, action: "reduce_weight",
      reason: "Too many sets fell below the target rep range." };
  }

  return { nextWeight: currentWeight, nextRepMin: repMin, nextRepMax: repMax,
    nextSets: targetSets, action: "keep_weight",
    reason: "Performance is progressing but has not reached the load-increase threshold yet." };
}
```

### 3.3 Weekly review — `weeklyAdjustment(userWeek): Action`
Operates at the week level, not the set level. Reads aggregate adherence + performance trend + average RIR + pain.

```ts
function weeklyAdjustment(userWeek) {
  if (userWeek.adherence < 0.6)                                      return "reduce_volume";
  if (userWeek.performanceTrend === "improving")                     return "progress_normally";
  if (userWeek.performanceTrend === "flat" && userWeek.avgRIR >= 3)  return "increase_intensity";
  if (userWeek.performanceTrend === "flat" && userWeek.avgRIR <= 1)  return "hold_or_reduce_volume";
  if (userWeek.performanceTrend === "declining")                     return "deload_or_reduce_fatigue";
  if (userWeek.painReported)                                         return "swap_exercise";
}
```

### 3.4 Substitution engine — `findSubstituteExercise(params): Exercise`
Filters the DB by **same movement pattern**, available equipment, not-avoided, difficulty ≤ user level, then sorts by lowest fatigue cost.

```ts
function findSubstituteExercise(params: {
  originalExercise: Exercise; availableExercises: Exercise[];
  userEquipment: string[]; avoidedExercises: string[]; experienceLevel: string;
}) {
  return params.availableExercises
    .filter(e => e.id !== params.originalExercise.id)
    .filter(e => e.movementPattern === params.originalExercise.movementPattern)
    .filter(e => e.equipment.every(item => params.userEquipment.includes(item)))
    .filter(e => !params.avoidedExercises.includes(e.name))
    .filter(e => rank(e.difficulty) <= rank(params.experienceLevel))
    .sort((a, b) => a.fatigueCost - b.fatigueCost)[0];
}
```
Triggered by: pain reported, equipment unavailable, user dislike, stall for 3+ exposures, movement too advanced, equipment changed.

### 3.5 Analytics — `computeAnalytics(logs): AnalyticsBundle`
Derives estimated 1RM (Epley/Brzycki from reps×load), volume per muscle (sets × reps × load mapped through `primaryMuscles`), sets/week per muscle, adherence %, and reps-at-fixed-load trends for plateau detection.

---

## 4. Exercise database design

Every exercise carries metadata so rotation and substitution are **principled, not random**.

```ts
type Exercise = {
  id: string;
  name: string;
  primaryMuscles: string[];
  secondaryMuscles: string[];
  movementPattern:
    | "horizontal_push" | "vertical_push" | "horizontal_pull" | "vertical_pull"
    | "squat" | "hinge" | "lunge" | "knee_flexion"
    | "elbow_flexion" | "elbow_extension" | "calf_raise"
    | "core_flexion" | "core_anti_rotation";
  equipment: string[];
  difficulty: "beginner" | "intermediate" | "advanced";
  fatigueCost: 1 | 2 | 3 | 4 | 5;
  stabilityDemand: 1 | 2 | 3 | 4 | 5;
  progressionType: "load" | "reps" | "time" | "tempo";
  substitutes: string[];
};
```

**Rotation tiers** (don't rotate everything every week — that kills measurability):
- **Anchors** (main lifts): hold 4–8 weeks for measurable progress. Squat/leg-press, deadlift/RDL/hip-thrust, bench/DB-press, pull-up/pulldown, row.
- **Secondary:** rotate every 4–6 weeks. Incline DB press, Bulgarian split squat, seated cable row, hamstring curl, lateral raise.
- **Accessories:** rotate every 2–4 weeks if stale. Cable curls, pushdowns, rear-delt flyes, calf raises, ab work.

**Seeding:** ship a curated JSON seed covering every movement pattern × {full gym, dumbbells only, home minimal}. This is a launch blocker — substitutions are only as good as the catalog.

---

## 5. Data model (Prisma)

```prisma
model User {
  id          String   @id @default(cuid())
  email       String   @unique
  createdAt   DateTime @default(now())
  profile     UserProfile?
  programs    Program[]
  workoutLogs WorkoutLog[]
}

model UserProfile {
  id              String   @id @default(cuid())
  userId          String   @unique
  goal            String
  experienceLevel String
  daysPerWeek     Int
  sessionLength   Int
  equipment       String[]
  injuries        String[]
  priorityMuscles String[]
  user            User     @relation(fields: [userId], references: [id])
}

model Exercise {
  id               String  @id @default(cuid())
  name             String
  primaryMuscles   String[]
  secondaryMuscles String[]
  movementPattern  String
  equipment        String[]
  difficulty       String
  fatigueCost      Int
  stabilityDemand  Int
  progressionType  String
}

model Program {
  id        String        @id @default(cuid())
  userId    String
  goal      String
  startDate DateTime
  endDate   DateTime
  weeks     ProgramWeek[]
  user      User          @relation(fields: [userId], references: [id])
}

model ProgramWeek {
  id         String           @id @default(cuid())
  programId  String
  weekNumber Int
  phase      String
  workouts   ProgramWorkout[]
  program    Program          @relation(fields: [programId], references: [id])
}

model ProgramWorkout {
  id        String            @id @default(cuid())
  weekId    String
  dayNumber Int
  title     String
  exercises ProgramExercise[]
  week      ProgramWeek       @relation(fields: [weekId], references: [id])
}

model ProgramExercise {
  id             String  @id @default(cuid())
  workoutId      String
  exerciseId     String
  order          Int
  targetSets     Int
  repMin         Int
  repMax         Int
  targetRir      Int
  restSeconds    Int
  prescribedLoad Float?
  workout        ProgramWorkout @relation(fields: [workoutId], references: [id])
  exercise       Exercise       @relation(fields: [exerciseId], references: [id])
}

model WorkoutLog {
  id                  String   @id @default(cuid())
  userId              String
  programWorkoutId    String?
  date                DateTime @default(now())
  durationMinutes     Int?
  perceivedDifficulty Int?
  notes               String?
  sets                SetLog[]
  user                User     @relation(fields: [userId], references: [id])
}

model SetLog {
  id           String   @id @default(cuid())
  workoutLogId String
  exerciseId   String
  setNumber    Int
  targetReps   Int?
  actualReps   Int
  weight       Float?
  rir          Int?
  completed    Boolean
  painReported Boolean  @default(false)
  workoutLog   WorkoutLog @relation(fields: [workoutLogId], references: [id])
  exercise     Exercise   @relation(fields: [exerciseId], references: [id])
}

// Future (Phase 6): leave room for nutrition without committing to it now
// model NutritionTarget { id, userId, calories, proteinG, carbsG, fatsG, date }
```

---

## 6. Request lifecycle examples

**Logging a set → next prescription**
1. User taps "complete set" on the Workout page → server action writes a `SetLog`.
2. On finishing the exercise, the client calls `calculateNextProgression()` with that exercise's set array.
3. The returned `ProgressionDecision` is stored against the *next* `ProgramExercise` (prescribedLoad/repMin/repMax) and its `reason` is shown to the user immediately.

**End of week → review**
1. A "complete week" action (or Vercel Cron nightly check) aggregates the week's logs.
2. `weeklyAdjustment()` returns an action; the generator applies it to next week (volume change, intensity bump, deload insertion, or swap).
3. Changes are written to the upcoming `ProgramWeek`/`ProgramExercise` rows with reasons attached.

---

## 7. Security, privacy, compliance

- **Auth** on every server action; row-level checks so users only touch their own programs/logs (Supabase RLS if using Supabase).
- **Input validation** with Zod at every boundary; never trust onboarding payloads.
- **PII** is minimal (email + training data). Provide export + delete (GDPR-friendly, cheap to implement early).
- **Health disclaimer:** the app gives training suggestions, not medical advice. Pain flags trigger substitution and a "consider a professional" note — never a diagnosis.

---

## 8. Environments & ops

| Environment | Purpose |
|---|---|
| Local | SQLite or local Postgres via Docker; seeded exercise DB |
| Preview | Vercel preview deploys per PR + a branch DB (Neon branching is handy here) |
| Production | Vercel + managed Postgres; daily automated backups |

**Observability (lightweight):** Vercel Analytics + a logging wrapper around engine decisions so you can audit *why* the app made a call when a user complains. Add Sentry for error tracking once you have users.

---

## 9. Build order (engineering)

1. Schema + Prisma migrations + seed exercise DB.
2. Auth + onboarding form (Zod-validated) → persists `UserProfile`.
3. `generateProgram()` + program display (read-only). **← Phase 1 done**
4. Workout logger + `SetLog` writes + previous-performance display. **← Phase 2**
5. `calculateNextProgression()` wired into logging + deload detection. **← Phase 3**
6. `findSubstituteExercise()` + rotation rules + `weeklyAdjustment()`. **← Phase 4**
7. `computeAnalytics()` + Recharts dashboards. **← Phase 5**

Unit-test the engine modules (3.2–3.5) *before* wiring UI. They are the product.

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **Data model completion** — the §5 schema is extended to store what the engines actually read/produce:
  the canonical `Exercise` (from `specs/exercise-database.md` §3, incl. `slug` + all engine fields),
  plus new `Technique`, `Affinity`, `UserExerciseExclusion`, `SubstitutionLog`, `WeeklyReviewRun`
  models; `ProgramExercise` gains `tier`/`weeksSinceRotation`/`rotatedFromSlug`/`candidateNextWeight`;
  `UserProfile` gains `unitSystem`; persisted decisions gain `engineVersion`; `SetLog`/`WorkoutLog` gain
  `clientId` (idempotency key) + `updatedAt` + a unique `(workoutLogId, exerciseId, setNumber)`.
  Exercise is referenced by `slug` (or upsert-by-slug preserving `id`). See **ADR-004**.
  [L2-1, L2-2, L2-3, L2-4, L2-7, L2-8, L2-9, L2-11, L2-12]
- **Stack lock & isolation** — Auth/DB forks are resolved before build-order step 1; local = Postgres
  (not SQLite, which lacks `String[]`/`Json`); row isolation is a tested convention (RLS or a mandatory
  `assertOwns…(userId,id)` repository guard), with `userId` denormalized onto nested program rows to
  prevent IDOR on `programExerciseId`. See **ADR-005**. [L2-14, L2-M4]
- **Trigger & idempotency** — weekly review is user-triggered for v1 ("no background jobs"); a
  `WeeklyReviewRun` ledger makes the durable write idempotent. See **ADR-003**. [L2-6, L2-7]
- **Ops gaps added:** env-var inventory + `.env.example` (service-role keys server-only); pooled
  connection URL + `directUrl` for migrations + `globalThis` Prisma singleton; a decision-log sink +
  Sentry from first engine deploy + PII/health-data scrubbing in logs; rate limiting on auth + mutation
  endpoints. [L2-M1, L2-M2, L2-M6, L2-M5]
- **Safety/privacy** — §7's "minimal PII" is corrected to "health-adjacent / special-category"; ToS,
  Privacy Policy, lawful basis, retention, export format, deletion propagation, age gate, sub-processor
  DPAs and a breach runbook are specified as launch blockers. See **ADR-008**. [L6-10, L6-M6]
- **Engine constants** — a cited `engine-constants` spec / `lib/engine/config.ts` centralizes
  MEV/MAV/MRV, thresholds, weights, decay params (input to golden tests). See **ADR-007**. [L2-13]
