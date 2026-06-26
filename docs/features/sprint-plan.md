# Overload — Sprint Plan & Milestones

Milestones mapped to the 6-phase roadmap from the PRD. Each milestone groups features from the [Feature Tracker](feature-tracker.md) into implementable sprints.

---

## Overview

| Milestone | Phase | Sprints | Goal | Ship Gate |
|-----------|-------|---------|------|-----------|
| **Static Generator** | 1 | 1-2 | User generates and views a personalized plan | Plan displayed for all input combinations |
| **Workout Logger** | 2 | 3-4 | User logs workouts faster than a notes app | >= 2.5 workouts/week target |
| **Adaptive Core** | 3 | 5-7 | Plan adapts per-session with reasons — **TRUE MVP** | >60% view next prescription |
| **Smart Variety** | 4 | 8-10 | Exercises rotate intelligently; pain/equipment handled | Substitution coverage verified |
| **Visible Payoff** | 5 | 11-13 | User sees progress; the plan feels personalized | Week-4 retention >35% |
| **Polish & Expand** | 6+ | 14+ | Power features, nutrition, PWA | Post-MVP expansion |

---

## Milestone 1 — Static Generator (Phase 1)

**Goal:** A user can create an account, complete onboarding, and receive a generated training plan.

### Sprint 1: Foundation
| Task | Features | Details |
|------|----------|---------|
| Project scaffolding | — | Next.js App Router + TypeScript + Tailwind + Prisma + PostgreSQL |
| Prisma schema + migrations | — | User, UserProfile, Exercise, Program, ProgramWeek, ProgramWorkout, ProgramExercise |
| Auth setup | F-012 | Auth.js or Supabase Auth; email + OAuth |
| Exercise database seed | F-002 | Curated `exercises.seed.json` covering every pattern x equipment profile (>= 3 per cell) |
| CI validation gate | F-002 | Script validates tags, coverage, contraindication codes |

### Sprint 2: Generate & Display
| Task | Features | Details |
|------|----------|---------|
| Onboarding form | F-001 | Multi-step, Zod-validated, one question group per step |
| Plan generator | F-003 | `generateProgram(profile): Program` — split selection, pattern allocation, exercise selection, phase stamping |
| Plan display | F-004 | Dashboard with today's workout, current week/phase strip, full plan view |

**Definition of Done:**
- [ ] User can sign up, complete onboarding, and see a generated plan
- [ ] Plan is periodized correctly for all goal/experience/days combinations
- [ ] Exercise DB passes CI validation (coverage, tag coherence)
- [ ] All engine functions have unit tests

**Engine work:** `generateProgram()` as a pure function
**Testing:** Unit tests for split selection, pattern allocation, and exercise filtering

---

## Milestone 2 — Workout Logger (Phase 2)

**Goal:** Users can log full workouts with per-set data, fast enough to use mid-gym.

### Sprint 3: Core Logger
| Task | Features | Details |
|------|----------|---------|
| Workout page | F-005 | One exercise card in focus; per-set row with weight/reps/RIR/complete |
| Previous performance | F-006 | Inline display of last session's numbers |
| Rest timer | F-007 | Auto-start on set completion; exercise-specific rest time |
| Set pre-fill | F-005 | Pre-fill each set with last session's data; "repeat last set" button |

### Sprint 4: Logger Polish
| Task | Features | Details |
|------|----------|---------|
| Session summary | F-005 | End-of-session screen: sets done, duration, notes |
| Pain flag | F-005 | Toggle on any set; stored in SetLog |
| Mobile optimization | — | Thumb-reachable controls, large tap targets, stepper/slider UX |
| Empty states | — | Guide user to first workout when no history exists |

**Definition of Done:**
- [ ] User can log a full workout without using a keyboard
- [ ] Previous performance shown for every exercise with history
- [ ] Rest timer auto-starts and counts down
- [ ] Pain flags persist in SetLog
- [ ] Works well on mobile (one-handed, gym lighting)

**Engine work:** SetLog write operations, previous-performance queries
**Testing:** E2E test for logging a complete workout session (Playwright)

---

## Milestone 3 — Adaptive Core (Phase 3) — TRUE MVP

**Goal:** The plan reacts to user performance. This is where the product becomes real.

### Sprint 5: Progression Engine
| Task | Features | Details |
|------|----------|---------|
| Double-progression algorithm | F-008 | `calculateNextProgression()` — the 6-step algorithm from Spec 02 §3 |
| Reason generation | F-009 | Every ProgressionDecision has a human-readable reason string |
| Phase-aware RIR thresholds | F-008 | minRIR varies by phase (base=2, overload=1, intensification=0-1, deload=3) |
| Load rounding | F-008 | `round_to_increment()` snaps to exercise's loadIncrement |

### Sprint 6: Edge Cases & Safety
| Task | Features | Details |
|------|----------|---------|
| Sparse data guard | F-011 | Hold when < half sets logged; confidence=low flag |
| Pain gate | F-008 | Pain → swap_exercise action; block progression |
| e1RM estimation | F-008 | Epley/Brzycki for tracking + sanity check (cap >7% jumps) |
| Missed session handling | F-011 | Represcribe last successful target; confidence=low for 1 session |

### Sprint 7: Deload & Integration
| Task | Features | Details |
|------|----------|---------|
| Plateau detection | F-010 | e1RM slope <= 0 + reps flat + avgRIR <= 1 over 3 exposures |
| Deload trigger | F-010 | Program-level trigger: 2+ anchors plateaued, or 2 weeks declining |
| Deload prescription | F-010 | Volume -30-50%, load -5-15%, RIR 3-4; accept/snooze control |
| Post-exercise progression banner | F-009 | Inline banner: "Next time: +5 lb — all sets hit top of range" |
| Prescription persistence | F-008 | Write decisions to next ProgramExercise; reason stored |

**Definition of Done:**
- [ ] PRD §7 golden progression table (weeks 1-5) reproduces exactly
- [ ] Every ProgressionDecision carries a non-empty reason shown in UI
- [ ] Deload offered with reason and accept/snooze — never silently forced
- [ ] Sparse/missing data degrades gracefully (no crashes, no wild jumps)
- [ ] >90% unit test coverage on progression engine
- [ ] Deterministic: identical input → identical output

**Engine work:** `calculateNextProgression()`, `e1RM()`, deload detection — all as pure functions
**Testing:** Golden-case table tests, branch coverage, property tests, determinism tests, regression corpus

---

## Milestone 4 — Smart Variety (Phase 4)

**Goal:** Exercises rotate intelligently. Pain and equipment changes handled gracefully.

### Sprint 8: Substitution Engine
| Task | Features | Details |
|------|----------|---------|
| Candidate filter | F-013 | Same pattern, available equipment, not avoided, difficulty <= level, no contraindications |
| Similarity scoring | F-013 | Weighted score: pattern 40%, muscle overlap 20%, mechanic 10%, stability 10%, fatigue 10%, plane 5%, ROM 5% |
| Trigger-specific scoring | F-015 | Pain → minimize joint stress; plateau → maximize novelty; equipment → closest match |
| Substitution UI | F-013 | Bottom-sheet with top 3 candidates; reason for each |

### Sprint 9: Rotation Engine
| Task | Features | Details |
|------|----------|---------|
| Tier assignment | F-014 | Assign anchor/secondary/accessory at generation time |
| Staleness check | F-014 | weeksSinceRotation >= tierWindow AND (repsAtLoadTrend flat OR e1RM <= 0) |
| Stagger invariant | F-014 | No two tiers rotate same week |
| Anchor protection | F-014 | Scheduled rotation never touches anchors |

### Sprint 10: Weekly Review
| Task | Features | Details |
|------|----------|---------|
| Weekly summary aggregation | F-016 | Compute adherence, performance trend, volume status, fatigue load, staleness |
| Decision tree | F-016 | Per-muscle + per-exercise decisions with conflict resolution |
| Adjustment output | F-017 | Volume/intensity changes + rotations + deload signals; all with reasons |
| Weekly review screen | F-017 | Summary of the week + plan adjustments for next week; confirm to proceed |

**Definition of Done:**
- [ ] Substitution never suggests injured/avoided/wrong-equipment/over-difficulty exercises
- [ ] Anchor lifts are never auto-rotated
- [ ] No two tiers rotate in the same week
- [ ] For any exercise x equipment profile, >= 1 valid substitute exists
- [ ] Weekly review produces per-muscle and per-exercise decisions with reasons
- [ ] Conflict resolution: safety > recovery > volume > variety

**Engine work:** `findSubstituteExercise()`, rotation rules, `weeklyAdjustment()` — all pure functions
**Testing:** Filter correctness, trigger weighting, anchor protection, stagger invariant, coverage property, idempotence

---

## Milestone 5 — Visible Payoff (Phase 5)

**Goal:** The user can see their progress. This drives retention and Pro conversion.

### Sprint 11: Analytics Engine
| Task | Features | Details |
|------|----------|---------|
| Est. 1RM computation | F-018 | Per anchor, over time; Epley/Brzycki average |
| Volume per muscle | F-019 | Fractional via muscleEmphasis; weekly aggregation |
| Sets/week + adherence | F-020 | Total working sets trend; completion vs planned |
| Reps-at-load | F-021 | Plateau visual — flat line detection |

### Sprint 12: Charts & Visualization
| Task | Features | Details |
|------|----------|---------|
| Recharts integration | F-018-F-021 | Line charts (1RM, adherence), bar charts (volume), band overlays (MEV/MAV/MRV) |
| Plain-language readouts | F-018-F-021 | Each chart gets a one-line text summary matching the engine's analysis |
| Progress page layout | — | Headline trend (1RM) → supporting charts; dense but readable |

### Sprint 13: Affinity & Personalization
| Task | Features | Details |
|------|----------|---------|
| Explicit grading UI | F-022 | Thumbs up/down on exercise cards; long-press for detail chips |
| Affinity scoring | F-022 | Explicit + implicit signals; time decay; explore/exploit |
| Technique catalog | F-023 | ~15-30 techniques with gating rules; seed file + CI validation |
| Affinity integration | F-022 | Wire affinity into substitution/rotation scoring |

**Definition of Done:**
- [ ] All 5 chart types render with real data and plain-language readouts
- [ ] Dislike lowers selection probability; "never again" permanently excludes
- [ ] Beginners never receive intensity techniques
- [ ] Favorites still rotate at tier windows (variety floor preserved)

**Engine work:** `computeAnalytics()`, affinity scoring — pure functions
**Testing:** Analytics math at boundary cases; affinity decay/explore-exploit; technique gating

---

## Milestone 6 — Polish & Expand (Phase 6+)

**Goal:** Power-user features and expansion. Sprint here after traction is validated.

### Future Sprints (not yet scheduled)
| Task | Features | Details |
|------|----------|---------|
| Plan editor | F-024 | Editable exercises/days/volume/rest; guardrails warn but allow |
| Next-block generation | F-025 | Auto-generate follow-on program at block end |
| PWA + offline | F-026 | Service worker; offline set logging with sync |
| Body-weight tracking | F-027 | Manual entries + trend chart |
| Nutrition calculator | F-028 | Calorie/protein targets tied to goal |
| Autoregulation | F-029 | First-set readiness probe; intra-session load adjustment |
| Variant generator tooling | F-030 | Script: base movements x modifiers → exercise variants |
| Form check R&D-1 | F-031 | On-device pose estimation + heuristic rep/tempo/ROM |
| Form check R&D-2 | F-032 | Learned fault detection classifier |

---

## Cross-Cutting Concerns (all milestones)

| Concern | Details |
|---------|---------|
| **Mobile-first design** | Thumb-reachable, large tap targets, sliders over keyboards, high contrast for gym lighting |
| **Dark mode** | Default-friendly; semantic color (green=progress, amber=hold, red=decline, blue=info) |
| **Accessibility** | Tap targets >= 44px; high contrast; screen-reader labels; reduced-motion respect |
| **Security** | Auth on every server action; row-level checks; Zod validation at boundaries |
| **Privacy** | Minimal PII (email + training data); export + delete capability (GDPR-friendly) |
| **Health disclaimer** | Training suggestions, not medical advice; pain → swap + professional-input nudge |

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **Per-milestone kill/pivot/rollback criteria** are added (the plan previously had only forward Ship
  Gates, no off-ramp). E.g. M3 gate: "double-progression reproduces the golden table AND ≥X of Y dogfood
  weeks felt correct, else freeze and revise the progression model before M4." Highest-leverage
  scope-governance fix for a solo bet on the engine being right. [L4-M1]
- **M3 deload is explicitly scoped** as "v1 e1RM-slope-only, to be superseded by F-016 signals," so the
  expected M4 rework is budgeted rather than a hidden backward dependency. [L4-M2]
- **Sprint-0/1 blockers** added ahead of dependent sprints: equipment-vocabulary enum (ADR-006), stack
  lock (ADR-005), split-selection spec (L4-3), and the constants spec (ADR-007).
- **Monetization timing** — the plan acknowledges that 100% of paid value currently sits in the latest,
  least-certain milestones (M4–5); see ADR-011 for pulling a paid hook earlier or accepting the risk. [L4-M4]
