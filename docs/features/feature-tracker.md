# Overload — Feature Tracker & Objectives

Master inventory of all features, user expectations, goals, and objectives extracted from the planning documents and component specs.

---

## 1. Product Vision

**Core promise:** "A plan stable enough to measure progress, flexible enough to avoid boredom, and adaptive enough to prevent stagnation — and the user always understands *why* it changed."

**Category:** Adaptive strength training — sits between rigid program apps and generic workout loggers. Loggers track; program apps prescribe; Overload does both *and closes the loop between them.*

**Differentiator:** Explainable, rule-based adaptation. Every progression decision carries a human-readable reason. This is both the trust mechanism and the defensible moat.

---

## 2. Target Personas

### Primary — "Intermediate Ian"
- Trains 3-5x/week, 1-3 years lifting experience
- Knows the basic lifts, frustrated his program never changes
- Wants progression handled for him but wants to understand it
- Will actually log sets if logging is fast
- **Expectation:** the app reacts to his performance and tells him *why*

### Secondary — "Returning Rachel"
- Beginner/early-intermediate, coming back after a break
- Needs structure, conservative progression, and easy substitutions
- Equipment may be limited or changing
- **Expectation:** a safe, guided re-entry that adjusts when things feel wrong

### Anti-personas (not optimizing for v1)
- Competitive powerlifters needing %1RM block periodization
- Total novices who won't log anything

---

## 3. Success Metrics

| Metric | Target | Source |
|--------|--------|--------|
| Onboarding completion rate | > 70% | PRD §10 |
| Workouts logged per active user/week | >= 2.5 | PRD §10 |
| Next prescription view rate | > 60% | PRD §10 |
| Week-4 retention | > 35% | PRD §10 |
| Deload acceptance rate | > 50% | PRD §10 |
| Freemium conversion | TBD (test after engagement confirms) | Business Case §9 |

---

## 4. Technical Objectives

| Objective | Rationale |
|-----------|-----------|
| Pure-function engine layer (no side effects, no DB calls inside) | Testable, auditable, explainable — the product's trust mechanism |
| TypeScript end-to-end | Shared domain types between engine, DB, and UI |
| Sub-second engine computation | No background jobs for v1; every decision is fast and synchronous |
| Exercise DB coverage: every pattern x equipment >= 3 options | Substitution quality depends on catalog breadth |
| Unit test coverage on engine modules > 90% | The engines *are* the product |
| Every adjustment carries a `reason: string` | Non-negotiable explainability requirement |

---

## 5. Feature Registry

### P0 — MVP Must-Ship (Phases 1-3)

| ID | Feature | Description | Phase | Engine Component | Source | Dependencies | Acceptance Criteria |
|----|---------|-------------|-------|-----------------|--------|--------------|-------------------|
| F-001 | Onboarding form | Multi-step form capturing goal, experience, days/week, session length, equipment, timeframe, muscle priorities, injuries, optional starting strength | 1 | — | PRD §5, UIUX §3.1 | — | All inputs validated (Zod); optional steps skippable; >70% completion rate |
| F-002 | Exercise database | Curated exercise catalog with movement-pattern metadata, weighted muscle emphasis, fatigue/stability/skill tags, equipment, contraindications, joint stress | 1 | `engine/exercise-db` | Architecture §4, Spec 01 | — | >= 3 options per (pattern x equipment profile) cell; CI validation gate passes |
| F-003 | Plan generator | Rule-based split selection, pattern allocation, exercise selection, set/rep/RIR assignment, phase mapping across timeframe | 1 | `engine/plan-generator` | Architecture §3.1, PRD §8 | F-001, F-002 | Generates valid periodized plan for all goal/experience/days combinations |
| F-004 | Plan display | Read-only view of generated program: weekly split, exercises per session, sets/reps/RIR/rest, phase map | 1 | — | UIUX §3.2 | F-003 | Dashboard shows today's workout, current week/phase, and full plan view |
| F-005 | Workout logger | Per-set tracking: target reps (pre-filled), actual reps, weight, RIR slider (0-5), completed/failed, pain flag, notes | 2 | — | PRD §6.4, UIUX §3.3 | F-003 | Logging is faster than a notes app; zero-keyboard for standard sets |
| F-006 | Previous-performance display | Inline display of last session's numbers while logging ("last: 10,10,9 @ 135 RIR 2") | 2 | — | Architecture §9.4, UIUX §3.3 | F-005 | Shown for every exercise with prior history |
| F-007 | Rest timer | Auto-start countdown on set completion; dismissible | 2 | — | UIUX §3.3 | F-005 | Starts automatically; uses exercise's prescribed rest time |
| F-008 | Double-progression engine | Deterministic next-session prescription: hold load until all sets hit top of rep range, then add load and reset | 3 | `engine/progression` | PRD §7, Spec 02 §3 | F-005 | Reproduces PRD §7 golden table exactly; one variable at a time |
| F-009 | Progression explanations | Human-readable `reason` string on every adjustment, shown as inline banner post-exercise | 3 | `engine/progression` | PRD §6.6, UIUX §3.3 | F-008 | Every ProgressionDecision has a non-empty reason; shown in UI |
| F-010 | Deload detection | Detect plateau (e1RM flat + high effort) and trigger deload (volume -30-50%, load -5-15%, RIR floor 3-4) | 3 | `engine/progression` | PRD §7, Spec 02 §6 | F-008 | Deload offered with reason and accept/snooze control; never silently forced |
| F-011 | Sparse data handling | Conservative defaults when history is limited; confidence flag on decisions; graceful degradation | 3 | `engine/progression` | Spec 02 §8 | F-008 | No crashes on empty/partial data; confidence=low flags shown |
| F-012 | Auth & user accounts | Email + OAuth authentication; row-level data isolation | 1 | — | Architecture §7 | — | Users only access their own data; Zod validation on all inputs |

### P1 — Fast Follow (Phases 4-5)

| ID | Feature | Description | Phase | Engine Component | Source | Dependencies | Acceptance Criteria |
|----|---------|-------------|-------|-----------------|--------|--------------|-------------------|
| F-013 | Exercise substitution | Pattern-based swaps triggered by pain, equipment change, dislike, plateau, or difficulty | 4 | `engine/substitution` | Architecture §3.4, Spec 05 §3.1 | F-002 | Same-pattern candidates filtered by equipment/injury/difficulty; sorted by trigger-specific scoring |
| F-014 | Exercise rotation | Three-tier cadence: anchors 4-8w, secondary 4-6w, accessories 2-4w; staleness-gated, staggered | 4 | `engine/rotation` | Architecture §4, Spec 05 §2-3 | F-002, F-013 | Anchors never auto-rotated; no two tiers rotate same week |
| F-015 | Pain/equipment swaps | Pain flag → lower-stability, lower-joint-stress alternative; equipment change → closest available match | 4 | `engine/substitution` | Spec 05 §5 | F-013 | Pain swaps minimize flagged joint stress; professional-input nudge included |
| F-016 | Weekly review engine | Week-level trend analysis: adherence, performance trend, volume vs MEV/MAV/MRV, fatigue load, staleness | 4-5 | `engine/weekly-review` | Architecture §3.3, Spec 03 | F-008, F-013 | Per-muscle and per-exercise decisions with conflict resolution (safety > recovery > volume > variety) |
| F-017 | Weekly adjustment output | Volume changes, intensity changes, rotation recommendations, deload signals — all with reasons, written to next ProgramWeek | 4-5 | `engine/weekly-review` | Spec 03 §6 | F-016 | ReasonBanner shown on weekly review screen; changes persisted with audit trail |
| F-018 | Est. 1RM tracking | Epley/Brzycki estimation per anchor lift over time; line chart with trend | 5 | `engine/analytics` | Architecture §3.5, Spec 02 §4 | F-005 | Guards against >7% week-over-week jumps; shown on Progress page |
| F-019 | Volume per muscle chart | Weekly sets per muscle (fractional via muscleEmphasis) vs recommended MEV/MAV/MRV band | 5 | `engine/analytics` | Spec 03 §7 | F-002, F-005 | Stacked/grouped bars with band overlay; plain-language readout |
| F-020 | Sets/week & adherence trends | Total working sets per week (line) + adherence percentage trend | 5 | `engine/analytics` | Spec 03 §7 | F-005 | Line chart with recommended range band |
| F-021 | Reps-at-load plateau visual | Flat-line detector for reps at same load over time | 5 | `engine/analytics` | Spec 03 §7 | F-005, F-008 | Visual plateau detection; plain-language "stalling" or "progressing" readout |
| F-022 | Grading/affinity system | Per-user affinity score for exercises (explicit thumbs + implicit behavior); biases future recommendations | 4-5 | `engine/affinity` | Spec 06 §5 | F-013 | Dislike lowers selection probability; decay restores over time; "never again" permanently excludes |
| F-023 | Technique catalog | ~15-30 intensity techniques (drop sets, rest-pause, tempo, myo-reps, etc.) with gating rules by experience/phase/mechanic | 4-5 | `content/catalog` | Spec 06 §4 | F-002 | Beginners get straight sets only; no high-fatigue techniques on heavy compound anchors |

### P2 — Later (Phase 6+)

| ID | Feature | Description | Phase | Engine Component | Source | Dependencies |
|----|---------|-------------|-------|-----------------|--------|--------------|
| F-024 | Plan editor | Manual override: swap exercises, rearrange days, adjust volume/rest; guardrails warn but allow | 6 | — | PRD §6.10, UIUX §3.5 | F-003 |
| F-025 | Next-block generation | Auto-generate follow-on program at block end; celebratory summary + CTA | 6 | `engine/plan-generator` | PRD §6.11 | F-003, F-016 |
| F-026 | PWA / offline logging | Progressive web app with offline set logging and sync | 6 | — | PRD §6.12 | F-005 |
| F-027 | Body-weight tracking | Manual body-weight entries; trend chart on Progress page | 6 | — | PRD §6.12, UIUX §3.4 | F-018 |
| F-028 | Nutrition module | Lightweight calorie/protein target calculator tied to user's goal | 6 | — | PRD §9 | F-001 |
| F-029 | Autoregulation (intra-session) | First working set as readiness probe; adjust load mid-session if RIR is much higher/lower than expected | 4+ | `engine/progression` | Spec 02 §7 | F-008 |
| F-030 | Variant generation tooling | Script to generate exercise variants from base movements x modifiers (implement, angle, grip) | 1+ | `content/catalog` | Spec 06 §3.2 | F-002 |
| F-031 | Form check — rep counting (R&D-1) | On-device pose estimation + peak detection for automated rep/tempo/ROM measurement | R&D | `services/vision` | Spec 04 §4 | F-005 |
| F-032 | Form check — fault detection (R&D-2) | Learned classifier on pose sequences for common form faults (knee valgus, bar path drift, etc.) | R&D | `services/vision` | Spec 04 §5 | F-031 |
| F-033 | ML constant tuning | Offline analysis to propose better threshold defaults from aggregate outcomes | Future | `services/ml-tuning` | Spec 04 §8 | F-008, F-016 |

---

## 6. User Expectations by Persona

### Intermediate Ian's Journey

| Job to Be Done | Features | Expected Experience |
|----------------|----------|-------------------|
| "Give me a real plan" | F-001, F-003, F-004 | Complete onboarding in <5 min; receive a credible periodized plan instantly |
| "Let me log fast, mid-gym" | F-005, F-006, F-007 | Pre-filled targets, tap to complete, zero keyboard; faster than a notes app |
| "Tell me when to add weight" | F-008, F-009 | Post-exercise banner: "+5 lb next time — all sets hit the top of the range" |
| "Handle my stall" | F-010, F-013 | Auto-detect plateau; offer swap or deload with reason; never silently change |
| "Keep it fresh without losing my thread" | F-014, F-022 | Accessories rotate; anchors stay for measurement; "new this block" framing |
| "Show me I'm getting stronger" | F-018, F-019, F-020, F-021 | Est. 1RM trending up; volume balanced; one-line plain-language summaries |

### Returning Rachel's Journey

| Job to Be Done | Features | Expected Experience |
|----------------|----------|-------------------|
| "Ease me back in safely" | F-001, F-003, F-011 | Conservative progression; confidence=low labels; gentle defaults |
| "Work around my limitations" | F-015, F-013 | Equipment-aware swaps; pain → lower-stability alternatives; professional-input nudge |
| "Don't overwhelm me" | F-004, F-023 | Straight sets only; no intensity techniques until comfortable; clean UI |

---

## 7. Business Objectives

| Objective | How Features Support It | Metric |
|-----------|------------------------|--------|
| Low-friction acquisition | Onboarding (F-001) fast and guided; free tier includes generate + log + basic progression | Onboarding completion > 70% |
| Core engagement loop | Logger (F-005) → Progression (F-008) → Explanation (F-009) → Logger | Workouts logged >= 2.5/week |
| Trust and retention | Every change explained (F-009); deloads offered, not forced (F-010) | Week-4 retention > 35% |
| Pro conversion | Gate analytics (F-018-F-021) + variation engine (F-013-F-014) + affinity (F-022) behind Pro | Freemium conversion TBD |
| Renewal loop | Next-block generation (F-025) at program end; weekly summary email | Block completion → new plan |

---

## 8. Identified Gaps & Open Questions

Issues discovered during feature extraction that need specification:

| Gap | Impact | Spec Needed |
|-----|--------|------------|
| Plan generation algorithm's split-selection logic is high-level (Architecture §3.1) | Can't implement F-003 without detailed rules | Detailed split-selection spec or pseudo-code |
| No multi-device / session conflict resolution strategy | Data integrity risk when logging from multiple devices | Conflict resolution spec |
| Data export format undefined (GDPR mentioned but format unspecified) | Compliance risk | Export format + API spec |
| `UserProfile.equipment` is `String[]` but exercise DB uses specific equipment tags | Vocabulary mismatch | Shared equipment enum/vocabulary |
| Technique catalog (`Technique` type in Spec 06 §4) has no Prisma model | Can't persist techniques | Add Technique model to schema |
| `Affinity` model not in Prisma schema (Spec 06 §5) | Can't persist user preferences | Add Affinity model to schema |
| Unit system preference (lb/kg) not specified | UX gap for international users | Add to UserProfile + conversion logic |
| "Complete week" trigger mechanics undefined | Manual vs cron vs automatic? | Trigger spec in Architecture |
| No specification for the "repeat last set" interaction | Logger UX detail missing | Add to UIUX §3.3 |
| Session-end summary screen not detailed | What exactly is shown? | Expand UIUX §3.3 |
| Email notification system not specified | Weekly summary email mentioned in Business Case §6 | Email template + trigger spec |
| No error/empty state specifications for analytics charts | UX gap | Add to UIUX §6 |

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **§8 gaps are re-ranked** by (blocking phase, severity). The MVP-blockers — #1 split-selection logic,
  #4 equipment vocabulary, #8 "complete week" trigger — must be resolved before their dependent sprints
  (Sprint 0/1), not treated as flat with deferrable polish. [L4-5]
- **New feature: Product analytics / event instrumentation** (Milestone 1) — without it none of the §3
  success metrics are measurable. See **ADR-010**. [L4-1]
- **Phase tags are single-valued per feature** (no "4-5"/"4+"/"1+" ranges); F-029 and F-030 tags are
  reconciled with their milestone placement so the CLAUDE.md "1:1" claim holds. [L4-8, L4-9]
- **F-002 split** into "schema + CI gate" (Sprint 1) and "catalog curation" (its own content track with
  an explicit entry count + per-entry estimate); curation is content labor, not a one-line coding task.
  Decide whether F-030 variant tooling is MVP-critical curation infrastructure (pull to M1) or genuinely
  Phase 6. [L4-6, L4-9]
- **F-016/F-022/F-023 reclassified** from "fast follow" to major post-MVP initiatives (own milestones);
  affinity's explore/exploit + decay kept deterministic or escalated per ADR-011. [L4-10]
- **DoD items get measurable proxies** (e.g. "<X s / <N taps to log a standard 3-set exercise"; "passes
  axe a11y check + one-handed test on a 375px viewport"; "plan validity = automated checker over an
  enumerated combination matrix") replacing "faster than a notes app" / "credible" / "readable". [L4-11]
- **F-003 acceptance** is rewritten to a finite, enumerated combination matrix with a concrete validity
  checklist, and is blocked on writing the split-selection spec first. [L4-3]
