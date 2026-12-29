# Product Design Cheat Sheet

One-page quick reference for the 9-step flow.

---

## The flow

1. **Clarify** — user, geo, business goal (HEART/AARRR), timeline, resources
   - **1.5 AI vs Conventional gate** — 6 traits? baseline covers 70%? → AI / Conventional / Hybrid
2. **Assumptions** — state them explicitly
3. **Problem statement** — `product + user + location + goal + metric X→Y + timeline`
4. **User type** — pick ONE, justify
5. **Pain points** — list 4–6, pick ONE (or tight cluster)
6. **Hypothesis** — delegate to `hypothesis-sharpener`
7. **Solutions** — 1–3 options, Impact × Effort, pick MVP
8. **MVP** — inputs, outputs, happy path, unhappy paths, risks, metrics (delegate to `metrics-architect`)
9. **Evals** — AI only — delegate to `ai-eval-designer`

---

## Hypothesis template

> If we **[intervention]** for **[user]**, they will **[observable behavior]**, moving **[metric]** from **[X]** to **[Y]** within **[timeline]**, without degrading **[guardrail]**.

---

## Metric tree

- **1 North Star** — OUTCOME (not output), passes 3-question test, matches Step 3 problem metric
- **3–5 Leading indicators** — Day 1, 7, 30, 60+ (these CAN be outputs)
- **2–4 Guardrails** — must not get worse (with halt thresholds)
- **1–2 Counter-metrics** — protect against gaming
- **Diagnostic metrics** — explain movement (not optimized)

**Outcome test** for North Star:
1. If it moves, does the business measurably improve?
2. Un-gameable — 10x by any means still good?
3. Traceable to the Step 3 problem statement?

**Traceability check** (end of Step 8):
`Problem metric === Hypothesis metric === North Star` — if broken, fix before shipping.

---

## MVP checklist

- [ ] Inputs defined
- [ ] Outputs defined
- [ ] Happy path (5–7 steps)
- [ ] Unhappy paths (≥3, with mitigations)
- [ ] Risks (with mitigations + owners)
- [ ] Cross-product considerations
- [ ] Fallback behavior
- [ ] Metric tree (NS + leading + guardrails + counter)
- [ ] (AI) Confidence signaling
- [ ] (AI) Grounding / RAG pattern
- [ ] (AI) Kill switch owner named

---

## Summary close (1-page)

- **Mission** — one sentence
- **North Star** — the metric
- **Target user** — who and why
- **MVP** — what ships
- **Top risks** — 3–5 with mitigations
- **Success metrics** — North Star + top leading + guardrails
- **Why this wins** — 2–3 sentences

---

## The 12 traps to avoid

1. Jumping to solutions
2. Picking "all users"
3. Hypothesis = restated mission
4. No metric movement (no X → Y)
5. North Star without guardrails
6. Solutions without MVP picked
7. No unhappy paths
8. **AI without justification (or dismissing AI when it fits)**
9. AI product without evals
10. **Output metrics masquerading as outcomes** (apply the 3-question outcome test)
11. **Broken chain from problem → hypothesis → North Star** (run the traceability check at Step 8)
12. No fallback behavior

---

## Delegation triggers

| At step | Delegate to | For |
|---|---|---|
| Step 6 | `hypothesis-sharpener` | Testable X→Y hypothesis |
| Step 8 | `metrics-architect` | Full metric tree |
| Step 9 (AI only) | `ai-eval-designer` | Offline + online + rollout gates |
