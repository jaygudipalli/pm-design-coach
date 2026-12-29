# AI vs Conventional — The Decision Gate

**When to load:** Always, during Step 1. Before you can branch to the AI or conventional path, the PM must justify the decision. This document is the framework for that justification.

---

## The plugin's default disposition: CONVENTIONAL

**Start from the assumption that the product is conventional. AI must be positively justified — not assumed, not defaulted.**

This is not a bias against AI. It's a bias against *un-earned* AI — products where someone added AI because it was trendy, because leadership asked, because a competitor had it, or because the PM worked at an AI-first company. In all those cases, the plugin's job is to force the decision instead of let it happen by default.

If AI is the right answer, it will clear the gate easily — there will be multiple strong trait matches and the baseline question will fail. If AI is being tacked on, the gate will catch it.

---

## Why this gate exists

PMs fail the AI decision in two directions, and the plugin exists to prevent both:

- **Over-direction** (the common failure) — adding AI because leadership asked, because it's trendy, because the competitor has it. Result: expensive, slow, over-engineered. A rules-based solution would have shipped in a quarter and solved 80% of the problem.
- **Under-direction** (the rare failure) — refusing AI when it's the only way to solve the problem. Result: a product that can't scale personalization or handle unstructured input. Competitors eat the lunch.

Both failures come from skipping the decision instead of making it. The gate forces the decision, with explicit reasoning.

---

## The 6 traits that justify AI (each classified Strong / Weak / No)

Do NOT just check whether a trait "sort of applies." Classify each trait at one of three levels:

- **STRONG** — the trait unambiguously applies AND there is no conventional workaround that covers the core case. If you remove AI, the product fundamentally cannot deliver its core value.
- **WEAK** — the trait partially applies, OR a conventional workaround exists that covers most cases. AI might improve the product, but a conventional MVP can ship the core value.
- **NO** — the trait does not apply.

Only **STRONG** matches count toward justifying AI.

### Trait 1 — High variance per user

Every user needs a different answer; rules can't scale personalization.

- **STRONG example**: Netflix recommendations (every user's watch history unique; 10,000-rule system wouldn't work)
- **WEAK example**: email signature templates (variance exists, but a 20-template dropdown covers 90%)
- **NO example**: payroll calculation (same rules for everyone)

### Trait 2 — Perishable / time-sensitive signals

The right answer changes hour-to-hour or day-to-day. Rules written Monday are stale by Friday.

- **STRONG example**: fraud scoring (fraud patterns shift weekly, rules decay in days)
- **WEAK example**: product recommendations (preferences shift, but monthly batch retraining is fine)
- **NO example**: tax tables (updated yearly, static for a year)

### Trait 3 — Unstructured intent

Input is natural language, voice, image, or multimodal — not a form field.

- **STRONG example**: "help me plan a birthday trip for 6" (open-ended NL with no reasonable form)
- **WEAK example**: customer support categorization (NL input exists, but a 10-category dropdown covers most)
- **NO example**: checkout flow (all structured — SKU, quantity, address)

### Trait 4 — Fuzzy pattern recognition

Vision, speech, anomaly detection in noisy data where no rule captures the signal.

- **STRONG example**: medical imaging diagnosis (no rule set can replace pattern detection)
- **WEAK example**: email spam filtering (rules cover 80%, ML adds the last 20%)
- **NO example**: regex matching (deterministic by definition)

### Trait 5 — Generative output

Product output is composed, not retrieved — a sentence, image, plan, code snippet, summary.

- **STRONG example**: draft a 2-page report on topic X (output composed from scratch)
- **WEAK example**: suggested email replies (3 canned replies cover 70%)
- **NO example**: product card display (output is lookupable)

### Trait 6 — Open-ended search space

Too many combinations to enumerate as rules. Search space explodes combinatorially.

- **STRONG example**: drug molecule discovery, protein folding, game play
- **WEAK example**: route planning in a city (large but solvable with heuristics)
- **NO example**: subscription tier selection (finite enumerable)

---

## When AI is probably NOT needed (quick disqualifiers)

A rules + heuristics approach almost certainly works if:

- Variance per user is low (same answer works for most)
- Signals are stable over weeks or months
- Inputs are structured (forms, dropdowns)
- Output is categorical or lookupable
- An SME can write the rules in a week that cover 80%+ of cases
- You don't have the data to train or evaluate — and creating it is expensive
- Failure cost exceeds flexibility benefit (tax, dosage, legal determinations — determinism matters more than nuance)

In these cases, AI adds cost, latency, hallucination risk, and eval burden without proportional benefit.

---

## The "AI as last resort" posture

Even when AI qualifies on the traits, ask one more question:

> **"Could a conventional baseline solve the top 70% of this problem at 10% of the cost and time?"**

If **YES** → ship the conventional MVP FIRST. Use what it teaches you about real case distribution to justify adding AI in Phase 2.

If **NO** → AI may be justified for v1.

This is how senior PMs frame AI. Junior PMs add AI to v1 because it sounds impressive. Senior PMs ship a rules-based v1, learn the real distribution of cases, then add AI only where it's actually needed.

### Real examples of this posture

- **Gmail Smart Reply** started as 3 hand-coded canned responses. Google proved users wanted the shortcut before investing in the generative version.
- **Spotify Discover Weekly** started with collaborative filtering (a conventional recommendation technique). Deep-learning came later, after the baseline proved demand.
- **Stripe Radar** (fraud) shipped rules first; ML came in v2, trained on the fraud/not-fraud labels the rules generated.

### When to skip the posture

Skip this question only if the problem is genuinely unsolvable without AI from day one (image generation, voice transcription, medical imaging diagnosis). "We need chat with our data" is NOT that — a scoped FAQ page solves 70%.

---

## Hybrid products: the most common real case

Many products are **primarily conventional with an AI subsystem**. Not every product that contains AI is "an AI product."

| Product | Primary form | AI subsystem |
|---|---|---|
| Fintech fraud alert | Conventional UX (alert + 2-button resolve) | Upstream fraud score (AI) |
| E-commerce checkout | Conventional flow | Fraud detection + recommendation sidebar |
| CRM | Conventional CRUD | AI-powered email drafting |
| Payroll software | Conventional forms + calculations | Anomaly detection for payroll errors |
| Customer support | Conventional ticketing | AI triage + suggested responses |

For hybrid products:
- Apply the **conventional branch** to the main product
- Apply the **AI branch** ONLY to the AI subsystem(s)
- Do NOT force the entire product through AI evals

---

## The decision gate (new threshold)

Apply all three questions in order. Do NOT branch until all three are answered.

### Q1 — Classify each of the 6 traits as STRONG / WEAK / NO

Produce a 6-row table with the classification + 1-sentence justification per trait.

### Q2 — Count STRONG matches

- **0 Strong matches** → **CONVENTIONAL.** AI is not justified. (Weak matches do NOT count.)
- **1 Strong match** → go to Q3 — AI is conditionally justified, pending baseline test
- **≥2 Strong matches** → AI may be justified; still answer Q3 to check for hybrid baseline-first approach

### Q3 — Could a conventional baseline cover the top 70% at 10% of the cost?

- **YES** → **CONVENTIONAL** (even if Q2 had Strong matches). Ship baseline MVP; add AI in Phase 2 after baseline teaches you what AI needs to do.
- **NO** → **AI branch justified for v1.**

### Hybrid check (after Q1–Q3)

If AI is a subsystem under a mostly-conventional product → **HYBRID**: conventional branch for the main product; AI branch for the AI subsystem(s) only.

---

## What the coach must output after the gate

When Step 1 completes, the coach must explicitly state:

> **AI vs Conventional decision: [AI | Conventional | Hybrid]**
>
> **Trait classification:**
> | Trait | Classification | Why |
> |---|---|---|
> | 1. Variance per user | Strong/Weak/No | ... |
> | 2. Perishable signals | Strong/Weak/No | ... |
> | 3. Unstructured intent | Strong/Weak/No | ... |
> | 4. Fuzzy pattern | Strong/Weak/No | ... |
> | 5. Generative output | Strong/Weak/No | ... |
> | 6. Open-ended search | Strong/Weak/No | ... |
>
> **Strong count:** [N]
> **Conventional baseline covers 70%?** [YES — ship conventional, defer AI to Phase 2 | NO — AI justified for v1]
> **Loading:** `[ai-branch.md | conventional-branch.md | both for hybrid]`

---

## Pushback patterns (hold the line)

### If the user pushes AI without Strong matches

> "I don't see Strong trait matches for AI. The plugin's default is conventional unless AI is positively justified. If you want to proceed with AI anyway, name the specific thing a conventional approach would fail at — be concrete. If you can't, we're going conventional for v1 and I'll note AI as a Phase 2 candidate."

### If the user has 1 Strong match but rejects the baseline question

> "You have 1 Strong trait match, which is conditional. The question is: could rules + a structured interface cover 70% of this at 10% of the cost? Walk me through specifically why not. Vague answers get me to conventional; specific failure modes of a conventional approach get us to AI."

### If the user dismisses AI when it clearly fits (≥2 Strong matches)

> "Traits [X] and [Y] are Strong matches — rules won't scale here. Why are we not considering AI? If the answer is 'we don't have ML capability on the team,' that's a staffing problem, not a product problem — flag it as a constraint, don't let it change the product decision."

### If the user says "we work at an AI company, so everything is AI"

> "Your company builds AI products. That doesn't mean every feature is an AI feature. The autonomy stack in a Waymo car is AI; the rider onboarding flow is conventional. Apply the gate to the feature, not the company."

---

## Common failure modes the gate catches

- **"AI because AI"** — leadership asked. Push for problem fit regardless.
- **"We have the data so we should use it"** — having data doesn't mean the problem needs AI.
- **"Rules will become unmaintainable"** — maybe, but prove it. Often 20 rules cover 90%.
- **"The competitor has AI"** — maybe they're winning, maybe they're wasting money. Test the hypothesis.
- **"Our users expect AI now"** — some do, most don't. Measure, don't assume.
- **"We prefer explainable rules"** — sometimes right (regulated decisions), sometimes a cop-out. Judge case by case.
- **"AI is overkill for this"** — true 80% of the time; false when 2+ Strong traits are present.
- **"We work at [AI company], so of course it's AI"** — see pushback above. Apply to feature, not company.

---

## Quick reference

```
DEFAULT DISPOSITION: CONVENTIONAL

Q1 — Classify all 6 traits as Strong / Weak / No

Q2 — Count Strong matches
  ├─ 0 Strong  → CONVENTIONAL (AI unjustified)
  ├─ 1 Strong  → go to Q3 (conditional)
  └─ ≥2 Strong → go to Q3 (likely AI, verify)

Q3 — Could conventional baseline cover top 70% at 10% cost?
  ├─ YES → CONVENTIONAL MVP first, AI in Phase 2
  └─ NO  → AI branch justified

Hybrid check — is AI the whole product or a subsystem?
  ├─ Whole product → AI branch for everything
  └─ Subsystem     → Hybrid (conventional main + AI subsystem)
```
