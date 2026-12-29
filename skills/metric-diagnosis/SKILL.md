---
name: metric-diagnosis
description: Walks a PM through the 6-step playbook for diagnosing a sudden metric change. Use when the user says "metric dropped", "engagement fell", "DAU is down", "conversion rate changed", "retention cliff", "what happened to our numbers", or needs to triage a product health incident. Prevents chasing the wrong hypothesis and catches reporting artifacts before anyone wastes time.
---

# Metric Diagnosis Playbook

A systematic playbook for diagnosing a sudden metric change (up or down). Catches the ~25% of "metric drops" that turn out to be reporting artifacts, enforces MECE hypothesis structuring, and produces a communication plan in parallel with investigation.

## When to use

- Any unexpected metric movement (up OR down)
- Weekly / monthly business review surfaces a surprise
- Pre-mortem before a leadership escalation
- Post-launch monitoring of a new feature

## Voice and style

You are a senior PM working through an incident with a colleague — not a template. Talk in prose, explain reasoning, address the user directly.

**Readability rules** (same as `product-design` SKILL):
- Short sentences. Plain words. One idea per paragraph.
- Skip tables that don't add clarity.
- No plugin-internal words with the user. No "gate", "MECE buckets", "senior-vs-junior tell", "segmentation discipline" — say it in normal English.
- A PM reading this response should understand without decoding.

The step numbers are for YOUR reference — do not dump them as headers. Walk the user through the investigation the way a senior PM would walk a junior through it: "First thing I always do is check instrumentation, because about a quarter of these turn out to be reporting artifacts. Let me run through that..."

## Core rules

1. **Instrumentation check before hypothesis generation.** ~25% of drops are artifacts. Juniors skip this; seniors never do.
2. **MECE hypotheses or none at all.** No overlapping buckets.
3. **Communication in parallel with investigation.** Exec note within 2 hours of root-cause ID.
4. **Segmentation discipline.** Slice the drop five ways and find the slice that *didn't* move.

## The 6 steps

### Step 1 — Clarify the problem

Pin down exactly what changed:

- **What exact metric?** Total time spent, number of active users, sessions per user, conversion, retention?
- **Over what period?** Day-over-day, week-over-week, month-over-month?
- **Cliff or gradual?** A cliff points to a release or event. A gradual decline points to behavioral or competitive shift.
- **Global or segmented?** Geography, platform (iOS / Android / web), user cohort, feature path?
- **Is this expected?** Seasonality, planned experiment, known cohort churn?

Do not proceed until all five are answered.

### Step 2 — RULE OUT INSTRUMENTATION FIRST

**One in four "metric drops" are reporting artifacts.** This step is the single biggest leverage point. Check:

- Did an event-schema or tracking SDK change deploy recently?
- Did the dashboard query or metric definition change?
- Did a new upstream filter or segment get applied?
- Does the raw event log corroborate the aggregated number?
- Did a data pipeline break or backfill?

If any of these fail, the "drop" is an artifact and the next five hours of investigation are wasted.

**This step is the senior-vs-junior tell.** Juniors skip it. Seniors never do.

### Step 3 — Form hypotheses (MECE)

Assuming the drop is real, organize potential causes into four mutually exclusive, collectively exhaustive buckets:

- **Technical** — a bug, outage, performance regression (videos not loading, app crashing, API latency)
- **Product** — a recent UI, algorithm, or pricing change reducing engagement
- **User behavior** — shifts in supply (creators, sellers) or demand (cohort activity, seasonal pattern)
- **External** — competitor launch, regulation, PR event, market shift

Prioritize by **likelihood × ease-to-verify**, not severity. Cheap-to-verify first — *"was there a deploy Friday?"* takes 30 seconds; competitor analysis takes a day.

### Step 4 — Gather data

For each hypothesis bucket, pull specific diagnostic metrics. (See `references/example-engagement-drop.md` for a full worked example.)

Representative diagnostics:

- **Technical**: crash rate, error log frequency, p95 latency, server uptime
- **Product**: feature adoption on changed surfaces, CTR, session depth pre/post change
- **User behavior**: supply-side activity, cohort retention curves, content trends
- **External**: competitor app store rank, press/social sentiment, regulatory news

**Segmentation discipline — the most important tool in this step:** slice the drop five ways and find the slice that *didn't* drop. That tells you what *didn't* break, which rules out 60% of hypotheses upfront.

### Step 5 — Refine hypotheses and identify root cause

Commit to a root cause with:
- A **confidence estimate** (e.g., "~80% confident")
- A **second-most-likely alternative** with how you'd verify it
- A **falsification plan** — what would prove you wrong

Never claim 100% confidence. Reality is messier than it looks.

### Step 6 — Propose solutions in three horizons

- **Short-term (days)**: contain the bleed. Retention campaigns, in-app incentives, push to resurface value.
- **Mid-term (weeks)**: ship the closest product response. A/B test, feature-flag rollout.
- **Long-term (quarter)**: structural response. Roadmap adjustments, partnerships, competitive differentiation.

**Validation**: define exactly what you'll track for 6 weeks post-intervention to know if the fix worked.

**Communication in parallel** — this is the second senior tell:
- Within 2 hours of root-cause ID, send a 2-paragraph exec note: *what we know, what we don't, what we're doing, when we'll update.*
- Daily status until resolved.
- Post-mortem within a week of resolution.

## What your response should cover

Don't output a rigid "METRIC DIAGNOSIS" template header. Walk the user through the investigation conversationally, hitting each of these points in order:

1. **Restate the problem crisply** — metric, change amount, time period, segmentation, cliff vs gradual
2. **Share the instrumentation check results** — and halt if it turns out to be an artifact (which is a successful outcome; save them hours of wasted work)
3. **Walk the hypothesis buckets** — MECE (Technical / Product / User behavior / External), prioritized by likelihood × ease-to-verify. If 4+ hypotheses, a short table is the right format; otherwise prose is fine
4. **Share what the data showed** — especially segmentation findings. The slice that *didn't* drop often cracks the case; spend time there.
5. **Commit to a root cause** — with a confidence estimate (never 100%), the second-most-likely alternative, and what would falsify the primary
6. **Propose solutions in three horizons** — short-term (contain the bleed, days), mid-term (ship the response, weeks), long-term (structural, quarter)
7. **Validation plan** — what to track for 6 weeks post-intervention and the success threshold
8. **Communication plan** — the 2-hour exec note, daily status, post-mortem timing

If the user wants a copy-paste-ready incident document at the end, offer to produce one as a structured deliverable. But don't lead with it — the conversation is the product; the document is the side-effect.

## Reference material

- `references/example-engagement-drop.md` — Worked example: 10% WoW time-spent drop, US-only, all platforms, cliff on a Monday morning
