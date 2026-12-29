# Worked Example — AI Earnings Planner for Uber Drivers

**Product type:** AI (Generative + predictive hybrid)
**Industry:** Consumer mobility / two-sided marketplace
**User:** Part-time rideshare drivers
**Timeline:** 6-month MVP

A fully worked walk-through of the 9-step flow for an AI product in a consumer-facing marketplace context.

---

## Step 1 — Clarifications

- **AI type**: Predictive (demand forecasting) + generative (natural-language plan)
- **Customer**: Drivers (supply side of the marketplace)
- **Scope**: US only
- **Business objective**: Retention + operational efficiency (balance marketplace supply)
- **Timeline**: 6-month MVP
- **Resources**: assume no constraint

## Step 2 — Assumptions

- AI product for Uber Rides (not Eats, not Freight)
- US market
- MVP within 6 months
- Hybrid AI (not pure LLM — demand forecasting is predictive, explanation is generative)

## Step 3 — Problem statement

> We are focusing on an **AI Earnings Planner** that helps **part-time rideshare drivers** located in **US metros** to **maximize earnings per shift** by moving **incremental earnings per active hour from $18 → $22** within **1 quarter of rollout**.

**Strategic context:** Uber is a two-sided marketplace. Supply (drivers) is the critical lever — rider demand exceeds driver supply in most US metros during peak hours. Helping drivers earn more → better retention → marketplace health.

## Step 4 — Pick a user type

Three driver personas:
1. **Full-time drivers** — strong demand intuition, know profitable areas, rich ride history
2. **Part-time drivers** ← **pick this one** — limited driving time, want to maximize earnings in available hours, largest cohort
3. **New drivers** — demand-unaware, don't know routes, need heavy onboarding

**Why part-time**: largest cohort, directly tied to marketplace supply, and the AI can create outsized value for them (full-time drivers already have intuition; new drivers need basic training before AI helps).

## Step 5 — Pain points

A part-time driver opens the app at 5 PM and asks: *Where should I go? Which rides should I accept? How much can I earn? Is it worth driving right now?*

1. **Earnings uncertainty** — unclear earnings potential, best locations, accept/decline decisions ← **pick this one**
2. **Lack of personalized guidance** — generic recommendations
3. **Decision overload** — constant choices about where to go, what to accept
4. **Competitor offerings** — Lyft and others
5. **Payout timing** — when and how earnings arrive

## Step 6 — Hypothesis (delegated to `hypothesis-sharpener`)

> If we give **part-time drivers** a **personalized, confidence-scored earnings plan at session start**, they will drive to higher-demand zones and accept higher-value rides, moving **incremental earnings per active hour from $18 → $22 within one quarter of rollout**, without degrading **rider wait time (must stay ≤4 min)** or **cancellation rate (must stay ≤8%)**.

**Testable via**: A/B test, control group gets existing UI, treatment group gets the planner. 4-week duration, 10K drivers per arm.

## Step 7 — Solutions

| Solution | User Impact | Effort | Risk | MVP? |
|---|---|---|---|---|
| **AI Earnings Planner** — "I have 4 hrs, I'm at X, maximize earnings" | High — directly answers "where/when/how much" | Medium (demand forecast + ranking) | Medium (hallucination) | ✅ Phase 1 |
| **Real-time AI Copilot** — "demand rising in zone X, drive 20 min" | High, real-time | High (latency, safety while driving) | High (safety) | Phase 2 |
| **Earnings Coach** — longitudinal coaching over weeks | Medium — long feedback loop | Medium | Low | Phase 3 |

**MVP decision**: ship the **AI Earnings Planner** first. Delivers North Star most directly, is asynchronous (safer than in-drive copilot), and generates ground-truth data needed to train the Copilot later.

## Step 8 — MVP definition + metrics

**Inputs:**
- Driver location + available hours + optional preferences (stay close to home, avoid airports)
- Historical demand data per zone per hour
- Driver's past ride history + preferences
- Current traffic + event data (sports games, concerts)

**Outputs:**
- Recommended start zone
- Suggested route through demand hotspots
- Recommended end zone (near home if preferred)
- Forecast earnings range with confidence score
- "Why this plan" explanation (plain English)

**Happy path:**
1. Driver opens app, taps "Plan my shift"
2. Enters available hours, current location, optional preferences
3. AI returns ranked plan in <3 seconds with confidence score
4. Driver accepts; app sets first waypoint
5. During shift, driver sees progress vs forecast
6. At end of shift, actual earnings meet/exceed forecast range
7. Driver gives thumbs-up, feeding the eval loop

**Unhappy paths:**
- Chatbot load error → fall back to legacy UI with banner
- Confidence < 70% → suppress plan, show raw demand heatmap
- No historical data (new driver) → use cohort baseline + onboarding flow
- Latency > 10s → timeout with fallback

**Risks:**
- Hallucination — plan recommends non-existent zones → **mitigation**: RAG grounded in live zone data, confidence floor
- Safety — plan creates unsafe driving behavior → **mitigation**: no in-drive copilot in MVP, only pre-shift planning
- Trust — drivers must trust before following → **mitigation**: show confidence, explain reasoning, track accuracy transparently

### Metrics (delegated to `metrics-architect`)

**North Star:** Incremental earnings per active hour for drivers using the Planner

**Leading indicators:**
| Horizon | Metric | Target |
|---|---|---|
| Day 1 | % of drivers who generated ≥1 plan | 30% of eligible |
| Day 7 | % who generated ≥3 plans | 20% |
| Day 30 | Plan acceptance rate (accepted vs viewed) | ≥60% |
| Day 60 | Forecast accuracy (actual vs predicted earnings, within range) | ≥75% |

**Guardrails:**
| Metric | Halt threshold |
|---|---|
| Rider wait time | > 4 min p50 |
| Cancellation rate | > 8% |
| Driver app crash rate | > 1% |
| Latency p95 for plan generation | > 5s |

**Counter-metrics:**
| Metric | Watch for |
|---|---|
| Driver retention 30d | NS up but retention down = short-term earnings boost burning out drivers |
| Rider NPS | NS up but rider NPS down = drivers skipping low-value riders |

## Step 9 — AI Evals (delegated to `ai-eval-designer`)

**What "good" looks like**: forecast within 15% of actual earnings 80% of the time; no safety incidents; drivers trust the plan (≥4/5 satisfaction).

**Offline evals:**
- Gold set: 500 historical shifts with known outcomes
- Metrics: forecast accuracy (MAPE), zone ranking NDCG, calibration of confidence scores
- Targets: MAPE ≤ 15%, NDCG@3 ≥ 0.85, confidence calibration within 10%
- Slicing: by metro, time of day, driver tenure

**Online evals:**
- Live acceptance rate
- Live forecast accuracy (post-shift actual vs predicted)
- Driver feedback (thumbs up/down per plan)
- Weekly SME review of 50 random plans

**Hallucination monitoring:**
- Auto-flag plans referencing zones not in current zone catalog
- Auto-flag earnings forecasts > 2x historical driver max
- User-reported "wrong" surfaced in-app

**Rollout gates:**
1. Shadow mode (2 weeks) — plan generated but not shown; compared to post-hoc optimal
2. 1% drivers (1 week)
3. 10% (2 weeks)
4. 50% (2 weeks)
5. 100%

Kill switch: PM on-call, LaunchDarkly flag, falls back to legacy in <2 min.

---

## Final summary

- **Mission:** Help part-time drivers maximize earnings with low effort and uncertainty
- **North Star:** Incremental earnings per active hour
- **Target user:** Part-time drivers (largest cohort, most AI leverage)
- **MVP:** AI Earnings Planner — pre-shift personalized plan with confidence score
- **Risks (mitigated):** Hallucination (RAG + confidence floor), safety (no in-drive), trust (transparency)
- **Success metrics:** $18 → $22/hr, 60% plan acceptance, rider wait time guardrail held
- **Why this wins:** Highest-leverage marketplace intervention; generates data for Copilot (Phase 2); directly scales to the North Star
