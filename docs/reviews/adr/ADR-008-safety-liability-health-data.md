# ADR-008: Safety, liability & health-data model

**Status:** Proposed (adversarial review, 2026-06-26)
**Resolves:** L6-6 (Critical), L6-5, L6-7, L6-8, L6-10, L6-M1, L6-M2 (High), L6-9, L6-M4, L6-M6 (Medium)
**Affects:** `docs/specs/progressive-overload.md`, `docs/specs/variation-substitution.md`,
`docs/specs/ml-form-check.md`, `docs/planning/Technical-Architecture.md` §7, onboarding (F-001)

## Context

The app automatically instructs users to add load (and autoregulation actively pushes harder on a
"good day"), with a single self-reported pain toggle as the only safety gate and no consult-a-
professional nudge anywhere on the load-increase path — it appears only after pain is already reported
(L6-6, Critical). Pain-driven substitution offers no "stop and rest / get assessed" option and is
framed for retention ("keeps training"), with the disclaimer living in UI prose, not the engine spec
(L6-7). The data collected (injuries, per-set pain, body weight, future pose keypoints) is health-
adjacent / special-category, but is labeled "minimal PII" with an undefined export format, no lawful
basis, no ToS, and no Privacy Policy (L6-10). There is no age gate though the GTM targets a teen-heavy
audience (L6-M1), no assumption-of-risk waiver (L6-M2), and the on-device-ML privacy claim is a policy,
not an enforceable property, while stored keypoints may be regulated biometrics (L6-8).

## Decision

**Safety (gate before any prescriptive advice ships):**
1. Onboarding **health screening + click-through assumption-of-risk waiver + ToS/EULA** (acknowledged,
   not a footer) — a launch blocker.
2. Surface a **decision-point safety framing on every load-increase prescription** (not only on pain),
   e.g. a persistent "increase only if form held; stop if it hurts" cue.
3. **Autoregulation OFF by default for beginners**; gate the "good-day micro-bump" behind experience.
4. **Pain offers STOP/rest as a first-class option**, not only a swap; pin the disclaimer + professional
   nudge **into Spec 05** (and progression spec), and remove retention framing from safety copy.
5. **Credentialed S&C sign-off gate** on contraindication / joint-stress tags and coaching cues before
   they drive any swap or are shown (L6-5, L6-M4).

**Health data & privacy:**
6. Reclassify the data as **health-adjacent / special-category**; write a data-handling spec: per-field
   classification, lawful basis (consent for health data), retention, machine-readable export (Art. 20),
   deletion propagation (incl. backups/analytics/training-data).
7. **Age gate** (DOB / 18+ attestation; block or parental-gate under-18) — COPPA/GDPR-child.
8. **Vision feature:** treat on-device as policy + a hard CSP/egress block + tested default path, not an
   architectural guarantee; legal classification of keypoints under BIPA/GDPR Art. 9 *before* storing
   them; DPIA. Keep R&D-2 explicitly out of scope until a real data/bias budget exists (L6-8, L6-9).
9. **Sub-processor DPAs** (Supabase/Neon/Vercel/Sentry) + a breach/incident-response runbook (L6-M6).

## Consequences

- Adds legal/compliance work as explicit launch blockers — appropriate for a product that prescribes
  physical loading and stores health data. Legal review is required before prescriptive advice ships.
- Some friction is added to onboarding (waiver, age, screening); justified by the liability exposure.
