# ADR-005: Lock the auth/DB stack and the data-isolation mechanism

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L2-14, L2-M4 (High), L2-M1, L2-M2 (Medium)
**Affects:** `docs/planning/Technical-Architecture.md` §2/§7/§8

## Context

The architecture leaves three coupled forks open: Auth.js **or** Supabase Auth; Postgres on Supabase
**or** Neon; local **SQLite or Postgres**. These aren't independent — Supabase Auth + RLS gives
DB-enforced row isolation, while Auth.js + Neon requires hand-enforced `where: { userId }` in every
server action, yet F-012's "users only access their own data" names no mechanism. Worse, the nested
program rows (`ProgramWeek/Workout/Exercise`) reach the user only transitively, so a mutation on
`programExerciseId` (the weekly write target) is an IDOR risk with no documented guard (L2-M4). And
"SQLite locally, Postgres in prod" cannot work: Prisma's SQLite connector has no scalar lists
(`String[]`) or `jsonb`, which the entire `Exercise`/`UserProfile` model relies on (L2-14). Secrets/env
management and Prisma-on-serverless connection pooling are also unaddressed (L2-M1, L2-M2).

## Decision

1. **Commit to one stack now** (recommend a single decision before build-order step 1). Whichever is
   chosen, **mandate local = Postgres (Docker)** — drop SQLite outright.
2. **Specify the isolation mechanism as a testable convention:** either RLS policies (if Supabase) or a
   mandatory repository guard `assertOwns…(userId, id)` on every program/log mutation (if Auth.js).
   Denormalize `userId` onto child program rows so the guard/RLS predicate is cheap.
3. **Connection pooling:** mandate a pooled runtime URL (Neon pooled / Supabase pooler) + `directUrl`
   for migrations + a `globalThis` Prisma singleton.
4. **Secrets:** add an env-var inventory + checked-in `.env.example`; service-role keys are server-only.

## Consequences

- Build-order step 1 ("Schema + migrations") can begin. F-012 gains an enforceable, tested mechanism.
- Picking Supabase simplifies isolation (RLS) at the cost of vendor lock-in; Auth.js + Neon is more
  portable but pushes isolation into app-layer discipline that must be linted/tested.
