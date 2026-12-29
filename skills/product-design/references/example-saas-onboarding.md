# Worked Example — B2B SaaS Onboarding Checklist (Conventional)

**Product type:** Conventional (non-AI)
**Industry:** B2B SaaS (project management tool)
**User:** Admin at a mid-market company signing up for a trial
**Timeline:** 1-quarter MVP

A fully worked walk-through of a conventional product — no AI, no evals. Shows how the design flow applies when the problem is activation and the lever is UX + workflow, not machine learning.

---

## Step 1 — Clarifications

- **Product type**: Conventional (no AI)
- **Customer segment**: Mid-market companies (50–500 employees) starting a trial
- **Scope**: English-only, US + Canada + UK at launch
- **Business goal framework**: AARRR (Activation specifically)
- **Timeline**: 1-quarter MVP
- **Resources**: assume no constraint
- **Load `conventional-branch.md` — no AI-specific additions apply**

## Step 2 — Assumptions

- Self-serve trial funnel (not sales-led)
- 14-day trial with credit card not required
- Admin user signs up first and invites teammates
- Business goal: convert trials to paid plans
- No changes to pricing or sales process in this MVP

## Step 3 — Problem statement

> We are focusing on a **guided onboarding checklist** that helps **admins at mid-market companies** located in **US / Canada / UK** to **reach activation within the 14-day trial** by moving **trial-to-paid conversion from 8% → 15%** within **1 quarter of rollout**.

## Step 4 — Pick a user type

Three personas in the trial funnel:
- **Admin** ← **pick this one** — signs up first, controls team invites, makes the buying decision, highest leverage on conversion
- Teammate invited by admin
- Decision-maker (CFO/VP) who approves the purchase

**Why admin**: controls the activation path. If the admin doesn't complete setup, no teammate ever logs in. Highest leverage on the North Star.

## Step 5 — Pain points

Admin pain points during 14-day trial:
1. **Unclear what to do first** ← **pick this one** — lands on empty state, doesn't know the "aha moment" sequence
2. **Setup friction** — integrations, team invites, project import
3. **Doesn't experience core value** — bounces before seeing the product actually working
4. **No path to purchase** — likes it but doesn't know how to buy
5. **Teammates don't log in** — admin invites but nobody adopts

**Why #1**: root cause of #3 and #5. If the admin knows what to do and why, downstream pains resolve. Classic activation lever.

## Step 6 — Hypothesis (delegated to `hypothesis-sharpener`)

> If we give **admins** a **5-step guided onboarding checklist that appears on first login and persists until completed**, they will **reach the "project created + teammate invited + 1 task completed" activation moment within 3 days**, moving **trial-to-paid conversion from 8% → 15%** within **1 quarter of rollout**, without degrading **time-to-first-project (must stay ≤10 min)** or **unsubscribe rate (must stay ≤3%)**.

**Testable via**: A/B test. Control = existing empty-state. Treatment = checklist. 8-week test, 10K trial signups per arm.

## Step 7 — Solutions

| Solution | Impact | Effort | Risk | MVP? |
|---|---|---|---|---|
| **5-step checklist** on first login, dismissible but persistent | High — directly guides to activation | Low | Low (cosmetic change) | ✅ Phase 1 |
| **Interactive product tour** with tooltips | Medium — tours are notoriously skipped | Medium | Medium (annoying overlays) | Phase 2 (if checklist works) |
| **In-app concierge chat** with CS | High — but doesn't scale | High (staffing) | Low | Not MVP |
| **Email drip** reinforcing checklist | Medium — supports but doesn't replace in-app | Low | Low | ✅ Bundled with Phase 1 |

**MVP decision**: **5-step checklist + supporting email drip**. Low effort, directly addresses the picked pain, measurable via A/B.

## Step 8 — MVP definition + metrics

**Inputs:**
- User signup event + role (admin vs teammate)
- Product usage events (project created, teammate invited, task created, integration connected)
- Trial expiration date

**Outputs:**
- Persistent checklist widget (bottom-right) with 5 steps:
  1. Create your first project (2 min)
  2. Invite your team (1 min)
  3. Create your first task (30 sec)
  4. Connect Slack (optional, 1 min)
  5. Upload your first file (optional, 30 sec)
- Progress bar + estimated time per step
- "Why this step matters" tooltip per item
- Dismissible, but reappears if admin returns and still incomplete

**Happy path:**
1. Admin signs up, lands in empty product
2. Checklist appears bottom-right with step 1 highlighted
3. Admin completes step 1 → progress bar advances → next step highlighted
4. Over 3 days, admin completes all 5 steps
5. Day 7: "You've activated. Here's what your team can do next" email
6. Day 12: "Your trial ends in 2 days. Upgrade here" → converts

**Unhappy paths:**
- Admin dismisses checklist → persistent "resume setup" button in top nav
- Admin invites team but no one logs in → day-3 nudge email to admin with teammate-specific reminders
- Admin completes 5 steps but doesn't convert → day-10 upgrade prompt with ROI calculator
- Admin ignores everything → day-13 "last chance" email + special offer

**Risks:**
- **Checklist feels patronizing to power users** → *mitigation*: "skip for experienced users" option on day 1
- **Activation ≠ conversion** — users might activate and still churn on price → *mitigation*: pair with pricing experiment in Phase 2
- **Cannibalization of other upsell surfaces** → *mitigation*: measure overall paid conversion, not just checklist-attributed
- **Checklist maintenance burden** — product changes outdate the steps → *mitigation*: feature-flag per step, named owner

### Metrics (delegated to `metrics-architect`)

**North Star:** Trial-to-paid conversion rate

**Leading indicators:**
| Horizon | Metric | Target |
|---|---|---|
| Day 1 | % of admins who see the checklist | 95% |
| Day 3 | % of admins who complete ≥3 steps | 50% |
| Day 7 | % of admins who complete all 5 steps (activation) | 35% |
| Day 14 | Trial-to-paid conversion (NS proxy) | 15% |

**Guardrails:**
| Metric | Halt threshold |
|---|---|
| Time-to-first-project | > 10 min |
| Unsubscribe rate | > 3% |
| NPS of trial users | Drop > 5 points |
| Support ticket volume ("how do I dismiss this?") | > 50/week |

**Counter-metrics:**
| Metric | Watch for |
|---|---|
| Downgrade rate at 90 days | Conversion up but downgrade up = users activating but not getting long-term value |
| Expansion revenue 6 months | Conversion up but expansion flat = we got the wrong accounts to convert |

**Diagnostic:**
- Step-by-step drop-off (where do people stall?)
- Time between signup and each step
- Checklist dismissal rate

## Step 9 — Evals

**SKIP** — conventional product, no AI. Go straight to summary.

---

## A/B test design (replaces Step 9 for conventional products)

- **Hypothesis**: see Step 6
- **Design**: 50/50 random assignment of new trials, cluster by company_id to avoid teammate contamination
- **Sample size**: 10K trials per arm (powered to detect 3% absolute lift at 95% confidence)
- **Duration**: 8 weeks (enough for 14-day trials + 2 weeks of conversion signal)
- **Pre-registered success criterion**: ≥5% absolute lift in trial-to-paid, p<0.05
- **Pre-registered failure criterion**: any guardrail breach halts test
- **Decision rule**: if success → ship to 100%; if neutral → iterate on step sequence; if negative → kill

---

## Execution plan (3 phases for conventional)

| Phase | Weeks | Focus |
|---|---|---|
| **Initiation** | 1–2 | Lock PRD, instrument events, design email drip |
| **Build & Ship** | 3–6 | Build checklist + emails, launch A/B |
| **Post-launch** | 7–14 | Monitor A/B, iterate step sequence if needed, ship to 100% on win |

---

## Final summary

- **Mission:** Help admins activate during their 14-day trial so they convert
- **North Star:** Trial-to-paid conversion rate
- **Target user:** Admins at mid-market companies (highest leverage on activation)
- **MVP:** 5-step persistent checklist + supporting email drip
- **Risks (mitigated):** Cosmetic UX (low), activation ≠ conversion (pair with pricing in Phase 2), power-user annoyance (skip option)
- **Success metrics:** 8% → 15% conversion, 35% activation, time-to-first-project guardrail
- **Why this wins:** Lowest-effort highest-leverage change in the funnel; clean A/B measurement; sets up Phase 2 pricing experiments on an activated base
