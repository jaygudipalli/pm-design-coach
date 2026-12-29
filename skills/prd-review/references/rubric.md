# PRD Review Rubric

The full 9-dimension scoring rubric with explicit anchors for 1 / 3 / 5 per dimension. Use this to score any PRD submitted for review.

Each dimension scores 1–5. The overall verdict is:
- **SHIP** — 0 critical gaps (no dimension ≤ 2), overall average ≥ 4
- **REVISE** — 1–2 critical gaps, mostly ≥ 3
- **REWORK** — 3+ critical gaps, or any dimension = 1

---

## Dimension 1 — Problem Statement

**What a 5 looks like:**
> We are focusing on [product] that helps [specific user segment] located in [specific geography] to [specific goal] by moving [specific metric] from [X] to [Y] within [specific timeline].

Every blank filled with specifics. Metric is business-outcome, not output.

**What a 3 looks like:**
- Has product + user + goal, but missing one of: geography, metric X→Y, timeline
- Or: metric present but no baseline (just the target)

**What a 1 looks like:**
- "Build a tool that helps users be more productive" — no user segment, no metric, no timeline

---

## Dimension 2 — User Specificity

**What a 5 looks like:**
- One specific user type named
- 2–3 alternative user types considered and explicitly rejected with reasons
- The chosen user is tied to the business goal

**What a 3 looks like:**
- One user type named but no justification against alternatives
- Or: user type is broad but with some narrowing ("enterprise customers" without role/tenure)

**What a 1 looks like:**
- "All users"
- "Everyone who signs up"
- "Our customers"

---

## Dimension 3 — Hypothesis

**What a 5 looks like:**
> If we [specific intervention] for [specific user], they will [observable behavior change], moving [metric] from [X] to [Y] within [timeline], without degrading [guardrail].

Testable, falsifiable, baseline + target + timeline + guardrail all present.

**What a 3 looks like:**
- Has intervention + user + metric movement, but missing timeline or guardrail
- Or: timeline and guardrail present, but metric movement is directional ("increase retention") not X→Y

**What a 1 looks like:**
- Restated mission: "If we help users, they'll be helped"
- "Users will love it"
- Unfalsifiable

---

## Dimension 4 — Solution Prioritization

**What a 5 looks like:**
- 1–3 solutions listed
- Impact × Effort × Risk table filled per solution
- MVP explicitly picked with a stated reason (usually: highest NS leverage, lowest risk, generates data for later phases)
- Phase 2 and Phase 3 named for deferred solutions

**What a 3 looks like:**
- 2–3 solutions listed, with some analysis
- MVP picked but reason is weak ("seems easiest")
- No Impact × Effort table

**What a 1 looks like:**
- Solutions listed without picking an MVP
- Or: one solution presented with no alternatives considered

---

## Dimension 5 — MVP Definition

**What a 5 looks like:**
- Inputs explicitly defined (data sources, signals)
- Outputs explicitly defined (what ships to the user)
- Happy path with 5–7 numbered steps
- 3+ unhappy paths, each with a specific mitigation
- Risks enumerated, each with a named mitigation
- Fallback behavior explicit (what happens when the core system is down)
- Cross-product considerations named

**What a 3 looks like:**
- Happy path present, 1–2 unhappy paths, risks listed but mitigations vague
- No explicit fallback

**What a 1 looks like:**
- Narrative description of what the MVP will do, no structure
- Only happy path ("users will love it")
- No risks acknowledged

---

## Dimension 6 — Metrics

**What a 5 looks like:**
- Exactly ONE North Star, business-OUTCOME (passes the 3-question test), not gameable
- North Star traces directly to the Step 3 problem statement metric (chain intact)
- 3–5 leading indicators with time horizons (Day 1 / 7 / 30 / 60+), each with a stated causal link to the North Star
- 2–4 guardrails with specific halt thresholds
- 1–2 counter-metrics protecting against gaming
- Diagnostic metrics listed separately

**What a 3 looks like:**
- North Star + 2–3 leading indicators
- 1 guardrail, no counter-metric
- Or: too many "North Star" metrics (should be exactly one)
- Or: North Star is an outcome but doesn't fully match the problem statement (minor chain break)

**What a 1 looks like:**
- "We'll measure success after launch"
- Vanity metrics only (MAU, DAU, impressions)
- North Star is an OUTPUT (feature usage, acceptance rate, plans created) not an outcome
- Problem statement promises one metric; North Star measures a different one entirely (broken chain)
- No guardrails named

**3-question outcome test for the North Star:**
1. If it moves, does the business measurably improve?
2. If we 10x'd it by any means, would we be happy?
3. Does it directly measure what the problem statement promised?

If any NO → score this dimension no higher than 2.

---

## Dimension 7 — Risks + Mitigations

**What a 5 looks like:**
- 5+ risks identified across categories (technical, product, user adoption, business model, regulatory where applicable)
- Each risk has a specific mitigation
- Each mitigation has an owner
- High-severity risks flagged separately

**What a 3 looks like:**
- 3+ risks listed, mitigations stated but vague ("monitor closely")
- No owners named

**What a 1 looks like:**
- "Risks: this might not work"
- Or: no risks section at all

---

## Dimension 8 — Execution Plan

**What a 5 looks like:**
- 4 phases for AI products (Initiation → Execution → Rollout → Post-rollout)
- 3 phases for conventional products (Initiation → Build & Ship → Post-launch)
- Each phase has duration (weeks) and specific deliverables
- Named owner per phase
- Explicit rollout strategy (shadow mode → staged %)

**What a 3 looks like:**
- Phases present but no timeline
- Owners partially named
- Rollout described but no stages

**What a 1 looks like:**
- "We'll build it then launch it"
- No timeline
- No rollout plan

---

## Dimension 9 — Evals (AI products only)

*(Skip this dimension and don't score it for conventional products.)*

**What a 5 looks like:**
- Offline evals with specific gold set size and SME-labeled targets
- Metric targets per model type (precision/recall/F1, NDCG, groundedness, etc.)
- Slicing strategy named (geography, user type, demographic)
- Online evals with specific signals and review cadence
- Hallucination monitoring with auto-flagging
- Red team pre-launch for LLMs
- Staged rollout with kill switch owner named
- Compliance sign-off referenced (if regulated)

**What a 3 looks like:**
- Offline evals mentioned but targets vague
- Online monitoring named but no cadence
- Kill switch mentioned, no owner

**What a 1 looks like:**
- "We'll monitor accuracy in production"
- No gold set
- No rollout staging
- No kill switch

---

## Scoring guidance

- Use 2 and 4 to interpolate. A dimension with "mostly 5 but one specific gap" is a 4. A dimension with "mostly 1 but one redeeming specific" is a 2.
- Do not give credit for intent — only for specifics in the document. "We will measure" is not measurement; "North Star is [X]" is.
- When in doubt, score lower. PRD reviews exist to raise the bar.

## Verdict decision tree

```
Any dimension = 1?
├─ YES → REWORK
└─ NO  → Count dimensions ≤ 2
         ├─ 3+ critical gaps → REWORK
         ├─ 1–2 critical gaps → REVISE
         └─ 0 critical gaps
                 └─ Average ≥ 4 across all dimensions?
                     ├─ YES → SHIP
                     └─ NO  → REVISE
```
