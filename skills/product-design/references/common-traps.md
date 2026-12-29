# Common Traps in Product Design

The 12 most common failure modes in product-design work — whether in interviews, PRDs, or on the job. Catch any of these early and push the PM to fix before continuing.

## 1. Jumping to solutions before clarifying scope

**What it looks like:**
> "We should build an AI chatbot that..."
(Three sentences into the problem.)

**Why it's a trap:** The interviewer or team doesn't know whether you're solving for the right user, the right goal, or the right business outcome. Everything downstream is built on sand.

**The fix:** Return to Step 1. Ask the clarifying questions. State assumptions explicitly.

## 2. Picking "all users"

**What it looks like:**
> "Our target is anyone who uses the product."

**Why it's a trap:** No pain point is sharp enough for "everyone." Different user types have different pain points, different willingness to pay, different retention curves. "All users" means you can't prioritize.

**The fix:** Return to Step 4. Force the pick. One user, with a stated reason — usually ties to the largest cohort or the one most aligned to the business goal.

## 3. Hypothesis is a restated mission

**What it looks like:**
> "If we help drivers earn more, they'll earn more money."

**Why it's a trap:** This is not a hypothesis — it's an aspiration. There's no intervention, no observable behavior change, no measurable movement. You cannot test it.

**The fix:** Delegate to `hypothesis-sharpener`. A hypothesis has four parts: intervention, user, observable behavior, X→Y with timeline. Guardrail required.

## 4. No metric movement

**What it looks like:**
> "This will improve engagement."
> "Users will be more satisfied."
> "Retention will go up."

**Why it's a trap:** No baseline (what's current?), no target (what's good?), no proof a change happened (how will you know?).

**The fix:** Every claim about improvement needs numbers. Baseline X, target Y, timeline Z. If baseline is unknown, that's your first action — measure for 2 weeks before claiming improvement.

## 5. North Star without guardrails

**What it looks like:**
> "North Star: trip frequency per user."
(Nothing about basket size, retention cost, user complaints.)

**Why it's a trap:** Any North Star can be "won" by breaking something else. Trip frequency can rise while basket size collapses. Session time can rise because users are confused. DAU can rise while NPS craters.

**The fix:** Return to Step 8. Delegate to `metrics-architect`. Every North Star needs at least 2 guardrails and 1 counter-metric.

## 6. Solutions listed without prioritizing

**What it looks like:**
> "We could do A, B, or C. All three have pros and cons..."
(No MVP picked. No Impact × Effort analysis.)

**Why it's a trap:** Listing options is not a design. Picking an MVP with a defensible reason is.

**The fix:** Return to Step 7. Fill out the Impact × Effort × Risk table. Pick the MVP. State why — usually: delivers North Star most directly, lowest risk, generates data for later phases.

## 7. No unhappy paths

**What it looks like:**
> "Happy path: user opens app, uses feature, loves it."
(Nothing about what happens when the feature breaks, the data is missing, or the user hates the recommendation.)

**Why it's a trap:** Shows product immaturity. Real products fail 10–30% of the time in specific, predictable ways. Interviewers listen for unhappy paths because it separates juniors from seniors.

**The fix:** Return to Step 8. List at least 3 unhappy paths. For each, name the mitigation. Required scenarios: upstream data missing, downstream system down, user explicitly rejects the output.

## 8. Adding AI without justification (or dismissing AI when it fits)

**What it looks like (over-direction — the common failure):**
> "We're building an AI product. The AI will [...]."
(No Strong trait match. No baseline comparison. AI chosen because leadership asked, the competitor has it, or the PM works at an "AI company.")

**What it looks like (under-direction — the rare failure):**
> "We don't need AI for this. Rules will work."
(Said about a problem with ≥2 Strong trait matches — AI is the only thing that will scale.)

**Why it's a trap:** Both failures come from the same root — skipping the decision instead of making it. Over-direction spends 10x the budget for 1.1x the value. Under-direction ships a product competitors eat with AI.

**The plugin's default disposition is CONVENTIONAL.** AI must be positively justified, not assumed.

**The fix:** Return to Step 1.5. Walk the full 3-question gate in `references/ai-vs-conventional-decision.md`:

1. **Classify each of the 6 traits** as STRONG / WEAK / NO. Only Strong counts.
2. **Count Strong matches:**
   - 0 → conventional, stop here
   - 1 → conditional, test baseline
   - ≥2 → likely AI, still test baseline
3. **Could a conventional baseline cover 70% at 10% cost?** If YES, ship conventional MVP first and defer AI to Phase 2.

If the answer is "conventional, AI in Phase 2," that's a *legitimate* answer — not a failure. It's often the senior answer.

## 9. (AI only) Ignoring evals, hallucination, and safety

**What it looks like:**
> "We'll ship the model and monitor accuracy in production."
(No gold set, no offline gate, no hallucination check, no kill switch.)

**Why it's a trap:** Table stakes for AI products in 2026. Any launch review board will reject this. User trust collapses from a single bad output in production.

**The fix:** Return to Step 9. Delegate to `ai-eval-designer`. Required: offline evals with SME-labeled gold set, online monitoring, hallucination/safety checks, staged rollout with kill switch.

---

## 10. Output metrics masquerading as outcomes

**What it looks like:**
> "North Star: feature usage rate."
> "North Star: copilot acceptance rate."
> "North Star: plans created per week."

**Why it's a trap:** Output metrics always move when you ship something. The team declares victory. A quarter later, the business hasn't changed because outputs are not outcomes.

**The outcome test** — apply to any proposed North Star:
1. If this metric moves, does the business measurably improve?
2. If we 10x'd this metric by any means (spam, dark patterns, forced flows), would we still be happy?
3. Does this metric directly measure what the problem statement promised?

If NO to any → not a North Star. Keep it as a leading indicator or diagnostic, and find the real outcome.

**The fix:** Load `references/outcomes-and-traceability.md`. Rewrite in outcome terms. "Feature usage" becomes "task completion time" or "revenue per user." "Copilot acceptance" becomes "handle time reduction."

## 11. Broken chain from problem to metrics

**What it looks like:**
- Step 3: "Reduce handle time from 15 → 5 min"
- Step 6: "If we give reviewers a copilot, they'll adopt it..." (quietly changes to adoption)
- Step 8: "North Star: copilot acceptance rate" (quietly changes to output)

Three steps in, the team is optimizing copilot acceptance while the business still needs handle time reduction.

**Why it's a trap:** The problem statement is a contract with the rest of the design. When the metric silently drifts across steps, the product can "succeed" on its own metrics while failing the real problem.

**The fix:** Run the TRACEABILITY CHECK at the end of Step 8 (enforced by `metrics-architect`):
> Problem metric === Hypothesis metric === North Star?

If NO, do not proceed to Step 9 or summary. Fix the break first — usually by rewriting Step 3 with the sharper metric or rewriting Step 8 to match Step 3.

## 12. No fallback

**What it looks like:** The product only works when every system is up and the AI is responding.

**The fix:** Every product needs a graceful fallback. For AI: what happens when the model is down? For conventional: what happens when the third-party API is down? Name the fallback explicitly.
