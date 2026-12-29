# Worked Example — AI Claims Review Copilot (Healthcare, Regulated)

**Product type:** AI (Generative LLM + retrieval grounded on policy library)
**Industry:** B2B healthcare — payment integrity for health insurance payers
**User:** Internal clinical reviewers at a payment-integrity vendor
**Timeline:** 6-month MVP
**Regulatory context:** HIPAA

A fully worked walk-through for a B2B AI product in a heavily regulated vertical. Shows how the AI branch handles compliance, auditability, and human-in-the-loop requirements.

---

## Healthcare glossary (used throughout)

- **Payer** — health insurance company (customer of this product)
- **Provider** — doctor, hospital, or clinic that submits bills
- **Claim** — the bill a provider sends to a payer after treating a patient
- **Payment Integrity (PI)** — making sure the payer pays the right amount to the right provider for the right service
- **CPT / HCPCS / ICD-10** — standardized medical codes describing procedure/diagnosis
- **Medical policy** — the payer's rulebook for what's covered under what conditions
- **HIPAA** — US privacy law for health data
- **PHI** — Protected Health Information
- **BAA** — Business Associate Agreement (HIPAA contract with a vendor processing PHI)
- **Clinical reviewer** — nurse or coder who inspects flagged claims and decides outcomes
- **SME** — Subject-matter expert (senior clinical reviewers)

## Step 1 — Clarifications

- **AI type**: Hybrid — GenAI on top of existing predictive models
- **Customer**: Internal clinical reviewers (not external payer-facing)
- **Product line**: Payment Integrity — Claim Accuracy
- **Scope**: US commercial claims (so HIPAA + CMS rules)
- **Business goal**: Operational efficiency (throughput + accuracy) — per-claim savings yield is the revenue model
- **Timeline**: 6-month MVP
- **Regulatory**: HIPAA, SOC2; vendor BAA with cloud AI provider required

**Why internal first**: fastest way to build defensible, grounded AI with real feedback loops before putting anything in front of a payer executive.

## Step 2 — Assumptions

- Hybrid AI (GenAI + existing predictive layer)
- Users: internal clinical reviewers serving US payers
- Product line: Payment Integrity — Claim Accuracy
- MVP in 6 months, no hard resource constraint
- Azure OpenAI or Bedrock with BAA (not a direct OpenAI API call)

## Step 3 — Problem statement

> We are designing an **AI-assisted claim-review copilot** that helps **mid-tenure clinical reviewers** adjudicate payment-integrity findings on **US commercial claims** by moving **average handle time from ~15 min → ~5 min per claim** and **first-pass accuracy from ~85% → ≥95%** within **2 quarters**.

Directly tied to the revenue model: per-claim savings yield.

## Step 4 — Pick a user type

Three reviewer personas:
1. **Senior reviewers** — fast, pattern-driven, don't need heavy guardrails
2. **Mid-tenure reviewers** ← **pick this one** — bulk of throughput, directly drive savings, can benefit from AI without the heavy safety wheels new reviewers need
3. **New reviewers** — need heavy training, AI would be premature

**Why mid-tenure**: largest population, directly drive throughput and savings, sweet spot for AI augmentation (senior know too much, new know too little).

## Step 5 — Pain points

When a reviewer opens a flagged claim they must:
- Read the claim, EOB, provider contract, medical policy, and member history
- Cross-reference CPT/HCPCS/ICD-10 codes against policy rules
- Decide: **pay, deny, pend** (hold), or **route to FWA/SIU**

Pain points:
1. **Context assembly** ← **pick this one** — hunting across 4–6 systems for one claim's full story
2. **Policy lookup** — thousands of versioned, payer-specific medical policies ← **and this**
3. Decision overload — accuracy decays late in shift
4. Documentation — every decision needs an auditable rationale
5. Variability — two reviewers don't always agree on the same claim

## Step 6 — Hypothesis (delegated to `hypothesis-sharpener`)

> If we give **mid-tenure clinical reviewers** a **GenAI copilot that pre-assembles claim context, surfaces the right policy citations, and drafts an audit-ready rationale**, they will **adjudicate claims faster and more consistently**, moving **handle time from 15 → 5 min (≥60% reduction)** and **inter-rater agreement from 78% → >92%** within **2 quarters**, without degrading **savings yield per claim** or **triggering payer dispute rate (must stay ≤2%)**.

## Step 7 — Solutions

| Solution | Impact | Effort | Risk | MVP |
|---|---|---|---|---|
| **Claim Context Summarizer** | High — biggest time sink | Medium | Medium (hallucination) | ✅ Phase 1 |
| **Policy RAG Copilot** | High — reduces lookup friction | Medium-High (RAG infra) | Medium | Phase 2 |
| **Rationale Drafter** | Medium — audit-sensitive | Medium | High (compliance) | Phase 3 |

**MVP decision**: **Context Summarizer first**. Highest leverage, lowest regulatory risk (nothing goes external), generates the labeled feedback data needed to safely train Phases 2 and 3.

## Step 8 — MVP definition + metrics

**Inputs:**
- Claim in 837 format (EDI standard payers use for electronic claims)
- EOB history, member eligibility, provider contract metadata
- Policy library
- Prior reviewer notes

**Outputs:**
- Structured one-page brief
- Plain-English "why this claim was flagged"
- Top-3 policy citations with deep links
- Confidence score

**Happy path:**
1. Reviewer opens worklist, selects flagged claim
2. Copilot generates brief in <3s with confidence score
3. Reviewer scans brief, clicks through to source docs if needed
4. Reviewer makes decision; copilot captures accurate/missed/wrong feedback
5. Handle time logged; feedback feeds eval loop

**Unhappy paths:**
- Latency > 10s → fall back to legacy UI with visible banner
- Confidence < 70% → suppress AI summary, show raw data only
- Missing source data → clearly label the gap rather than fabricate
- Copilot down → legacy workflow untouched (no blocking dependency)

**Risks (AI + regulated-industry specific):**
- **Hallucination on clinical facts** → *mitigation*: strict RAG, every fact linked to a source document
- **PHI exposure** → *mitigation*: contained inference environment (Azure OpenAI or Bedrock with no data retention), BAA in place, prompt-level audit logging
- **Bias** → *mitigation*: slice-based evals across specialty, geography, member demographic
- **Reviewer over-reliance** → *mitigation*: confidence scores, mandatory human decision, periodic "AI-off" audits
- **Audit defensibility** → *mitigation*: every AI-assisted claim produces a reproducible trail for payer and CMS audits

### Metrics (delegated to `metrics-architect`)

**North Star:** Average handle time per flagged claim

**Leading indicators:**
| Horizon | Metric | Target |
|---|---|---|
| Day 1 | Reviewer logs in and uses copilot ≥1x | 90% of eligible |
| Day 7 | Copilot used on ≥50% of flagged claims | 60% of reviewers |
| Day 30 | Copilot acceptance rate (reviewer uses brief as-is) | ≥60% |
| Day 60 | Handle time reduction vs baseline | ≥40% |

**Guardrails:**
| Metric | Halt threshold |
|---|---|
| Savings yield per claim | Drop > 5% vs baseline |
| Payer dispute rate | > 2% |
| PHI incidents | Any (must stay at 0) |
| Copilot latency p95 | > 5s |

**Counter-metrics:**
| Metric | Watch for |
|---|---|
| First-pass accuracy on audit sample | Handle time down but accuracy down = reviewers rubber-stamping AI |
| Reviewer CSAT (quarterly) | NS up but CSAT down = tool is adding cognitive burden not reducing it |

## Step 9 — AI Evals (delegated to `ai-eval-designer`)

**What "good" looks like**: summary is factually grounded in claim record, surfaces correct policy, reviewers accept ≥80% of the time without major edits.

**Offline evals:**
- **Gold set**: 500 SME-labeled claims
- **Targets**:
  - Groundedness ≥ 98% (zero tolerance for fabrication on PHI)
  - Policy retrieval precision@3 ≥ 90%
  - Factual-error rate < 1%
- **Slicing**: by specialty, by claim type, by payer, by member demographic (where legal)

**Online evals:**
- Live handle time, acceptance rate, savings yield
- Weekly SME audit of 50 random outputs
- Refresh gold set quarterly from live samples

**Hallucination monitoring:**
- Auto-flag any output referencing entities not present in source record
- Daily automated groundedness check on sample
- User "report wrong" affordance always visible

**Compliance:**
- HIPAA: BAA with Azure OpenAI / Bedrock, no data retention by model provider
- SOC2: audit logging for every prompt/response/decision
- Model card published, explainability path for every AI-assisted decision

**Rollout gates:**
1. Shadow mode — AI generates summaries internally, reviewers don't see them; compare to post-hoc SME review (4 weeks)
2. 1 reviewer team pilot (4 weeks)
3. 10% of reviewers (4 weeks)
4. 50% (4 weeks)
5. 100%

Kill switch: PM on-call + Clinical lead, feature flag, fallback to legacy UI in <2 min.

---

## Execution plan (4 phases)

| Phase | Weeks | Focus |
|---|---|---|
| **Initiation** | 1–4 | Lock PRD, build SME gold set, align Legal/Compliance, BAA with cloud provider |
| **Execution** | 5–16 | Build RAG pipeline on Azure (ADLS → Azure AI Search → Azure OpenAI), integrate into reviewer UI |
| **Rollout** | 17–22 | Shadow → 1 team → 10% → 50% → 100%, kill switch at every gate |
| **Post-rollout** | 23+ | Model monitor, drift alerts, quarterly retraining, expansion into other PI product lines |

---

## Final summary

- **Mission:** Make every clinical reviewer 3x faster and measurably more accurate
- **North Star:** Average handle time per flagged claim
- **Target user:** Mid-tenure clinical reviewers
- **MVP:** Claim Context Summarizer — HIPAA-contained GenAI + RAG
- **Risks (mitigated):** Hallucination (strict grounding), PHI (BAA + VPC inference), bias (sliced evals), audit defensibility (reproducible trail), reviewer trust (confidence scores + human-in-loop)
- **Success metrics:** 15 → 5 min handle time, 85% → 95% accuracy, savings yield guardrail, zero PHI incidents
- **Why this wins:** Directly scales per-claim savings engine; defensible under payer and CMS audits; same pattern extends across adjacent product lines
