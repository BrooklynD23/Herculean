# Sub-Spec 04 — ML / AI Models (Form Checking & Model Strategy)

**Component:** `services/vision` (new, isolated) + future `services/ml-tuning`
**Status:** **R&D track — NOT in the v1 MVP.** Opt-in, phased, and walled off from the deterministic core.
**Derived from:** user request for "ML or AI models to check forms, progressive overload algorithms"
**Purpose:** Define where ML genuinely earns its place, where it doesn't, and how to build the one feature that actually needs it — **form checking** — responsibly.

---

## 1. Honest framing (read this first)

The progression and weekly-analysis engines are **deliberately rule-based** (Sub-Specs 02, 03). They must stay that way: they're high-stakes, must be explainable, and are easy to get right with rules. **ML does not replace them.**

ML is justified for exactly one user-facing capability — **form/technique feedback from video** — and, much later, for **offline tuning of rule constants**. Form checking is genuinely hard, safety-sensitive, and easy to do badly. This spec is intentionally conservative: ship the cheap, reliable parts first (rep counting, tempo, range-of-motion), and treat true "is your form safe?" fault detection as a carefully-scoped, opt-in beta with explicit disclaimers — never authoritative medical/safety judgment.

---

## 2. What ML is / isn't used for

| Capability | Approach | Phase |
|---|---|---|
| Rep counting from video | Pose keypoints + signal peak-detection (heuristic, not learned) | R&D-1 |
| Tempo / time-under-tension | Keypoint motion over time (heuristic) | R&D-1 |
| Range-of-motion (ROM) check | Joint-angle thresholds per exercise (heuristic) | R&D-1 |
| Common fault detection (e.g. knee valgus, bar-path drift, excessive lumbar flexion) | Learned classifier on pose sequences | R&D-2 |
| Exercise recognition (which lift is this?) | Lightweight sequence classifier | R&D-2 |
| Progression rules | **Deterministic — no ML** | — |
| Weekly adjustment structure | **Deterministic — no ML** | — |
| Tuning rule *constants* from aggregate outcomes | Offline analysis / light models | Far future |

Note R&D-1 is mostly **heuristics on top of an off-the-shelf pose model** — cheap, no training data needed, high reliability. R&D-2 (learned fault detection) is the expensive, risky part and should only start after R&D-1 ships and you have users who want it.

---

## 3. Architecture (isolated by design)

Vision lives in its own service so it can fail, scale, or be removed without touching the training core.

```
┌─────────────┐   video/keypoints    ┌──────────────────────────┐
│  Client      │ ───────────────────► │  services/vision          │
│  (camera +   │                      │  • pose extraction        │
│   on-device  │ ◄─────────────────── │  • rep/tempo/ROM heuristics│
│   pose pref) │   feedback JSON      │  • (R&D-2) fault classifier│
└─────────────┘                      └──────────────────────────┘
        │                                         │
        └── writes structured metrics ──► WorkoutLog.formMetrics (JSON)
```

**On-device first.** Run pose estimation in the browser (MediaPipe/BlazePose or MoveNet via TF.js / WASM) so **raw video never leaves the phone**. Only derived keypoints/metrics are sent or stored. This is the single most important privacy and cost decision — video is sensitive, and on-device inference sidesteps storage, bandwidth, and a large class of liability.

---

## 4. R&D-1 pipeline (heuristic, ship this first)

```
1. Camera frame -> on-device pose model -> 17/33 keypoints per frame
2. Smooth keypoint stream (moving average; drop low-confidence frames)
3. Pick the exercise's "signal joint(s)" from exercise tags
     (e.g. squat -> hip/knee vertical position; curl -> elbow angle)
4. Rep count = peak/trough detection on that signal
5. Tempo = time between phases (eccentric/concentric) from the same signal
6. ROM = min/max joint angle vs exercise's expected range (tagged)
7. Emit: { reps, tempoPerRep[], romPerRep[], confidence }
```
Feedback is **descriptive, not prescriptive**: "8 reps detected · avg ROM 92% of target · eccentric ~2s." Pair with the exercise's stored coaching `cues` (Sub-Spec 01). No safety verdicts at this stage.

**Why this is safe to ship:** it's measurement, not judgment. Worst case is an inaccurate rep count, which is low-harm and self-correcting (user sees the video/overlay).

---

## 5. R&D-2 pipeline (learned fault detection — high bar to start)

Only begin when R&D-1 is solid and demanded.

- **Model:** temporal classifier over normalized pose sequences (e.g. 1D-CNN/temporal-conv or small transformer over keypoint windows). Per-exercise heads; output = probability per known fault.
- **Normalization:** scale/translate keypoints to be camera-distance and body-size invariant; mirror-augment.
- **Output contract:**
  ```ts
  type FormFeedback = {
    exerciseSlug: string;
    reps: number;
    faults: { code: string; confidence: number; repIndices: number[] }[];
    confidence: "high" | "low";
    disclaimer: string; // always present
  };
  ```
- **Confidence gating:** below a threshold, say "couldn't assess reliably — check the angle/lighting," never a false-confident verdict.

### 5.1 Training data — the real bottleneck
- Needs **labeled** video of correct vs faulty execution across body types, camera angles, lighting, and equipment.
- **Cold-start strategy:** start with a narrow set (1–3 exercises, e.g. squat/bench/RDL) and 2–3 high-value faults each. Source from licensed datasets, commissioned filming with qualified coaches for labels, and consented user opt-in contributions — **never** scrape people's videos.
- **Labeling protocol:** multiple qualified annotators per clip, adjudicate disagreement, track inter-rater reliability. A fault label is only as good as coach consensus.

---

## 6. Evaluation & quality bar

| Metric | Why | Gate to ship |
|---|---|---|
| Rep-count accuracy (R&D-1) | core trust | ≥ ~95% on held-out clips across angles |
| ROM/tempo error | usefulness | within a tight, documented tolerance |
| Fault precision (R&D-2) | **false positives erode trust fast** | high precision prioritized over recall |
| Fault recall | catch real issues | secondary to precision |
| Subgroup parity | fairness across body types/skin tones/lighting | no large accuracy gaps across slices |
| Calibration | confidence must mean something | reliability curve checked |

**Precision-first rule:** for safety feedback, a confident wrong "your form is fine" or "your back is rounding" is worse than saying nothing. Bias toward silence + "couldn't assess" over guessing.

---

## 7. Safety, privacy, liability (hard requirements)

- **Not medical or coaching advice.** Persistent, unmissable disclaimer. Form feedback is informational; it never diagnoses and never overrides "stop if it hurts."
- **On-device inference by default; no raw video stored server-side** without explicit, revocable, granular consent.
- **Opt-in only**, off by default, with a clear explanation of what's processed and where.
- **Pain still routes to the deterministic path:** a pain flag triggers substitution (Sub-Specs 01–03) regardless of what vision says.
- **Bias auditing** before any fault model ships; document known failure modes (bad angles, baggy clothing, occlusion).
- **Graceful degradation:** if vision is unavailable/uncertain, the app is fully functional without it — it is strictly additive.

---

## 8. ML for tuning rule constants (far future, optional)

The *only* place ML touches progression: **offline calibration of constants**, never live control.
- Collect anonymized, aggregated outcomes: which threshold values (RIR cutoffs in Sub-Spec 02 §3, volume deltas in Sub-Spec 03 §4) preceded renewed progress vs. continued stalls.
- Use offline analysis to *propose* better defaults, which a human reviews and ships as new constants.
- The decision **structure and explanations stay rule-based.** No black-box model ever silently decides a user's weights. This preserves the auditability and trust that are the product's moat.

---

## 9. Build sequencing & cost

1. **Don't build any of this for the MVP.** Ship Sub-Specs 01–03 first; validate that people log and trust the deterministic engine.
2. **R&D-1 (heuristic rep/tempo/ROM):** modest effort, on-device, no training data — the right first ML-adjacent feature once there's traction.
3. **R&D-2 (fault detection):** only with real demand and a real data/labeling budget; start with 1–3 exercises.
4. **Tuning models:** only once aggregate data is large enough to be meaningful.

**Cost reality:** R&D-1 is mostly engineering time. R&D-2's true cost is **data collection, labeling, and ongoing evaluation**, not model code — budget for that or don't start it.

---

## 10. Testing

- **R&D-1:** fixture clips with known rep counts/tempos; assert accuracy bounds; test low-light/bad-angle degradation returns low confidence rather than wrong numbers.
- **R&D-2:** held-out test set with subgroup slices; precision/calibration gates enforced in CI before any model promotion.
- **Isolation test:** disabling the entire vision service leaves the training app fully functional (no hard dependency).
- **Privacy test:** verify no raw frames are persisted/transmitted in the default on-device path.

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **Privacy claim is reframed** from "architecturally guaranteed" to "policy + tested default path,"
  backed by a hard CSP/runtime egress block on the vision path. Legal classification of stored pose
  keypoints under BIPA / GDPR Art. 9 (plausibly biometric/special-category) is required *before* storing
  them, with a DPIA and explicit consent/withdrawal/retention for opt-in training-data contributions.
  See **ADR-008**. [L6-8]
- **R&D-2 (learned fault detection) is explicitly out of MVP scope** and marked "requires separate
  funding + a named data/bias budget" — it must not be used as a differentiator in the business
  narrative while unfunded. The bias audit is defined operationally (named owner, benchmark set,
  subgroup taxonomy via FST/body-size/sex/equipment/lighting, numeric parity threshold as a CI gate)
  before any model ships. [L6-9]
- **Coaching cues** carry the same credentialed-review gate and an "informational, not coaching"
  disclaimer (negligent-instruction exposure independent of the prescription path). [L6-M4]
