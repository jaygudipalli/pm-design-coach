# Conventional Product Branch

Load this **after the Step 1.5 decision gate concludes conventional is the right branch**, either because:

- **No AI-justifying trait applies** (the pure conventional case), OR
- **AI-justifying traits apply but a conventional baseline covers top 70% at 10% cost** (the "AI deferred to Phase 2" case), OR
- **The product is hybrid** (conventional product with AI subsystem — apply this branch to the main product, apply `ai-branch.md` to the AI subsystem only)

This document notes what simplifies vs the AI branch and what to watch instead.

## What's the same

The 9-step flow is identical through Step 8. You still:
- Clarify scope and goals
- State assumptions
- Write a problem statement with X→Y metric
- Pick one user type
- List pain points, pick one
- Produce a sharp testable hypothesis (delegate to `hypothesis-sharpener`)
- Prioritize 1–3 solutions, pick the MVP
- Define inputs, outputs, happy/unhappy paths, risks
- Produce the full metric tree (delegate to `metrics-architect`)

## What's different

### Step 1 — Clarifications simplify

You do NOT need to pin down:
- Model type
- Build vs buy for foundation models
- Latency tolerance for inference
- Regulated data handling (unless the product itself is in a regulated vertical — fintech, health, legal)

You DO still need to pin down:
- Product type (conventional confirmed)
- Customer segment
- Geography
- Business goal framework (HEART or AARRR)
- Timeline
- Resources

### Step 8 — MVP risks list is different

Conventional product risks (from most common to least):

- [ ] **Adoption risk** — users don't discover or use the feature → mitigation: in-product education, launch comms
- [ ] **Scope creep** — MVP balloons before launch → mitigation: strict scope gate, defer to Phase 2
- [ ] **Cannibalization** — the new feature steals revenue from another SKU → mitigation: pricing analysis, guardrail metric
- [ ] **Technical debt** — fast ship creates maintenance burden → mitigation: time-boxed refactor on roadmap
- [ ] **Change management** — internal workflow users resist new tool → mitigation: pilot group, feedback loop
- [ ] **Integration fragility** — depends on third-party API that could break → mitigation: fallback behavior, vendor redundancy
- [ ] **Regulatory** — only if the vertical is regulated (not the tech)

You do NOT need:
- Hallucination mitigation
- Bias audit (unless the feature affects user segments differentially — pricing, matching, ranking)
- Gold-set evaluation
- Confidence scoring

### Step 9 — SKIP

Conventional products don't need an eval plan in the AI sense. Jump straight to summary.

If the conventional product includes a model buried deep (e.g., fraud scoring under a payment feature), consider whether the AI branch should apply to that component — you can split the design: conventional product + AI subsystem each gets its own branch.

## What to watch for in conventional products

### A/B testing is your eval

For conventional products, the launch gate is a well-designed A/B test:
- Pre-register success and guardrail metrics
- Pre-register sample size and duration
- Pre-register the decision rule (ship / iterate / kill)
- Don't move the goalposts after seeing results

### Launch comms is often the bottleneck

Conventional feature success often depends more on users knowing it exists than on the feature itself. Build launch comms into the MVP plan.

### Cannibalization is the silent killer

A new pricing SKU can shift revenue from a higher-margin SKU to a lower-margin one. Net revenue can go up while gross margin drops. Always measure both.

### Change management for B2B

Internal tool rollouts fail from user resistance more often than from bad product. For B2B / internal, pilot with 5–10 power users before broad rollout.

## Execution plan (3 phases for conventional)

| Phase | Focus |
|---|---|
| **Initiation** | Lock problem statement + metrics + stakeholder alignment |
| **Build & Ship** | Build + A/B test + launch comms |
| **Post-launch** | Monitor goal + guardrail metrics for 6 weeks, iterate or kill |

## Common conventional-branch anti-patterns

- **"We'll measure success after launch"** — define success metrics before launch, or it's unfalsifiable
- **No A/B test on a measurable change** — if you can test it, you should
- **Launching without launch comms** — users don't find features they don't know exist
- **Ignoring cannibalization** — always measure cross-product impact
- **MVP that's actually v1.0** — if you're planning the full feature, that's not an MVP
