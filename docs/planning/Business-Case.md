# Business Case & Use Cases — "Overload"

**Status:** Draft v1
**Framing:** Solo builder shipping an MVP, with a path to a small product business
**Companion to:** [PRD](PRD.md), [Technical Architecture](Technical-Architecture.md), [UI/UX Spec](UIUX-Spec.md)

---

## 1. The opportunity in one paragraph

The fitness-app market is saturated with two extremes: static influencer programs that never adapt, and "AI" generators that change exercises so freely you can't track progress. The gap between them — **a plan stable enough to measure but adaptive enough to keep working** — is exactly the job real intermediate lifters need done. Overload targets that gap with explainable, rule-based progression. The wedge is trust: the user always sees *why* the plan changed, which neither extreme offers.

---

## 2. Market context

- **Why now:** RIR-based autoregulation has gone mainstream in the lifting community (the audience already speaks this language), and the tooling to ship a polished full-stack web app solo (Next.js + Vercel + managed Postgres) has never been cheaper or faster.
- **Reference point:** influencer fitness apps prove people will pay for *good programming*. Their weakness — the plan doesn't change — is Overload's entire reason to exist.
- **Category:** "adaptive strength training," sitting between rigid program apps and generic workout-logger apps. Loggers track; program apps prescribe; Overload does both *and closes the loop between them.*

---

## 3. Differentiation

| | Static program apps | "AI generator" apps | Plain loggers | **Overload** |
|---|---|---|---|---|
| Structured periodized plan | ✅ | ⚠️ inconsistent | ❌ | ✅ |
| Adapts to performance | ❌ | ⚠️ randomly | ❌ | ✅ rule-based |
| Progress is measurable | ✅ | ❌ | ✅ | ✅ (anchors held stable) |
| Explains *why* it changed | ❌ | ❌ | ❌ | ✅ core feature |
| Avoids boredom | ❌ | ✅ (too much) | ❌ | ✅ (controlled rotation) |

The defensible moat isn't the algorithm (rules are copyable); it's the **product discipline** — controlled rotation + explainability + a well-curated exercise DB tuned over time with real usage data.

---

## 4. Use cases (concrete scenarios)

### UC-1 — Generate a first plan
*Intermediate lifter, hypertrophy, 12 weeks, 4 days/week, full gym, chest+shoulder priority.* App outputs an upper/lower split with the phase map and prescriptions. **Value:** instant credible plan, no spreadsheet.

### UC-2 — Log a workout fast
*Mid-session, between sets.* User sees target reps/load pre-filled from last time, taps actual reps, sets RIR on a slider, hits complete. **Value:** logging is faster than a notes app, so it actually happens.

### UC-3 — Receive an explained progression
*After bench: 10,10,10 @ RIR 2.* Next session prescribes +5 lb with the reason "all sets hit the top of the range at acceptable effort." **Value:** the user trusts the change because they understand it.

### UC-4 — Handle a stall
*Incline press fails two weeks running, RIR 0–1.* App reduces chest-pressing volume, holds load, swaps incline barbell → machine incline, flags a possible deload. **Value:** the plan reacts before the user quits in frustration.

### UC-5 — Work around pain
*User flags shoulder pain on overhead press.* App swaps to a same-pattern, lower-stability alternative and recommends professional input. **Value:** the user keeps training safely instead of abandoning the program.

### UC-6 — Beat boredom without losing the thread
*Week 5 rolls over.* Secondary lifts rotate; anchors stay. **Value:** variety where it helps, stability where it's measured.

### UC-7 — See progress
*End of block.* Estimated 1RM trending up, volume-per-muscle balanced, adherence 82%. App summarizes and offers to generate the next block. **Value:** visible payoff drives renewal.

---

## 5. Business model options

Pick one to start; the architecture supports all.

| Model | How it works | Pros | Cons |
|---|---|---|---|
| **Freemium (recommended)** | Free: generate + log + basic progression. Paid: analytics, variation engine, multi-block history, plan editor. | Low friction to try; the "wow" features (adaptation/analytics) are exactly what's worth paying for | Need enough free value to retain |
| Flat subscription | $5–10/mo, all features | Simple, predictable | Higher signup friction |
| One-time / lifetime | Pay once for a program block | No churn anxiety | Caps revenue; misaligned with ongoing-adaptation value |

**Recommendation:** freemium with a monthly sub for the adaptive/analytics tier. The adaptive engine *is* the premium value, and it compounds the longer someone uses it — which is exactly the behavior you want to monetize.

**Indicative pricing to test:** Free tier, then ~$7–9/mo or ~$60/yr for "Pro" (variation engine + full analytics + plan editor + unlimited block history).

---

## 6. Go-to-market (solo, low budget)

- **Wedge audience:** intermediate lifters who already use RIR and are frustrated by static apps. They congregate in lifting subreddits, YouTube comment sections, and fitness Discords.
- **Content as acquisition:** short posts/videos explaining *one* progression decision the app makes ("here's exactly when to add weight, and why"). The explainability feature doubles as marketing.
- **Launch surfaces:** a lifting-focused subreddit (follow self-promo rules), Product Hunt, a build-in-public thread documenting the engine. The "I built the adaptive logic, here's how" angle resonates with both lifters and builders.
- **Retention loop:** weekly progress summary email (re-engagement) + "your next block is ready" at program end (natural renewal moment).

---

## 7. Cost structure (solo MVP)

| Item | Early cost | Notes |
|---|---|---|
| Hosting (Vercel) | $0 → $20/mo | Free tier covers early; Pro when traffic grows |
| Database (Supabase/Neon) | $0 → ~$25/mo | Free tier fine for MVP |
| Auth | $0 | Auth.js self-hosted or Supabase included |
| Domain | ~$12/yr | — |
| Error monitoring (Sentry) | $0 → paid later | Free tier first |
| **Total to launch** | **~$0–15/mo** | The build is time, not cash |

The real cost is **your time** and the **curation of the exercise database** — that's the asset that makes substitutions good.

---

## 8. Key business risks

| Risk | Mitigation |
|---|---|
| Logging fatigue → users churn before seeing adaptive value | Make Phase 2 logging frictionless; surface the *first* explained progression as early as possible |
| Free tier too generous → no conversions | Gate analytics + variation engine (the compounding-value features) behind Pro |
| Liability around injuries | Disclaimer, pain→swap behavior, never diagnose; consult-a-professional nudges |
| Commoditization (rules are copyable) | Compete on curation, UX polish, explainability, and accumulated DB quality |
| Solo bandwidth | Ship Phases 1–3 only; resist nutrition/social scope creep until traction |

---

## 9. Validation plan (before over-investing)

1. **Smoke test the wedge:** a landing page describing "adaptive plan that explains itself" + waitlist. Measure signup intent from target communities.
2. **Concierge MVP:** for 10–20 early users, hand-run the progression decisions if needed to validate the *logic feels right* before fully automating edge cases.
3. **Phase 1–3 beta:** can people generate, log, and receive sensible explained progressions? Track week-4 retention (target >35%).
4. **Monetization test:** introduce Pro gating only after engagement metrics confirm the adaptive features are what people value.

---

## 10. What "success" looks like at each stage

- **MVP success:** users generate a plan, log ≥2.5 workouts/week, and view their next prescription — i.e., the loop closes.
- **Product-market fit signal:** week-4 retention >35% and unprompted "this actually adapts to me" feedback.
- **Business viability:** freemium conversion high enough that monthly Pro revenue covers infra with margin — modest, but real, for a solo operator.

---

## Adversarial Review Amendments (2026-06-26)

Adopted from the adversarial review (`docs/reviews/`). Cite register IDs; deeper decisions per ADR.

- **Freemium line & pricing** — resolve with the principle *the free tier must not close the adaptive
  loop on its own*; gate one clearly-adaptive hook as the conversion trigger (or move to flat sub).
  Justify $7–9 feature-for-feature vs ≥2 named incumbents (Overload is web-only, no video/nutrition).
  See **ADR-011**. [L6-2]
- **Moat** — drop "explainability as moat" framing (the doc concedes rules are copyable); name one
  defensible wedge (continuously-tuned substitution graph, switching-cost/history depth, or a niche) and
  quantify it; treat explainability as a trust/conversion feature. See **ADR-011**. [L6-1]
- **Time-to-value** — re-baseline the PMF signal off the W4 cliff (W8/W12) or engineer a day-1 projected
  aha; the differentiator is otherwise dormant in week 1. [L6-3]
- **Validation** — separate the two validity questions: a larger automated cohort (state the N/CI) for
  "does the loop retain?", and replaying the concierge's manual decisions through the actual engine for
  "does the logic match a coach?" — N=10–20 cannot read a 35% retention target. [L6-4]
- **Curation** — scope a *minimum viable catalog* for launch (e.g. 1–2 splits, full-gym + dumbbell-only,
  ~40–60 exercises) with credentialed S&C sign-off on contraindication/joint-stress tags as a gate, not
  aspirational breadth. See **ADR-008**. [L6-5]
- **GTM** — add CAC/LTV + at least one repeatable channel beyond launch-spike organic; decide
  deliberately how much engine logic to publish (transparency vs giving away the copyable asset);
  specify the email/retention system. [L6-12]
- **Monetization billing** — add a billing spec (Stripe/Paddle as merchant-of-record for PCI + tax),
  refund/cancellation policy, and fold processor fees into the margin math. [L6-M3]
