# Worked Example — AI Smart Basket for Grocery

**Product type:** AI (LLM + computer vision + recommendation)
**Industry:** Retail / grocery (B2C, large chain)
**User:** Loyalty-program in-store shoppers
**Timeline:** 6-month MVP

A fully worked walk-through for a hybrid online + in-store AI product. Each solution tagged with *why AI vs rules* — the pushback interviewers and execs almost always ask.

---

## Why this is an AI problem (not a traditional product problem)

The grocery experience has three characteristics that make AI the right tool:

1. **High variance per user** — every shopper has different budget, household, diet, taste. Rules can't scale personalization to millions of households; recommendations can.
2. **Perishable + time-sensitive signals** — freshness changes hourly, inventory shifts constantly, prices fluctuate weekly. Traditional merchandising can't react at that cadence; a model refreshed daily can.
3. **Unstructured intent** — *"help me cook for the week"* is a natural-language request a rules engine can't handle; an LLM can.

Without AI you'd need 10,000 hand-coded merchandising rules that go stale the moment seasonality shifts.

## Step 1 — Clarifications

- **AI type**: Generative (meal planning via LLM) + predictive (freshness forecasting) + recommendation (substitutions)
- **Customer segment**: Loyalty-program shoppers, in-store (70%+ of produce sales) as primary channel
- **Scope**: Large US grocery chain
- **Assets available**: Loyalty program with 2+ years of transaction history per user, mobile app, in-store Wi-Fi
- **Business goal**: Retention + trip frequency (not just AOV — gameable with upsells)
- **Timeline**: 6-month MVP
- **Competition**: Instacart, Amazon Fresh, Walmart app, regional chains

## Step 2 — Assumptions

- Large US traditional grocery chain (Kroger-scale)
- Both in-store and online, with in-store as the dominant channel
- Loyalty program + app exist with 2+ years of per-user transaction history
- Business goal: retention + trip frequency
- 2-quarter MVP, English-first

## Step 3 — Problem statement

> We are focusing on an **AI Smart Basket + Freshness Signals** that helps **loyalty-program shoppers** located in **US metros** to **plan weekly shopping with less friction and more freshness confidence** by moving **trip frequency from 3.2 → 4.0 visits per month** within **1 quarter of rollout**.

## Step 4 — Pick a user type

Three options:
- **In-store loyalty shoppers** ← **pick this one** — biggest segment, highest revenue, AI hasn't touched this experience; online already has personalization
- Online grocery shoppers (growing, but smaller)
- Diet-specific / habitual shoppers (niche, high LTV — Phase 2)

## Step 5 — Pain points

In-store shopper pains:
1. **Can't tell what's actually fresh today** — labels show "best by," not "picked today" vs "sitting 4 days" ← **pick this**
2. **Inflation + unclear value** — hard to hit a weekly budget without guesswork ← **and this**
3. Wayfinding in a 60,000 sqft store
4. Meal planning overhead
5. Substitutions when stocked-out

**Why 1 + 2**: both compound across every trip, both are uniquely solvable with AI, and both directly move trip frequency + loyalty.

## Step 6 — Hypothesis (delegated to `hypothesis-sharpener`)

> If we give **loyalty-program in-store shoppers** a **weekly AI-generated meal plan + budget-optimized produce list + in-store freshness signals via the app**, they will **shop with the plan and trust freshness predictions**, moving **trip frequency from 3.2 → 4.0 visits per month** and **6-month retention from 65% → 75%**, without degrading **average basket size (must not drop >10%)** or **produce return rate (must stay ≤3%)**.

## Step 7 — Solutions

| Solution | What it does | Why AI (vs rules) | MVP |
|---|---|---|---|
| **Smart Basket Planner** | *"$120/wk, family of 4, mostly vegetarian"* → produce + pantry list + 3 meal suggestions, prioritized by what's freshest | Turns NL intent into per-SKU basket, personalized to purchase history. Combinatorial space too large for rules | ✅ v1 |
| **In-Store Freshness Signals** | App shows "picked today" / "shelf age 2 days" badges per SKU | CV on intake + supply-chain fusion. No rule captures harvest + transport + shelf age + category decay | ✅ v1 |
| **Smart Substitutions** | When item is stocked-out, personalized sub (not generic "closest match") | Learns individual user preferences; rules treat all users identically | v2 |
| **Wayfinding + AR** | In-store map by list, AR overlay on camera | Routing is deterministic, but AR item recognition + personalized route ordering (walking speed, cold-items-last) needs ML | v2 |
| **Dietary-aware cart** | Allergen + diet filters at scan; meal plan auto-adjusts for keto/diabetic/kosher | NL diet-intent parsing + nutrition reasoning across 40K-SKU catalog. Rules get swamped | v3 |

**MVP decision**: **Smart Basket Planner + Freshness Signals** together. Solves top two prioritized pains, they reinforce each other (plan uses freshness to pick items), and both are impossible without AI.

## Step 8 — MVP definition + metrics

**Inputs:**
- Loyalty ID → 2-year purchase history
- NL preference input ("$X/wk, N people, dietary constraints, avoid X")
- Live inventory + pricing + freshness signals
- Store layout for selected store

**Outputs:**
- 5-meal weekly plan
- Produce + pantry list with suggested quantities
- Freshness badges per SKU
- Budget total with per-category breakdown

**Happy path:**
1. Shopper opens app Sunday, sees 5-meal plan + produce list optimized for budget and freshness
2. Accepts with 1 tap → list syncs to in-store wayfinding
3. In store, app shows "picked today" badges on recommended items
4. Shopper scans items; plan auto-adjusts if something's out of stock
5. Checkout: basket matches plan; loyalty points awarded for plan completion

**Unhappy paths:**
- Plan recommends out-of-stock item → real-time inventory sync + substitution; if no good sub, drop item and rebalance plan
- Freshness prediction wrong → user reports via app; model retrains weekly; proactive refund if repeated
- Shopper hates recommended meal → one-tap "skip" that teaches the model
- New user with no purchase history → onboarding quiz for dietary + budget; default to high-rated plans

**Risks:**
- Hallucinated recommendations (product doesn't exist, wrong price) → *mitigation*: ground all recs in live inventory + pricing; SKU-level citations
- Bias toward high-margin items → *mitigation*: explicit fairness evals; user-value is the optimization target, not GM%; audit recs for category skew
- Privacy — grocery data reveals income, family size, health → *mitigation*: on-device personalization where possible; explicit opt-in; no sale to CPG partners without consent
- Cold-start — new user with no history → *mitigation*: onboarding quiz + household input; seed plans from similar households
- Model drift — seasonal produce + inflation shift weekly → *mitigation*: weekly retraining; freshness and price signals daily
- Business-model risk — too-good budget optimization cuts basket size → *mitigation*: optimize for trip frequency + retention (LTV), not single-trip AOV

### Metrics (delegated to `metrics-architect`)

**North Star:** Trip frequency per loyalty customer (visits per month) — tied to revenue and retention, not gameable like MAU

**Leading indicators:**
| Horizon | Metric | Target |
|---|---|---|
| Day 7 | % of loyalty users generating ≥1 plan | 25% |
| Day 30 | % completing ≥3 weekly plans | 15% |
| Day 60 | Basket-to-plan match rate (actual purchases match plan) | ≥70% |
| 90 days | Produce category share of basket | +5% absolute |

**Guardrails:**
| Metric | Halt threshold |
|---|---|
| Average basket size | Drop > 10% |
| Produce return rate | > 3% |
| App crash rate | > 1% |
| Plan generation latency p95 | > 5s |

**Counter-metrics:**
| Metric | Watch for |
|---|---|
| Category concentration in recommendations | NS up but 80% of recs are same 50 SKUs = narrow recommender |
| CPG-partner-paid-placement share | NS up but recs skew toward paid placements = corrupting the plan |

## Step 9 — AI Evals (delegated to `ai-eval-designer`)

**What "good" looks like**: plan rated "I'd recommend" by dietitian + chef panel 80% of the time; budget adherence within 5% on 90% of plans; freshness prediction AUC ≥ 0.85; hallucination rate < 1% (grocery has zero tolerance).

**Offline evals:**
- **Plan quality**: 20-person panel (dietitians + chefs) grades 500 sample plans (nutrition, variety, feasibility, realism) — target 80%
- **Budget adherence**: simulated plans scored against stated budget — target within 5% on 90% of plans
- **Freshness prediction**: predicted vs actual quality at checkout — target AUC ≥ 0.85
- **Hallucination**: SKU and price accuracy — target <1%
- Slicing: by household size, by budget band, by dietary restriction

**Online evals:**
- Plan acceptance rate
- Basket-to-plan match rate
- Post-trip NPS (users with plan vs without)
- Return rate on predicted-fresh items

**Guardrails:**
- No recommending expired or near-expired items
- Bias audits — do recs skew toward high-margin items? Flag if yes.
- Daily reconciliation between recommended SKUs and live inventory

**Rollout gates:**
1. Shadow mode — plans generated for 1,000 loyalty users, not shown; compare to actual behavior (2 weeks)
2. 1 pilot store (4 weeks)
3. 10 stores (4 weeks)
4. 50 stores (4 weeks)
5. 100% of chain

Kill switch: PM on-call, feature flag, fallback to legacy app in <2 min.

---

## Final summary

- **Mission:** Improve the in-store grocery experience for loyalty shoppers through AI-native personalization
- **North Star:** Trip frequency per loyalty customer per month
- **Target user:** In-store loyalty shoppers (biggest segment, AI-untouched)
- **MVP:** Smart Basket Planner + In-Store Freshness Signals
- **Risks (mitigated):** Hallucination (live inventory grounding), bias (fairness evals), privacy (opt-in + on-device), business model (LTV optimization)
- **Success metrics:** 3.2 → 4.0 visits/month, 70% basket-to-plan match, basket size counter-metric
- **Why this wins:** Solves pains impossible to solve without AI; in-store is the biggest segment and AI-untouched; same architecture extends to subs (v2) and dietary (v3)
