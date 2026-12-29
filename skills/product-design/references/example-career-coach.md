# Worked Example — AI Career Coach for New Grads

**Product type:** AI (Generative LLM + retrieval)
**Industry:** Consumer edtech / career services
**User:** US college new graduates
**Timeline:** 6-month MVP

A fully worked walk-through for a B2C AI product with a long-lag North Star (job placement takes months).

---

## Step 1 — Clarifications

- **AI type**: Generative (LLM for recommendations + explanations) with retrieval grounding
- **Customer segment**: B2C direct, with potential B2B through universities/employers later
- **Scope**: US, English-only at launch
- **Business goal framework**: HEART (Activation + Task success — the task is "get a job")
- **Timeline**: 6-month MVP
- **Build vs buy**: standalone product (not extending LinkedIn / Coursera)

## Step 2 — Assumptions

- Standalone product, not a feature
- B2C with free + premium tiers
- US English-only at launch
- 6-month MVP goal: prove the Coach model works before scaling

## Step 3 — Problem statement

> We are focusing on an **AI Career Coach** that helps **US new grads** located in **the US** to **land a job in their target field** by moving **90-day interview rate from ~5% (baseline from generic career services) to ~15%** within **1 cohort cycle (6 months)**.

## Step 4 — Pick a user type

Four options:
- **New grads** ← **pick this one** — clean slate, often lack clarity on market landscape and emerging skills; cleanest cohort to measure
- Mid-level professionals
- Senior professionals switching careers
- Companies helping employees grow (B2B)

**Why new grads**: highest need (lowest substitute options), cleanest measurable cohort (clear signal of placement success), and the pain is acute and time-boxed (they graduate once).

## Step 5 — Pain points

1. Given a career goal, how do they get on the path?
2. **What new skills are hot in the market, and how do they learn them?** ← **pick this one** (plus skill-plan execution)
3. How do they get interview-ready on existing skills?
4. Which geography / city to target?
5. Who do they trust for career advice?

**Why #2**: hundreds of thousands of grads enter the market every year and most lack both career clarity AND a credible training plan. Highest reach × highest leverage.

## Step 6 — Hypothesis (delegated to `hypothesis-sharpener`)

> If we give a **US new grad** a **personalized role recommendation + 12-week skill plan + 5 mock interviews within 7 days of signup**, they will **complete the plan and apply for roles**, moving **90-day interview rate from ~5% to ~15%**, without degrading **plan abandonment rate (must stay ≤40%)** or **recommendation hallucination rate (must stay <2%)**.

**Testable via**: cohort study — Coach users vs holdout group using traditional career resources, matched by school, major, GPA band.

## Step 7 — Solutions

| Solution | User Impact | Effort | Risk | MVP? |
|---|---|---|---|---|
| **Personalized Coach** — role + plan + mock interviews | High — maps directly to placement NS | Medium (LLM + partner APIs) | Medium (hallucination) | ✅ Phase 1 |
| **Personalized Planner** — broader skill→role→path mapping without coaching | Medium — glorified recommender | Low | Low | Phase 2 |
| **Peer Community** — grads coaching grads | Medium — cold-start problem | Low | Medium (quality) | Phase 3 |

**MVP decision**: ship **Personalized Coach**. Maps directly to the North Star. Compounds through completed plans + mock interviews.

## Step 8 — MVP definition + metrics

**Inputs:**
- Resume (uploaded)
- Current qualifications + areas of interest
- Location constraints + timeline + budget for paid courses

**Outputs:**
- 1 primary role recommendation with evidence (why this role, market demand, salary range)
- 12-week structured skill plan with 3 milestones
- Weekly check-ins + progress tracking
- Mock interview access (via partner — Pramp)

**Happy path:**
1. Grad uploads resume + completes 2-min quiz on interests/goals/constraints
2. Gets plan in 60 seconds with explanation of why this role
3. Grad completes week-1 milestone, gets positive reinforcement
4. Grad schedules mock interview via integrated partner
5. Grad progresses through plan, lands real interview by week 10
6. Grad reports job offer back, feeding eval loop

**Unhappy paths:**
- Grad gets linked to unrelated courses → confidence scoring on recommendations; user can override and system learns
- Unable to schedule mock interview → fallback to AI-powered mock interview with voice + feedback
- AI recommends unrealistic role for background → human career counselor escalation if confidence < threshold
- Grad abandons plan after week 2 → re-engagement flow, offer to re-personalize or scope down

**Risks:**
- **Hallucinated career advice** — model recommends role that doesn't exist or misstates salary → *mitigation*: ground every claim in verified data (BLS, LinkedIn Economic Graph, verified job postings); citations required
- **Trust collapse from one bad recommendation** → *mitigation*: confidence scoring, human escalation for low-confidence, "report this" affordance prominent
- **PII** — resumes contain address, DOB, past employers → *mitigation*: redaction before LLM calls, encrypted storage, clear retention policy
- **Cold start** — no success stories at launch → *mitigation*: seed with 50 pilot users, publish case studies before broad launch
- **Model drift** as job market shifts → *mitigation*: monthly re-training on fresh market data
- **Integration risk** — Pramp / LinkedIn Learning partnerships delay → *mitigation*: abstraction layer, 2+ options per integration category

### Metrics (delegated to `metrics-architect`)

**North Star:** Successful placements via Coach within 12 months (placed in a role within the recommended career path)

**Leading indicators** (because the NS has a 6–12 month lag):
| Horizon | Metric | Target |
|---|---|---|
| Day 7 | Activation — plan created + first learning module started | 50% of signups |
| Day 30 | 50% of plan milestones hit + ≥1 mock interview completed | 30% of activated |
| Day 60 | ≥1 real interview scheduled | 15% of activated |
| Day 90 | First offer received | 5% of activated |

**Guardrails:**
| Metric | Halt threshold |
|---|---|
| Plan abandonment rate | > 40% |
| Hallucination rate (automated check) | > 2% |
| Low-confidence escalation rate | > 30% (signals low trust) |
| Latency for plan generation | > 60s |

**Counter-metrics:**
| Metric | Watch for |
|---|---|
| Role diversity across users | NS up but 90% of grads recommended same 3 roles = narrow recommendation |
| Salary realism | NS up but offered salary < recommended range by > 25% = unrealistic recommendations |

**Diagnostic:**
- Plans created, courses completed per plan, mock interviews per user, abandonment reason (self-report)

## Step 9 — AI Evals (delegated to `ai-eval-designer`)

**What "good" looks like**: role recommendations match a career-coach expert panel 80% of the time; plan quality rated "would recommend" by SMEs 75% of the time; hallucination rate < 2%.

**Offline evals:**
- **Role recommendation quality**: 20 career coaches grade 500 sample recommendations (skill fit, realism, compensation accuracy, market demand) — target 80% expert agreement
- **Plan quality**: same panel grades 100 generated plans — target 75% "would recommend to a mentee"
- **Hallucination**: automated check on every claim with required citation — target <2%
- Slicing: by major, by school tier, by career goal cluster

**Online evals:**
- Plan completion rate bucketed by recommendation confidence
- Self-reported first-recommendation satisfaction (5-point scale)
- Human-escalation request rate
- 6-month placement rate vs holdout (gold-standard measure)

**Guardrails:**
- Confidence thresholds — below threshold, defer to human career counselor
- Prompt injection / adversarial resume testing in pre-launch QA
- Bias audit — recommendations sliced by demographic, flag if disparate

**Rollout gates:**
1. Shadow mode — plans generated internally, reviewed by SME, not shown to users (2 weeks)
2. Pilot — 50 hand-selected grads (4 weeks)
3. 1% rollout (1 week)
4. 10% (2 weeks)
5. 50% (2 weeks)
6. 100%

---

## Final summary

- **Mission:** Help US new grads land a job in their target field
- **North Star:** Successful placements via Coach within 12 months
- **Target user:** US new grads (clearest cohort, acute time-boxed pain)
- **MVP:** Personalized Coach — role rec + 12-week plan + mock interviews
- **Risks (mitigated):** Hallucination (citations + confidence), trust (escalation path), privacy (PII redaction), cold start (seed cohort)
- **Success metrics:** NS 12-month placements, 7/30/60/90-day leading indicators, plan abandonment counter-metric
- **Why this wins:** Highest-need cohort, clearest measurement, compounding value through completed plans; Phase 2 expands to Planner for self-serve + B2B through universities
