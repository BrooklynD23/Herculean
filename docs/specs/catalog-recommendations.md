# Sub-Spec 06 — Catalog Population & Preference-Driven Recommendations

**Component:** `content/catalog` (authoring + seeding) + `lib/engine/affinity` + `lib/engine/recommend`
**Derived from:** Sub-Spec 01 (Exercise DB), Sub-Spec 05 (Variation), user request: "how do we populate recommendations across loads of exercises/techniques, and let users grade what they don't like so we recommend it less — to create variety + progressive overload."
**Purpose:** Answer two questions: (1) **Where does the content come from**, given the space is enormous? (2) **How does a user's grading bias future recommendations** down (for dislikes) and up (for favorites) — without collapsing variety or destabilizing the lifts that progressive overload depends on.

---

## 1. The scale problem, reframed

The space of exercises × variations × intensity techniques is effectively unbounded. **Chasing completeness is the wrong goal and will sink the project.** The useful space is bounded:

> You don't need every exercise that exists. You need **enough good options per `(movement pattern × equipment × difficulty)` cell** to generate, substitute, and rotate — plus a small, curated set of **techniques** that apply on top.

So "populate recommendations" splits into three tractable jobs:
1. Build a **curated core** of exercises that covers every cell (a few hundred, hand-authored).
2. **Generate variants** systematically from base movements (this is how you get "loads" without authoring each by hand).
3. Maintain a **separate, small technique catalog** (~15–30) that layers onto exercises conditionally.

---

## 2. Exercises vs. techniques (two catalogs)

| | **Exercise** | **Technique** |
|---|---|---|
| What it is | the movement (barbell bench press) | how you execute/structure the work (drop set, rest-pause, tempo, myo-reps) |
| Count target | hundreds (mostly generated variants) | ~15–30 (all hand-authored) |
| Applies to | a movement pattern | an *exercise*, conditionally |
| Progresses via | load/reps (Sub-Spec 02) | modifies the set structure, not the base progression |
| Default for beginners | yes (straight sets) | mostly locked until intermediate+ |

Techniques are **orthogonal**: one technique (e.g. tempo emphasis) can apply to many exercises; one exercise can host many techniques. Model them separately and link at prescription time.

---

## 3. Populating the exercise catalog

### 3.1 Curated core (the launch catalog)
Hand-author a base set — target **one base exercise per `(pattern × equipment-profile)` cell, ≥3 options per cell across profiles** (the coverage requirement from Sub-Spec 01 §6). This is a few hundred entries, not thousands, and it's the launch blocker.

### 3.2 Variant generation (how you scale to "loads")
Most of the catalog is **generated from base movements × modifiers**, each variant inheriting the base's tags with documented deltas:

```
base: "Bench Press" (horizontal_push)
modifiers:
  implement: [barbell, dumbbell, machine, smith, cable]
  angle:     [flat, incline, decline]
  grip:      [standard, close, wide]
  tempo/exec:[standard, paused, 1.5-rep]   // some of these overlap with techniques
=> generates e.g. "Incline Dumbbell Press (close grip)" with:
     movementPattern inherited
     muscleEmphasis shifted (incline -> +upper chest/front delt)
     stabilityDemand +1 (dumbbell), fatigueCost adjusted, loadIncrement smaller
```
A `generateVariants(base, modifierMatrix)` script produces candidates; a human reviews and promotes the sensible ones (`decline cable close-grip` may be nonsense — the review gate kills it). This gives breadth **cheaply and consistently** while keeping tags coherent.

### 3.3 Sourcing existing data (with a hard caveat)
Open/licensable exercise datasets exist and can seed names, muscles, and equipment to bootstrap the core. **Licensing must be verified before any dataset is used** — license terms and dataset availability change, so treat this as a due-diligence task, not a settled fact. Whatever is imported still passes through the same tagging + review gate; raw third-party data is never trusted as-is. *(I can pull a vetted, current list of candidate datasets and their license status if you want — that's a research task worth doing before you commit.)*

### 3.4 Authoring governance (scales the content safely)
- All content lives in versioned seed files (`exercises.seed.json`, `techniques.seed.json`), upserted by `slug`.
- **CI validation gate** (extends Sub-Spec 01 §6): every entry has valid tags; generated variants must declare their tag deltas; every technique declares applicability + contraindications.
- **Review queue:** generated variants land in `status: draft`; nothing reaches users until a human promotes to `active`.
- Never hard-delete; deprecate so historical logs stay interpretable.

---

## 4. Technique catalog (data model + gating)

```ts
type Technique = {
  slug: string;                 // "rest-pause", "drop-set", "tempo-eccentric", "myo-reps"
  name: string;
  category: "set_structure" | "intensity" | "tempo" | "rom";
  description: string;
  cues: string[];
  // applicability — when is it appropriate?
  appliesToMechanic: ("compound" | "isolation")[];
  appliesToPatterns: string[] | "all";
  minExperience: "beginner" | "intermediate" | "advanced";
  goalFit: string[];            // hypertrophy, strength, ...
  phaseFit: ("base" | "overload" | "intensification")[]; // rarely deload
  // cost
  fatigueModifier: number;      // multiplies set fatigue, e.g. 1.4 for drop sets
  timeModifier: number;         // affects session-length fit
  // safety + progression interaction
  contraindications: string[];
  progressionNote: string;      // how double-progression adapts under this technique
};
```

Examples to seed: straight sets (default), **double progression** (the base model itself), drop sets, rest-pause, myo-reps, supersets/antagonist pairing, giant sets, tempo/eccentric emphasis, paused reps, lengthened partials, cluster sets, AMRAP finisher, 1.5-reps, isometric holds.

**Gating rules (critical — techniques add fatigue and complexity):**
- Beginners default to **straight sets / double progression only**. Intensity techniques unlock at intermediate+.
- Techniques apply mostly in **overload/intensification** phases, almost never in **base** (learning) or **deload** (recovery).
- Reserve high-fatigue techniques for **isolation/accessory** work where failure is safe — not for heavy compound anchors where they wreck recovery and form.
- Session-length aware: don't prescribe time-expensive techniques when the user picked 30-minute sessions.

---

## 5. The grading / affinity system (the user's core ask)

A per-user **affinity score** for each exercise and each technique that biases — never hard-controls — future recommendations. Dislike → recommend less; like → recommend more.

### 5.1 Signals (explicit + implicit)
| Signal | Source | Weight |
|---|---|---|
| Explicit rating (👍 / 👎 / ★, "love it", "never again") | grading UI | strongest |
| "Don't show again" | grading UI | hard exclude (see guardrails) |
| Swap-away rate | substitution logs | strong negative |
| Skip / never-completed rate | workout logs | moderate negative |
| Session rating (too easy / good / too hard) on that item | logger | contextual |
| Consistency (keeps choosing it when offered) | logs | positive |
| Progress on it (does the user actually overload it?) | progression engine | positive |

Implicit signals matter because **most users won't rate diligently** — behavior is the honest signal. Explicit grading is the high-confidence override on top.

### 5.2 Affinity model (simple, rule-based, decayed)
```ts
affinity(user, item) ∈ [-1, +1]   // item = exercise OR technique

affinity = clamp(
    w_explicit * explicitScore
  + w_behavior * behaviorScore        // swap-away, skip, consistency, progress
  , -1, +1)

// time decay: older signals fade so tastes can change and a one-off bad day
// doesn't permanently kill an item
effectiveAffinity = affinity * decay(daysSinceSignal)
```
Maintain affinity at **three granularities**, because aversion often isn't item-specific:
- **item-level** (this exact exercise/technique),
- **pattern-level** (e.g. user dislikes *all* overhead pressing),
- **technique-category-level** (e.g. user hates *all* drop sets).
Pattern/category aversion is learned when multiple items in a group score negative, and it generalizes sensibly to new items.

### 5.3 Explore / exploit (don't permanently bury things)
Recommend mostly liked items (**exploit**) but periodically reintroduce down-weighted ones at low frequency (**explore**), because:
- a single dislike may have been a bad day, bad sleep, or a form issue, not a true preference;
- tastes change over a training career;
- permanent exclusion shrinks variety, which is the opposite of the goal.

Keep it simple: a small exploration probability per slot, biased toward items not seen recently. Explicit **"never again"** opts an item out of exploration entirely (the one true hard exclude).

### 5.4 Cold start
No ratings yet → fall back to goal/experience/equipment defaults + popularity priors from the curated core. Affinity gradually takes over as signals accumulate.

---

## 6. How affinity plugs into recommendations

Affinity is **one scoring term in the existing selector** (Sub-Spec 05 §4), not a new system. The selector already filters by pattern/equipment/injury/difficulty, then scores. Add affinity:

```
finalScore(candidate) =
      w_fit       * similarity/goalFit            // right movement & stimulus
    + w_variety   * noveltyBonus                  // rotation / freshness
    + w_progress  * measurabilityFit              // anchors favored for tracking
    - w_fatigue   * fatigueCost
    + w_affinity  * effectiveAffinity(user, candidate)   // <-- grading lives here
```
Techniques are selected by the same pattern: filter by gating rules (§4), then rank by goal/phase fit minus fatigue plus technique affinity.

The user-facing reason still gets generated: *"Swapped in cable flye — same pattern, and you've rated it highly."* / *"Eased off drop sets this block — you've consistently marked them too much."*

---

## 7. Guardrails (preserve variety + progressive overload + coverage)

This is where preference is prevented from sabotaging the program:

1. **Coverage is non-negotiable.** You cannot dislike your way out of training a muscle/pattern. If every option in a required pattern is down-weighted, the engine still picks the *least-disliked viable* one and explains why it's there.
2. **Anchors are protected.** Disliking an anchor offers a swap to a *different anchor in the same pattern* (Sub-Spec 05 §7) — it never removes the pattern or destabilizes measurement. Progressive overload depends on anchor stability; preference operates mostly on the **secondary/accessory** tier and on **technique choice**.
3. **Variety floor.** Even favorites still rotate per tier windows (Sub-Spec 05 §2). High affinity raises selection probability; it does not let one exercise run forever (that would kill both variety *and* the novelty that breaks plateaus).
4. **Affinity weight is bounded.** `w_affinity` is capped so preference tilts selection but can't override safety, coverage, or progression fit. Tunable, conservative default.
5. **Decay + exploration** prevent permanent dead zones, except explicit "never again."

---

## 8. Grading UX (must be near-zero friction)

- **In-context, optional:** a small 👍/👎 on each exercise card post-set, and a "how was this?" on the session-end summary. Never a mandatory survey.
- **Long-press for detail:** 👎 → quick chips ("too hard," "joint pain," "boring," "no equipment," "never again") — these map to *different* engine responses (pain → substitution + safety; boring → variety/affinity; never again → hard exclude).
- **Technique grading** appears only when a technique was actually prescribed ("Drop sets today — keep using them?").
- Always show that grading had an effect ("Got it — we'll show drop sets less"), so the user feels the loop close. This is also a retention and trust moment.

---

## 9. Testing

- **Catalog:** coverage property (every `pattern × equipment` cell ≥1 active option); variant generator produces coherent tag deltas; CI gate rejects malformed entries and un-reviewed drafts.
- **Technique gating:** beginners never receive intensity techniques; no high-fatigue technique lands on a heavy compound anchor; none prescribed in deload.
- **Affinity math:** dislike lowers selection probability; decay restores it over time; explicit "never again" excludes permanently; pattern-level aversion generalizes to a new same-pattern item.
- **Guardrail tests:** disliking every option in a required pattern still returns a (least-disliked) selection with a reason; anchors are never removed by preference; a favorite still rotates at its tier window.
- **Explore/exploit:** down-weighted (non-"never") items reappear at the expected low frequency.
- **Cold start:** a brand-new user with zero ratings still gets a sensible, varied plan.

---

## 10. Build sequencing
1. Curated core + variant generator + technique catalog + CI gate. *(content foundation — do first)*
2. Explicit grading UI + item-level affinity wired into the §6 scorer.
3. Implicit signals (swap-away/skip/consistency/progress) feeding affinity.
4. Pattern/category-level aversion + decay + explore/exploit.

Steps 1–2 are enough to ship "grade it, see less of it." 3–4 make it feel genuinely personalized.

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **`finalScore` terms are normalized to [0,1] before weighting** (e.g. `fatigueCost/5`); the
  ambiguous `similarity/goalFit` slash is replaced with an explicit combiner (e.g.
  `0.5*similarity + 0.5*goalFit`); `noveltyBonus` and `measurabilityFit` ranges are defined. A test
  asserts `w_affinity` at its cap cannot reorder a coverage-required/anchor candidate below a
  materially-worse-fit one. [L3-8]
- **Coverage > "never again"** precedence is stated here as well as in the substitution spec, and the
  exclusion store distinguishes hard-exclude from coverage-auto-downgraded. See **ADR-002**. [L3-9]
- **Grading UX:** destructive grading (e.g. "never again") is moved off the active working-set card to
  the calm session-end summary and requires a confirm + undo; implicit signals are the primary input,
  per the spec's own honesty that most users won't rate diligently. [L5-6]
- **Persistence & constants** — `Technique` and `Affinity` (item/pattern/category granularity) gain
  Prisma models; the decay function and scoring weights `w_*` move to the cited constants spec. The
  affinity explore/exploit + decay is kept **deterministic** (heuristic, not a learned model) to stay
  within the "rule-based, not ML" decision, or escalated via ADR-011. See **ADR-004**, **ADR-007**.
  [L2-2, L2-13, L4-10]
- **`phaseFit` / technique gating:** "high-fatigue technique" is defined by a numeric `fatigueModifier`
  threshold; deload is a single rule ("never in deload", matching the enum which cannot encode it);
  "where failure is safe" is softened to "where failure is lower-risk." [L1-11]
