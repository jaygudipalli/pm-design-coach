# Worked Example — 10% WoW Time-Spent Drop

A full walk-through of the 6-step playbook against a realistic scenario.

**Scenario**: Total time spent on a consumer app dropped 10% week-over-week. USA only. Both iOS and Android. Cliff on Monday morning. Unexpected.

---

## Step 1 — Clarify the problem

- **Metric**: Total time spent (sum of session durations across all US users)
- **Period**: Week-over-week (last Mon–Sun vs prior Mon–Sun)
- **Shape**: Cliff on Monday morning (not gradual)
- **Segmentation**: USA only; both iOS and Android affected
- **Expected?**: No — no planned experiment, no seasonality marker for this week

## Step 2 — RULE OUT INSTRUMENTATION FIRST

- [x] Recent event-schema changes? → **No. Last tracking SDK update was 3 weeks ago; metric was fine for 2 weeks after.**
- [x] Dashboard query / metric definition change? → **No.** Dashboard version history confirms no edits.
- [x] New filters or segments applied? → **No.**
- [x] Raw event log corroborates aggregated number? → **Yes.** Raw sum of session_duration events matches the dashboard.
- [x] Pipeline health? → **Green.** No ingestion delays, no backfills.

**Verdict**: Real drop, not an artifact. Proceed.

*(Note: this check took 20 minutes. If it had failed, the next 5 hours of investigation would have been wasted. Always do this first.)*

## Step 3 — Form hypotheses (MECE)

| Bucket | Hypothesis | Likelihood | Ease to verify | Priority |
|---|---|---|---|---|
| Technical | Deploy Friday or Monday broke a feature | High | High (30s) | **1** |
| Technical | Backend latency regression | Medium | High (dashboard) | 2 |
| Product | A/B test launched Mon affecting engagement | High | High (experiment platform) | **1** |
| Product | UI change released that shifted behavior | Medium | Medium (release notes) | 3 |
| User behavior | Seasonal — spring break ended last week, users returned to work | Medium | Medium (year-over-year compare) | 4 |
| User behavior | Creator supply dropped (if applicable) | Medium | Medium (creator analytics) | 5 |
| External | Competitor launched Monday morning | Medium | Medium (app store rank check) | 4 |
| External | News/PR event (crisis, scandal) | Low | High (search news) | 6 |

**Priorities 1 (cheap, likely)**: check deploy log + experiment launches first.

## Step 4 — Gather data

### Technical check
- Deploy log Fri-Mon: no major deploys. Minor patch for notifications on Mon 2am. **Possible lead.**
- Error rate: flat. No spike.
- API p95 latency: flat.
- Crash rate: flat.

### Product check
- Experiment platform: **one new A/B launched Monday 6am for US users: "reduced notification frequency" test.** Treatment arm at 50% of US users.
- Release notes: notifications SDK patch deployed Monday 2am alongside the A/B.

### User behavior check
- Year-over-year: same week last year showed no drop — so not seasonal
- DAU: unchanged. Only session duration dropped.
- Sessions per user: dropped 12% (ties to time-spent drop)
- Session length: unchanged
- **So: users come back the same number of times but have fewer sessions — fewer app opens.**

### External check
- App store ranking: unchanged
- Top-3 competitor rankings: unchanged
- News / social sentiment: nothing material

### SEGMENTATION FINDINGS
Slicing the 10% drop by segment:
- iOS: -10%
- Android: -10%
- New users: -3% (barely moved)
- Returning users: -13% (took most of the drop)
- Users in A/B treatment arm (reduced notifications): **-22%**
- Users in A/B control arm: **-1%**

**The segment that didn't drop: control arm of the notification experiment.**

## Step 5 — Refine hypotheses and identify root cause

**Primary root cause (~90% confidence)**: The "reduced notification frequency" A/B test launched Monday is suppressing app opens. Users in treatment get fewer re-engagement nudges → fewer sessions per user → less total time spent.

**Alternative (~10%)**: Notification SDK patch introduced a bug delivering fewer notifications than intended, affecting both arms (unlikely given control arm is flat).

**What would falsify primary**: if we halt the experiment and time-spent doesn't recover within a week, the A/B is not the cause.

## Step 6 — Propose solutions (3 horizons)

### Short-term (this week)
- **Immediately**: pause the A/B treatment arm at 50% and reduce to 10% to stop the bleed
- Confirm decision with experiment owner and growth lead
- Daily monitor: time-spent should recover within 2 days if root cause is correct

### Mid-term (2–4 weeks)
- Re-design the notification experiment: instead of reducing frequency uniformly, test *better-targeted* notifications at same frequency (hypothesis: quality beats quantity)
- Add a guardrail metric to future notification experiments: time-spent, sessions-per-user, 7-day retention
- Pre-register experiment duration and halt thresholds before launch

### Long-term (this quarter)
- Build an experiment review process: any experiment affecting a top-level growth input (notifications, onboarding, pricing) must have a pre-registered guardrail on top-line engagement
- Instrument per-experiment attribution on the company-wide time-spent dashboard, so this is caught in <24h, not 7 days
- Revisit the notification strategy: the original A/B hypothesis (fewer, better notifications = better UX) may still be right, but the measurement bar is higher

### Validation plan
- Pause treatment arm Tuesday → expect time-spent to recover by Thursday
- Measure recovery: if time-spent returns to pre-Monday baseline within 7 days → confirms root cause
- Post-recovery, re-run with better-designed experiment and guardrails

### Communication plan
- **Within 2 hours of root-cause ID**: 2-paragraph exec note to VP Product + CEO
  - "What we know: 10% WoW time-spent drop in US. Root cause is the notification-frequency experiment launched Monday, with ~90% confidence."
  - "What we're doing: pausing treatment arm; expect recovery by Thursday. Full post-mortem by end of next week. We'll have a notification-strategy proposal in 2 weeks."
- **Daily**: 3-line status to same audience until time-spent recovers
- **Post-mortem**: within 1 week of recovery; focus on process (why wasn't the guardrail pre-registered?)

---

## Key lessons from this example

1. **Step 2 caught 20 min of wasted work** — had the raw events disagreed with the aggregate, nothing downstream would have mattered
2. **Segmentation in Step 4 solved the case** — finding that control arm was flat ruled out 60% of hypotheses in one query
3. **Communication in parallel** — the 2-hour exec note ran at the same time as the mid-term fix planning, not after
4. **Root-cause confidence < 100%** — "~90%" leaves room for the alternative and names the falsification condition

## The senior-vs-junior tells

- **Junior**: jumps to Step 3 hypothesis generation without Step 2 instrumentation check
- **Junior**: treats "drop" as fact; doesn't segment to find the slice that didn't drop
- **Junior**: fixes the problem then writes the exec note at the end
- **Senior**: always Step 2 first, always segments to isolate, always communicates in parallel with investigation
