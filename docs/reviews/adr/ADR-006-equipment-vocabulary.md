# ADR-006: Single equipment vocabulary & profile mapping

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L2-10, L4-4 (High)
**Affects:** `docs/planning/Technical-Architecture.md`, `docs/specs/exercise-database.md`, onboarding (F-001)

## Context

`UserProfile.equipment` is a free-form `String[]` (from onboarding) and is filtered against
`Exercise.equipment String[]` via `e.equipment.every(item => userEquipment.includes(item))` (Arch §3.4).
With no shared enum, any vocabulary drift ("dumbbell" vs "dumbbells", "cable" vs "cable_machine") makes
the filter silently return zero candidates, which trips the coverage fallback (Spec 05 §7 "flag a
catalog gap") for what is actually a typo — masking a bug as missing content. Separately, the coverage
requirement is defined per *equipment profile* (`full_gym` / `dumbbells_only` / `home_minimal`, Spec 01
§6) but the profile is never mapped to the item-level tags the filter compares. This is the join key
for onboarding (F-001) → plan generation (F-003) → exercise DB (F-002); a mismatch breaks F-003 and the
F-002 coverage gate. It is MVP-blocking, not the flat "later" gap the tracker labels it.

## Decision

Define a single canonical `Equipment` enum (shared by Zod onboarding schema, the exercise seed, and the
generator) **and** an explicit `EquipmentProfile → Set<Equipment>` mapping. Validate both `UserProfile.
equipment` and `Exercise.equipment` against the enum at seed time and onboarding. Resolve this **before**
F-001/F-002/F-003 start (promote to a Sprint-0/1 blocker).

## Consequences

- The substitution filter becomes deterministic and its "no candidates" result genuinely means a
  content gap, not a vocabulary mismatch.
- Requires a migration if any free-form equipment strings already exist; trivial pre-code.
