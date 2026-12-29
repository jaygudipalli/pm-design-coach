# Worked Example — Fintech Fraud Alert Feature (Conventional)

**Product type:** Conventional (non-AI — rules-based fraud scoring already exists upstream)
**Industry:** Consumer fintech (neobank / card issuer)
**User:** Primary cardholder
**Timeline:** 1-quarter MVP

A fully worked walk-through of a conventional product in a regulated consumer vertical. Shows how the design flow handles a feature where ML sits underneath but the PM work is pure product UX + workflow.

Note: the fraud *scoring model* is AI, but it's a pre-existing upstream service. The PM work here is designing the **alert and resolution experience** — pure product, not model work. This is a common "AI buried deep, product on top" pattern.

---

## Step 1 — Clarifications

- **Product type**: Conventional (consuming an existing upstream fraud model, not building one)
- **Customer segment**: Primary cardholder (not merchants, not banks)
- **Scope**: US customers, iOS + Android apps
- **Business goal framework**: HEART (Task success — quickly resolve a suspicious transaction) + Retention
- **Timeline**: 1-quarter MVP
- **Regulatory context**: Reg E (US consumer protections for electronic payments); PCI-DSS for card data
- **Load `conventional-branch.md`**

## Step 2 — Assumptions

- Fraud scoring model exists upstream (black-box to this product); we consume its output
- Alerts delivered via push notification + in-app
- Call-center backup exists for users who don't resolve in-app
- Business goal: reduce fraud losses AND reduce customer friction (both matter)
- 1-quarter MVP scope

## Step 3 — Problem statement

> We are focusing on an **in-app fraud alert resolution flow** that helps **primary cardholders** located in **the US** to **quickly confirm or deny a flagged transaction** by moving **time-to-resolution from 18 hours → under 2 hours** and **% of alerts resolved in-app from 30% → 70%** within **1 quarter of rollout**.

## Step 4 — Pick a user type

Three cardholder segments:
- **Primary cardholder** ← **pick this one** — receives the alert, makes the decision
- Authorized user on the account (receives alert but can't act)
- Account owner who doesn't carry the card (gets a reminder but not primary decision-maker)

**Why primary cardholder**: the only user who can resolve the alert. Others are copied in but not actionable.

## Step 5 — Pain points

Cardholder pain points when they get a fraud alert:
1. **Alert is ambiguous** — "Suspicious activity detected" without the transaction details ← **pick this one**
2. **Resolution requires calling** — 15+ min hold time
3. **Card gets blocked preemptively** — breaks a legitimate purchase
4. **No recourse if the alert was wrong** — card blocked, long path to unlock
5. **No context on why** — "we thought this was fraud but can't tell you why"

**Why #1**: root cause of call volume (#2) and frustration (#4, #5). If the user sees the transaction and the signal, they can self-resolve in seconds.

## Step 6 — Hypothesis (delegated to `hypothesis-sharpener`)

> If we give **primary cardholders** an **in-app alert showing merchant, amount, location, time, and two buttons ("Yes this was me" / "No this is fraud")**, they will **resolve the alert in-app within minutes**, moving **in-app resolution rate from 30% → 70%** and **time-to-resolution from 18h → <2h median** within **1 quarter of rollout**, without degrading **fraud catch rate (must stay ≥95%)** or **false-dismissal rate (must stay ≤5%)**.

## Step 7 — Solutions

| Solution | Impact | Effort | Risk | MVP? |
|---|---|---|---|---|
| **In-app alert + 2-button resolution** with transaction details | High — directly solves top pain | Medium | Low (if upstream fraud model is reliable) | ✅ Phase 1 |
| **SMS-based resolution** (reply YES/NO) | Medium — accessible to non-app users | Medium | Medium (SMS phishing risk) | Phase 2 |
| **Auto-unblock after legitimate purchase** at known merchant | Medium — prevents the block in first place | High (upstream model change) | High (false negatives) | Not MVP — needs model work |
| **Call-center transfer button** inside alert | Low — but good fallback | Low | Low | ✅ Bundled in Phase 1 |

**MVP decision**: **In-app alert + 2-button resolution + call-center transfer fallback**. Directly addresses the top pain, low implementation risk, measurable improvement.

## Step 8 — MVP definition + metrics

**Inputs:**
- Transaction flagged by upstream fraud model (with fraud score + reason codes)
- Cardholder device tokens for push notification
- Transaction metadata: merchant name, category, amount, location, time

**Outputs:**
- Push notification: "We flagged a $89.42 charge at Starbucks in Austin, TX. Was this you?"
- In-app full-screen alert with transaction details + map
- Two primary buttons: "Yes this was me" / "No this is fraud"
- Secondary: "I'm not sure — call us" (transfers to call-center agent with context)
- Resolution confirmation screen

**Happy path:**
1. User receives push notification within 30s of transaction
2. User opens app, sees full alert with map and merchant details
3. User taps "Yes this was me" → card unblocked → confirmation
4. Total elapsed time: < 2 minutes

**Unhappy paths:**
- User doesn't see push → SMS fallback at T+15 min, email at T+2h, call from agent at T+4h
- User taps "No this is fraud" → card blocked permanently, chargeback initiated, replacement card ordered, confirmation screen
- User taps "I'm not sure" → warm transfer to agent with transaction context pre-loaded
- User abroad with no data → SMS fallback delivers same question
- User taps wrong button by accident → 10-second "undo" window with confirmation

**Risks (conventional / consumer fintech):**
- **False-dismissal** — user approves a fraud transaction thinking it's their spouse's → *mitigation*: show "recent transactions by other cardholders" context; if score very high, require 2FA
- **Alert fatigue** — too many alerts train users to tap "yes" → *mitigation*: tune upstream model to reduce false positives; measure button-mash rate
- **Reg E compliance** — must process disputes within deadlines → *mitigation*: all "No this is fraud" taps auto-file within 24h
- **PCI** — alert content must not expose full card number → *mitigation*: show last 4 only
- **Abuse** — bad actor confirms fraud on their own real purchase to get a refund → *mitigation*: pattern detection on repeat "fraud" claims from same cardholder

### Metrics (delegated to `metrics-architect`)

**North Star:** % of fraud alerts resolved in-app within 2 hours

**Leading indicators:**
| Horizon | Metric | Target |
|---|---|---|
| Day 1 | % of alerts delivered via push (vs SMS/email fallback) | 85% |
| Day 7 | Average time to resolution | <2h median |
| Day 30 | In-app resolution rate | 70% |
| Day 60 | Call-center volume reduction | -40% vs baseline |

**Guardrails:**
| Metric | Halt threshold |
|---|---|
| Fraud catch rate | Drop > 2% |
| False-dismissal rate | > 5% |
| Card replacement rate (post-"No fraud" taps) | > 2x baseline (signals abuse) |
| Alert resolution NPS | < 40 |

**Counter-metrics:**
| Metric | Watch for |
|---|---|
| "Yes this was me" tap rate without reading | > 95% = alert fatigue, users rubber-stamping |
| Repeat fraud claims from same cardholder | > 3/year per user = abuse pattern |

**Diagnostic:**
- Push notification open rate, time from push to tap
- Resolution path distribution (push / SMS / email / call)
- Abandonment: % who open alert but don't tap

## Step 9 — Evals

**SKIP** — conventional product. The upstream fraud model has its own eval process (owned by Risk / ML team). This feature's launch gate is an A/B test on the resolution UX.

---

## A/B test design

- **Hypothesis**: see Step 6
- **Design**: 50/50 random assignment of cardholders getting a fraud alert. Treatment gets new in-app flow, control gets current SMS-only flow.
- **Sample size**: ~50K alerts per arm (powered to detect 10% absolute lift in in-app resolution)
- **Duration**: 6 weeks
- **Success criterion**: ≥10% absolute lift in in-app resolution, p<0.05, no guardrail breach
- **Decision rule**: success → ship 100%; neutral → iterate on UX; negative → kill

---

## Execution plan (3 phases)

| Phase | Weeks | Focus |
|---|---|---|
| **Initiation** | 1–2 | Lock PRD, instrument events, Risk/Compliance review |
| **Build & Ship** | 3–8 | Build in-app flow, push infra, SMS fallback, A/B |
| **Post-launch** | 9–12 | Monitor A/B, Reg E audit, iterate, ship to 100% on win |

---

## Final summary

- **Mission:** Help cardholders resolve fraud alerts in seconds instead of hours
- **North Star:** % of fraud alerts resolved in-app within 2 hours
- **Target user:** Primary cardholder (only user who can act)
- **MVP:** In-app alert with transaction details + 2-button resolution + call fallback
- **Risks (mitigated):** False-dismissal (2FA on high-score), alert fatigue (upstream tuning), Reg E (auto-file disputes), abuse (pattern detection)
- **Success metrics:** 30% → 70% in-app resolution, <2h time-to-resolution, -40% call volume
- **Why this wins:** Directly solves top-ranked user pain, measurable via clean A/B, drops call-center cost, improves NPS — all without touching the upstream fraud model
