# Outcomes & Traceability

**Core principle:** Every product must be measured by **outcomes** (did we solve the problem), not **outputs** (did we ship the feature). And every measured outcome must be traceable in a straight line back to the problem statement.

Load this doc during Step 3 (problem statement), Step 6 (hypothesis), and Step 8 (metrics). It enforces the discipline that the three must agree.

---

## The problem this doc solves

The most common failure in PM work is not a bad hypothesis or a bad MVP — it's a **broken chain** between the problem and the metrics. It looks like this:

- **Step 3**: "Reduce clinical reviewer handle time from 15 → 5 minutes"
- **Step 6**: "Reviewers will use the copilot" (metric quietly changed to adoption)
- **Step 8**: "North Star: copilot acceptance rate" (metric quietly changed to output)

Three steps in, the team is optimizing for *copilot acceptance* — an output metric — while the business still needs *handle time reduction*. The product ships, "North Star" moves 40%, and handle time is unchanged. Nobody wins.

The traceability check catches this before Step 9.

---

## Outcomes vs Outputs

### OUTCOMES — what the business actually needs

Outcomes measure whether the problem was solved:

- Revenue (or revenue per user, lifetime value)
- Retention (7-day, 30-day, 12-month)
- Conversion rate (trial → paid, visitor → buyer, lead → customer)
- Handle time, cost per transaction, error rate (operational efficiency)
- Placements, matches, successful completions (marketplace)
- Query share, session completion, task success (search / assistant products)

**Test**: if this moves, does the business measurably improve? If yes → outcome.

### OUTPUTS — what the team shipped

Outputs measure whether the feature exists and gets used:

- Feature usage % / adoption rate
- Page views, screen views, impressions
- Plans created, drafts generated, buttons clicked
- MAU / DAU (unless the business IS attention)
- Model acceptance rate, chatbot session count

**Test**: if we 10x'd this by any means (spam, dark patterns, forced flows), would we be happy? If NO → it's an output, not an outcome.

### Why outputs are a trap

Output metrics always move when you ship something. Teams declare victory. Then a quarter later, nothing changed in the business. The output became a vanity metric.

Outputs ARE legitimate as **leading indicators** (early signal that users are engaging). But they are NEVER legitimate as a North Star — unless the business model literally monetizes the output (e.g., ad impressions for an ad business).

### The 3-question outcome test

Apply to any proposed North Star:

1. **Business impact**: If this moves, does the business measurably improve?
2. **Un-gameable**: If we 10x'd this metric by any means, would we still be happy with the result?
3. **Traceable**: Does this metric directly measure what the problem statement promised?

If NO to any → not a North Star. Keep it as a leading indicator or diagnostic.

---

## The traceability check

Three artifacts, one metric. Draw the chain:

```
Step 3 Problem Statement
  ↓ (metric must be the same or clearly derivative)
Step 6 Hypothesis
  ↓ (metric must be the same)
Step 8 North Star
  ↓ (must be an OUTCOME, not an output)
Leading indicators → predict North Star movement
```

### How to run the check

At the end of Step 8, before moving to Step 9 or summary, state the chain explicitly:

> **Problem metric** (Step 3): "handle time per claim, 15 → 5 min"
> **Hypothesis metric** (Step 6): "handle time per claim, 15 → 5 min"
> **North Star** (Step 8): "average handle time per flagged claim"
> **Chain intact?** YES — all three are the same measure of the same thing.

### What a broken chain looks like

- **Problem** → "reduce handle time"
- **Hypothesis** → "reviewers will adopt the copilot" (NO — adoption is an output, not the outcome)
- **North Star** → "copilot acceptance rate" (NO — still an output)

Fix: rewrite the hypothesis in terms of the outcome. "If we give reviewers a copilot, they will adjudicate faster, **moving handle time from 15 → 5 min**." The adoption rate becomes a leading indicator, not the goal.

### What a legitimately derivative chain looks like

Sometimes the Step 3 problem metric is a lagging business outcome (12-month lag) and the North Star needs a shorter-lag proxy:

- **Problem**: "increase 12-month customer retention from 60% → 75%"
- **Hypothesis**: "activated users (completed onboarding) retain at 85% vs 55% for non-activated; moving activation from 30% → 60% will lift retention by 10 pts"
- **North Star**: "activation rate" — because it's the controllable upstream lever
- **Business outcome tracked separately**: 12-month retention (validation metric reviewed quarterly)

This is a valid chain because the derivation is explicit: "we're optimizing the leading indicator because the business outcome lags; we'll validate the connection quarterly." Not valid if the derivation is unstated.

---

## When Step 3 and Step 8 appear to disagree

Often, the user writes a vague problem statement in Step 3, then produces a sharper North Star in Step 8. When this happens:

- **Preferred fix**: go back to Step 3 and rewrite the problem statement with the sharper metric. The chain becomes clean.
- **Not acceptable**: leaving Step 3 vague and hoping nobody notices the North Star changed topic.

The problem statement is not a rhetorical opener — it's a contract with the rest of the design.

---

## Enforcement at each step

### Step 3 — Problem Statement
- Metric must be an outcome, not an output
- Must have baseline X and target Y
- Must have a timeline

### Step 6 — Hypothesis (enforced by `hypothesis-sharpener`)
- Metric MUST match the Step 3 problem metric (or be an explicitly derived leading indicator with the derivation stated)
- Must have an outcome in the behavior change, not just an activity

### Step 8 — North Star (enforced by `metrics-architect`)
- Must pass the 3-question outcome test
- Must match Step 3 problem metric (or stated derivative)
- All leading indicators must have a stated causal path to the North Star

### Summary close
- Explicitly restate the chain: Problem metric → Hypothesis metric → North Star
- If the chain has breaks, the product is not ready to ship. Go back.

---

## Examples from the worked examples

| Example | Problem metric | NS | Chain? |
|---|---|---|---|
| Uber Earnings Planner | Incremental $/active hr, $18 → $22 | Incremental $/active hr | ✅ Same metric |
| Claims Review Copilot | Handle time 15 → 5 min | Avg handle time per claim | ✅ Same metric |
| Grocery Smart Basket | Trip frequency 3.2 → 4.0 | Trip frequency per loyalty customer | ✅ Same metric |
| SaaS Onboarding | Trial → paid 8% → 15% | Trial-to-paid conversion rate | ✅ Same metric |
| Fintech Fraud Alert | In-app resolution 30% → 70% | % resolved in-app within 2h | ✅ Same metric (with added time dimension) |
| Career Coach | Placement rate 5% → 15% @ 90d | Placements within 12 months | ✅ Same outcome, longer time horizon (derivative stated) |

Every example chain is intact. That's not coincidence — the examples exist to show what intact looks like.

---

## Quick reference

Before concluding Step 8, state:

```
METRIC LINEAGE CHECK

Problem statement metric (Step 3): [metric, X → Y, timeline]
Hypothesis metric (Step 6):        [metric, X → Y, timeline]
North Star (Step 8):               [metric]

Chain intact? [YES | NO]
If NO: [where the break is and how to fix]

All three answer the same business question? [YES | NO]

North Star passes 3-question outcome test?
  1. If it moves, business improves?        [YES | NO]
  2. Un-gameable (10x by any means is good)? [YES | NO]
  3. Traceable to problem statement?         [YES | NO]
```

If any NO → do not proceed to Step 9 or summary. Fix first.
