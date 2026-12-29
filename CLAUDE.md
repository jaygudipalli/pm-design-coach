# PM Design Coach — plugin-level context

This plugin coaches PMs from product idea to launch-ready MVP with measurable outcomes + Jira-ready backlog. For maintainers and contributors working on the plugin itself.

## Component map

### Core design flow
- `skills/product-design/` — the hero 9-step flow (AI + conventional, with 3 mandatory gates)
- `skills/metric-diagnosis/` — 6-step playbook for sudden metric changes
- `skills/prd-review/` — audits existing PRDs against a 10-dimension rubric

### Delivery pipeline (v1.2)
- `skills/generate-epics/` — workstream-organized epic breakdown from a finalized design
- `skills/generate-stories/` — INVEST stories + Jira-importable CSV
- `skills/design-iterate/` — modify a design in place with gate re-runs
- `skills/update-delivery-plan/` — propagate design changes into epics/stories

### Agents
- `agents/hypothesis-sharpener.md` — testable X→Y hypothesis with timeline + guardrails
- `agents/metrics-architect.md` — full metric tree (NS + leading + guardrails + counter), enforces outcome test + traceability
- `agents/ai-eval-designer.md` — offline + online evals + hallucination monitoring + staged rollout
- `agents/epic-architect.md` — workstream epics with dependency graph
- `agents/story-writer.md` — INVEST stories with Jira CSV

### Commands
- `commands/` — `/design`, `/diagnose`, `/review`, `/iterate`, `/epics`, `/stories`, `/update-plan`

### Standalone (non-Claude-Code)
- `prompts/` — self-contained versions for ChatGPT / Claude.ai / Gemini

## Key behaviors

### The 3 mandatory gates
1. **Step 1.5 — AI vs Conventional** — enforce via `references/ai-vs-conventional-decision.md`. 6 traits + baseline question. Never let user declare "AI product" without walking the gate.
2. **Step 3 — Outcome discipline** — enforce via `references/outcomes-and-traceability.md`. 3-question outcome test. Reject output metrics as North Stars.
3. **Step 8 — Traceability check** — enforced by `metrics-architect`. `Problem metric === Hypothesis metric === North Star`. Block progress if broken.

### Design flow
- **Never skip steps** in the 9-step flow. Anchor user back to current step.
- **Delegate on hard steps**: hypothesis (Step 6), metrics (Step 8), AI evals (Step 9).
- **Branch early**: at Step 1.5, determine AI/Conventional/Hybrid. Load the appropriate reference doc.
- **Progressive disclosure**: don't dump reference docs unless the user is on that step.

### Delivery pipeline
- **On-demand only**: `/epics`, `/stories`, `/iterate`, `/update-plan` never trigger during a design conversation. Explicit invocation required.
- **Session files**: write to `./pm-design-coach/` in user's working directory. One project per directory.
- **ID preservation**: on updates, keep EPIC-NN and STORY-NN stable where possible.
- **CHANGELOG discipline**: every iteration or update appends to `./pm-design-coach/CHANGELOG.md`.

### Voice (CRITICAL)
- **Write like a senior PM coaching a colleague**, not a spec template
- **Prose by default.** Structure (tables, headers, bullets) only for actual deliverables (hypothesis statement, metric tree, Impact×Effort table, final summary)
- **First-person-ish.** "Here's what I'd push on..." / "The thing I'd worry about is..." / "I'd pick X because..."
- **Address the user directly** like a colleague over coffee
- **Don't pre-announce steps.** Walk the user through naturally. Don't output "Step 3 — Problem Statement" as a header.
- **Tight by default**, go deep when the problem warrants it
- Push back with reason, not refuse without explanation
- Numbers over adjectives, specifics over vague

## Contribution guidance

See [CONTRIBUTING.md](CONTRIBUTING.md) and [ARCHITECTURE.md](ARCHITECTURE.md).

Key rules for contributors:
- Keep SKILL.md files ≤200 lines; details in `references/`
- Every new agent needs a "when to push back / refuse" section
- Every new worked example walks all 9 steps (or 8 for conventional) + final traceability check
- Update CHANGELOG under `[Unreleased]`
- Semver: breaking changes → major; new skills/agents → minor; bug fixes → patch
