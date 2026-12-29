# AI Product Branch

Load this **only after the Step 1.5 decision gate confirms AI is justified.** If you haven't walked the user through `ai-vs-conventional-decision.md` yet, stop and do that first — do not load this doc on the assumption that the user said "AI product."

This document adds AI-specific guidance to Steps 1, 8, and 9.

## Why AI products need a different branch

AI products have three characteristics that change the design and launch flow:

1. **Non-deterministic outputs** — the model can be wrong, and the failure mode is often silent
2. **Ground-truth dependency** — the product's quality is capped by the quality of the eval data
3. **Trust decay on a single bad output** — one hallucinated answer can collapse user trust in the product

These three traits mean AI products need:
- An explicit eval plan BEFORE launch (Step 9)
- Confidence scoring exposed to the user (Step 8)
- A fallback for when the AI is unavailable or wrong (Step 8)

## Step 1 additions — AI clarifications

Beyond the standard clarifications, also pin down:

- **Model type** — predictive (classification/regression), generative (LLM), retrieval (RAG), ranking, agentic
- **Build vs buy** — foundation model (Azure OpenAI, Bedrock, Vertex) vs custom-trained vs fine-tuned
- **Data sensitivity** — regulated (PHI, PII, PCI)? If yes, which regulations (HIPAA, GDPR, PCI-DSS)?
- **Latency tolerance** — real-time (<1s) vs interactive (<5s) vs async (minutes/hours)
- **Volume** — requests per day — affects cost and infra choice

## Step 8 additions — AI MVP definition

Beyond the standard MVP fields, every AI MVP must define:

### Confidence signaling
- How is the model's confidence exposed to the user?
- What threshold triggers "AI said so with low confidence, review manually"?
- What threshold suppresses the AI output entirely?

### Hallucination grounding
- Every AI claim must be grounded in retrievable source data (RAG pattern)
- No "model knows best" — the model only answers from retrieved documents
- Citations always visible to the user

### Fallback behavior
- What happens if the AI is down? (The legacy / non-AI path must still work.)
- What happens if confidence < threshold? (Suppress or defer to human.)
- What happens if the AI produces an error? (Fail gracefully, log, surface to review.)

### Risks checklist (AI-specific)
- [ ] **Hallucination** — model invents facts not in source → mitigation: strict RAG + groundedness checks
- [ ] **Bias** — performance varies by demographic/segment → mitigation: sliced evals + bias audits
- [ ] **Safety** — harmful outputs → mitigation: content filters + red team pre-launch
- [ ] **PII/PHI/PCI exposure** → mitigation: contained inference + BAA + audit logging
- [ ] **User over-reliance** → mitigation: confidence scores + mandatory human decision in high-stakes cases
- [ ] **Model drift** — accuracy degrades as data shifts → mitigation: continuous monitoring + retraining cadence
- [ ] **Prompt injection / adversarial input** → mitigation: input sanitization + red team

## Step 9 — Evals (required for AI; delegate to ai-eval-designer)

AI products cannot ship without an eval plan. Period.

Delegate to `ai-eval-designer` with:
- MVP definition from Step 8
- Model type from Step 1
- Regulatory context from Step 1
- Known failure modes from Step 8 risks checklist
- SME availability for gold-set labeling

The agent will return offline evals + online evals + hallucination monitoring + staged rollout.

## The AI Data Product shape (optional — for data-heavy products)

If the product is primarily a data product (dashboard, API, embedded analytics with AI on top), structure the MVP around three building blocks:

### 1. Data
- **Sourcing**: internal, free/public, purchased
- **Prep pipeline**: ingest → curate → serve. Factor in prep, compute, storage costs.
- **Freshness**: batch cadence or streaming
- **Bias & skew evaluation**: demographic, temporal, sampling
- **Data quality**: labeled correctly, documented lineage, no missing values

### 2. Model
- **Model type**: regression, classification, clustering, NLP/LLM, hybrid
- **Applying the model**: how model outputs map to user-facing outcome
- **Success measurement**: F1, precision/recall, AUC — anchored on known ground truth
- **Compliance**: PII/PHI/PCI properly handled
- **Cost & lifecycle**: training cost, retraining cadence, drift monitoring
- **Build vs buy**: vendor foundation model or custom

### 3. UI
- Dashboards / embedded widgets
- Chatbots / conversational interfaces
- APIs for downstream systems
- Alerts / notifications
- Match to persona preference

## Execution plan (4 phases)

| Phase | Focus |
|---|---|
| **Initiation** | Lock problem statement + success metrics + build SME gold set + Legal/Compliance alignment |
| **Execution** | Build model/pipeline + integrate into user UI + offline eval gates |
| **Rollout** | Shadow → 1% → 10% → 50% → 100% with kill switch at every gate |
| **Post-rollout** | Drift monitoring, quarterly retraining, user feedback loop, expansion playbook |

## Common AI-branch anti-patterns

- **"We'll add evals later"** — no. Evals belong in the PRD.
- **"We'll monitor in production"** without offline gates — no. Offline is the gate.
- **"The LLM is smart, it'll figure it out"** — ungrounded generation in production = inevitable hallucination.
- **No kill switch** — AI products in production need a named owner who can pull in minutes.
- **"Accuracy is 95%"** without slicing — overall numbers hide disparate impact. Slice always.
