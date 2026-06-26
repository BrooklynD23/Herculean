# UI/UX Specification — "Overload"

**Status:** Draft v1
**Scope:** Page-by-page screens, component breakdown, visual direction, key interactions
**Companion to:** [PRD](PRD.md), [Technical Architecture](Technical-Architecture.md), [Business Case](Business-Case.md)

---

## 1. Design principles

1. **Logging must be faster than a notes app.** Every set entry is a thumb-reachable tap, pre-filled with last session's numbers. If logging has friction, the whole adaptive engine starves.
2. **Always explain the change.** Wherever the app adjusts a prescription, show a short, plain-language reason. This is the product's trust mechanism, not a nice-to-have.
3. **Stable where it's measured, fresh where it isn't.** Anchors look constant and trustworthy; rotation is visually framed as intentional ("new this block"), never random.
4. **Mobile-first.** People log mid-gym on a phone. Design for one-handed use, large tap targets, minimal typing (sliders, steppers, chips over keyboards).
5. **Calm, focused, gym-friendly.** High contrast for bright gym lighting; dark mode default-friendly; no clutter during a working set.

---

## 2. Visual direction

- **Tone:** clean, confident, "serious training tool" — not gamified cartoon, not clinical spreadsheet.
- **Color:** a dark-default UI with one strong accent for primary actions (complete set, increase weight). Use semantic color sparingly: green = progressed, amber = hold/caution, red = decline/deload, blue = informational reason.
- **Typography:** large numerals (loads and reps are the hero data); a clear sans for body. Numbers should be glanceable from arm's length.
- **Density:** spacious during a workout (one exercise card in focus), denser on analytics where comparison matters.
- **Motion:** minimal and meaningful — a satisfying confirm on "complete set," a subtle transition when a new prescription appears.
- **Components:** built on Tailwind; consider a headless component layer (e.g. shadcn/ui-style) for consistent inputs, dialogs, sliders.

---

## 3. Page-by-page spec

### 3.1 Onboarding (multi-step)
**Goal:** capture the §5 profile without overwhelming. One question group per step, progress indicator, back/skip where sensible.

Steps and controls:
| Step | Input | Control |
|---|---|---|
| Goal | hypertrophy / strength / fat-loss support / general | large selectable cards |
| Experience | beginner / intermediate / advanced | segmented control |
| Availability | days/week, session length | stepper + slider |
| Equipment | full gym / dumbbells / home minimal / custom | multi-select chips |
| Timeframe | 4 / 8 / 12 / 16 weeks | segmented control |
| Priorities | muscle groups | multi-select body-map or chips |
| Injuries / avoid | movements to exclude | chips + free-text |
| Starting strength (optional) | per main lift | optional load steppers |

End state: a "Generating your plan…" transition → Dashboard. Validate each step with Zod; never block on the optional ones.

### 3.2 Dashboard
**Goal:** orient the user instantly — what's today, how am I tracking.

Cards:
- **Today's workout** (hero): title, target exercises count, est. duration → "Start workout" CTA.
- **Current week & phase:** "Week 5 of 12 · Overload phase" with a slim phase-map strip.
- **Weekly adherence:** ring/progress showing completed vs. planned sessions.
- **Muscle volume snapshot:** mini bars per muscle group, flag if a priority is under-served.
- **Recovery / warnings:** surfaces deload recommendations or stall alerts when present.
- **Progress summary:** one headline stat (e.g. "Est. bench 1RM +8% this block").

### 3.3 Workout page (the most important screen)
**Goal:** log a full session with minimal taps.

Layout — one **exercise card** in focus at a time, swipe/next to advance:
- Exercise name + target: "3 × 8–10 @ RIR 2 · rest 120s"
- **Previous performance** inline ("last: 10,10,9 @ 135 · RIR 2") so the user knows what to beat.
- Per-set row: weight stepper · reps stepper · **RIR slider (0–5)** · ✅ complete.
- Pre-fill each set with last session's numbers; "repeat last set" one-tap.
- **Rest timer** auto-starts on complete; visible countdown.
- Secondary actions: **Substitute exercise** (opens same-pattern options), **flag pain** (toggle on the set), add note.
- On finishing the exercise, if the engine has a decision ready, show a small inline banner: *"Next time: +5 lb — all sets hit the top of the range."*

Session end: summary screen (sets done, duration, any prescriptions generated, any warnings) → save.

### 3.4 Progress page
**Goal:** make the payoff visible (drives retention + Pro conversion).

Charts (Recharts):
- **Estimated 1RM** per main lift over time (line).
- **Volume per muscle** per week (stacked/grouped bars).
- **Total sets per week** (line) vs. recommended range band.
- **Adherence** trend.
- **Reps at same load** (plateau detector visual — flat = stalling).
- Optional: bodyweight (Phase 6).

Each chart gets a one-line plain-language readout ("Bench is trending up; chest volume is in range").

### 3.5 Plan editor (P2)
**Goal:** let power users override without breaking the engine.

- Editable: exercises (swap from pattern-matched list), day arrangement, per-exercise volume, rest, designated rest days.
- Guardrails: warn when an edit will reduce measurability (e.g., swapping an anchor mid-block) — but allow it.
- Changes feed back into the same data model so progression keeps working on edited prescriptions.

---

## 4. Key interaction flows

### Flow A — Complete a set
Tap reps stepper → adjust RIR slider → tap ✅ → set row turns green, rest timer starts, next set pre-fills. *Zero keyboard.*

### Flow B — Receive an explained progression
Finish exercise → engine runs → inline banner with action + reason → stored as next session's prescription, visible next time in "previous/target."

### Flow C — Substitute on pain
Toggle pain on a set → "Find a swap?" prompt → list of same-pattern, equipment-valid, lower-stability options sorted by fatigue cost → pick → card updates, reason logged.

### Flow D — Weekly rollover
Complete final session of the week → review screen summarizing the week + any plan adjustment for next week with reasons → confirm to proceed.

---

## 5. Component inventory (for build)

| Component | Used on | Notes |
|---|---|---|
| `StepCard` / `SegmentedControl` / `ChipMultiSelect` | Onboarding | reusable form primitives |
| `WorkoutCard` | Dashboard, Workout | the focal exercise unit |
| `SetRow` | Workout | weight stepper + reps stepper + RIR slider + complete |
| `RirSlider` | Workout | 0–5, large hit area, haptic-feel on web where possible |
| `RestTimer` | Workout | auto-start, dismissible |
| `ReasonBanner` | Workout, Progress | the explainability surface — consistent styling everywhere |
| `PhaseStrip` | Dashboard | accumulation→overload→deload→intensification |
| `AdherenceRing` | Dashboard | completed vs planned |
| `Chart*` (1RM, Volume, Sets, Adherence, RepsAtLoad) | Progress | Recharts wrappers |
| `SubstituteSheet` | Workout | bottom-sheet list of swap options |
| `EmptyState` | everywhere data-sparse | guides the user to log so the engine can work |

---

## 6. States to design (don't skip these)

- **Empty / first-run:** no logs yet — guide toward the first workout; explain that adaptation begins after logging.
- **Sparse data:** engine has limited history — show conservative prescriptions and a "log a couple more sessions to unlock smarter adjustments" note.
- **Deload week:** visually distinct (calmer, amber-tinted) so the user understands volume is intentionally down.
- **Stall / warning:** clear but non-alarming; pair every warning with the recommended action and its reason.
- **Pain flagged:** supportive tone, swap offered, professional-input nudge, no diagnosis.
- **Program complete:** celebratory summary + "generate next block" CTA (renewal moment).

---

## 7. Accessibility & gym-readiness

- Tap targets ≥ 44px; primary actions reachable one-handed.
- High-contrast text and numerals for variable gym lighting; dark mode default.
- Steppers/sliders over text fields to minimize typing on a phone with sweaty hands.
- All color-coded states also carry a label/icon (never color alone).
- Screen-reader labels on every input; respects reduced-motion preference.

---

## 8. Visual hierarchy summary (what the eye hits first per screen)

- **Dashboard:** Today's workout CTA → current phase → warnings.
- **Workout:** the working set's weight & reps → complete button → previous performance.
- **Progress:** the single headline trend (est. 1RM) → supporting charts.
- **Onboarding:** the current question only → progress through steps.

Keep the hero data huge, everything else quiet. The app should feel like a focused training partner, not a dashboard you have to manage.

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **Reason hierarchy & density (new §)** — surface `summaryHeadline` as the hero per screen; group
  reasons by muscle/exercise, collapse-by-default, cap visible count with "show N more", dedup identical
  reasons, and weight visually by severity (deload/pain > volume > rotation). Prevents the weekly
  screen's 10–15 uniform banners from inverting "explain everything" into noise. [L5-3]
- **Deload-offer flow (new §)** — specify the offer modal (trigger, reason copy, accept/snooze) and
  **define snooze semantics**: snooze defers one session and re-offers, max N snoozes then a soft volume
  trim (non-silent). A *scheduled phase* deload is informational, not freely snoozable. [L5-4]
- **Workout-card thumb-zone layout (new §)** — primary (Complete + effort) in the bottom reachable band;
  pain/substitute/note demoted to overflow, never adjacent to Complete; the pain flag requires a confirm
  ("this pauses progression and offers a swap"); the SubstituteSheet cannot auto-appear over Complete.
  Resolves the accidental-pain-flag-forces-swap failure. [L5-8]
- **Failure states are designed, not just named** — for each of empty/sparse/confidence-low/deload/
  stall/pain/complete: trigger, component, placement, and sample copy. Sparse/confidence-low is treated
  as the first-run hero state (it is 100% of every new user's first 2–3 weeks). [L5-2]
- **First-session / no-history** — the SetRow shows the engine's conservative starting estimate as the
  pre-fill with a "starting estimate — adjust" hint and a "first time on this" note in place of the
  "last:" line; inline starting-weight entry for users who skipped onboarding's optional step. [L5-M4]
- **Durability & failure UX** — each set is persisted locally (IndexedDB) on complete with background
  sync and an "unsynced" state, so a mid-workout tab/app kill in a gym dead zone does not lose the
  session; every write surface (set complete, plan generation, weekly confirm) gets loading/error/retry
  states. A minimal offline-write guarantee is pulled from P2 into P0/P1. [L5-M1, L5-M2]
- **"Repeat last set"** copies weight+reps only — **not RIR** (which would fabricate the engine's primary
  signal); whether it also completes the set is specified. Analytics charts get empty/loading/error
  states. [L5-9]
- **RIR control & accessibility** — the discrete, decision-critical RIR input uses a labeled segmented
  control (or 3-chip easy/hard/max), not a drag-slider; WCAG 2.1 AA is an explicit target with non-color
  state cues and keyboard operability. See **ADR-009**, **ADR-008**. [L5-7, L6-M5]
- **Onboarding** — a minimal-viable path (Goal + Experience + Days + Equipment → generate) with the
  other steps as post-generation refinements; searchable injury chips instead of free-text. [L5-5]
