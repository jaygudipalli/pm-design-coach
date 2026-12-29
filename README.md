# PM Design Coach

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.3.1-blue.svg)](CHANGELOG.md)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](CODE_OF_CONDUCT.md)

**A Claude Code plugin that walks any product manager from vague idea → sharp hypothesis → prioritized MVP → measurable outcome metrics → launch-ready eval plan → epics → user stories → Jira-importable backlog.**

Works for both **AI products** (with full eval scaffolding) and **conventional products** (without the eval machinery that doesn't apply).

Built for PMs at every level — new PMs learning the craft, senior PMs pressure-testing a PRD before review, and PMs preparing for product-design interviews.

---

## Table of contents

- [What's inside](#whats-inside)
- [The three gates (the plugin's core value)](#the-three-gates-the-plugins-core-value)
- [Install](#install)
- [Quick start](#quick-start)
- [The 9-step framework](#the-9-step-framework)
- [End-to-end flow](#end-to-end-flow-design--delivery)
- [Why this plugin exists](#why-this-plugin-exists)
- [Docs](#docs)
- [Contributing](#contributing)
- [License](#license)

---

## What's inside

### 7 skills (workflows)

| Skill | When it triggers | What it does |
|---|---|---|
| `product-design` | "design a product", "scope an MVP", "turn this idea into a PRD" | 9-step Socratic walkthrough from idea to shippable MVP |
| `metric-diagnosis` | "metric dropped", "DAU is down", "what happened to our conversion" | 6-step playbook for sudden metric change |
| `prd-review` | "review my PRD", "audit this spec", "is this PRD ready" | Audits an existing PRD against a 9-dimension rubric + traceability check |
| `design-iterate` | "change the design", "update the hypothesis" | Modifies a prior design; re-runs gates; flags stale downstream |
| `generate-epics` | "generate epics", "create delivery plan" | Workstream-organized epics with dependencies and outcome AC |
| `generate-stories` | "generate stories", "break down the epics" | INVEST stories with Jira-importable CSV |
| `update-delivery-plan` | "update the plan", "regenerate affected epics" | Propagates design changes into existing epics/stories |

### 5 agents (specialists called by the skills)

| Agent | Called at | Produces |
|---|---|---|
| `hypothesis-sharpener` | Design Step 6 | Testable, falsifiable X→Y hypothesis with timeline + guardrails |
| `metrics-architect` | Design Step 8 | Full metric tree: North Star + leading + guardrails + counter |
| `ai-eval-designer` | Design Step 9 (AI only) | Offline evals + online evals + hallucination monitoring + rollout gates |
| `epic-architect` | `/epics` | Workstream-organized epic breakdown + dependency graph |
| `story-writer` | `/stories` | INVEST stories + Jira CSV |

### 7 slash commands

| Command | Starts |
|---|---|
| `/design` | New product design session |
| `/diagnose` | Metric-drop diagnosis |
| `/review` | PRD audit |
| `/iterate` | Modify an existing design |
| `/epics` | Generate epics from a finalized design |
| `/stories` | Generate user stories + Jira CSV from epics |
| `/update-plan` | Propagate design changes into epics/stories |

### 6 fully worked examples

- **AI, consumer mobility** — Uber Earnings Planner for drivers
- **AI, consumer edtech** — Career Coach for new grads
- **AI, retail hybrid** — Grocery Smart Basket + Freshness Signals
- **AI, B2B healthcare (regulated)** — Claims review copilot
- **Conventional, B2B SaaS** — Onboarding activation checklist
- **Conventional, B2C fintech** — Fraud alert feature

### Reference library

- AI-branch vs conventional-branch guidance
- AI vs Conventional decision framework (6 traits, 2-question gate)
- Outcomes & traceability framework
- Common traps checklist (12 traps)
- Metric-drop worked example
- PRD scoring rubric
- Epic structure template
- Story structure template (INVEST)
- T-shirt estimation guide
- Jira CSV mapping + import instructions
- 1-page cheat sheet

### Open-source governance

- [MIT License](LICENSE)
- [Code of Conduct](CODE_OF_CONDUCT.md) — Contributor Covenant 2.1
- [Security Policy](SECURITY.md)
- [Changelog](CHANGELOG.md) — Keep a Changelog format
- [Contributing Guide](CONTRIBUTING.md)
- GitHub issue + PR templates
- CODEOWNERS
- Basic CI validation

---

## The three gates (the plugin's core value)

The plugin enforces three decisions that PMs most often skip or get wrong. These gates are what separate this plugin from a generic "walk me through the framework" chatbot.

### Gate 1 — AI vs Conventional Decision (Step 1.5)

**The problem it solves**: PMs over-direct (add AI because trendy) or under-direct (dismiss AI when it's the only way).

**The gate**: 6 traits that justify AI (variance, perishable signals, unstructured intent, fuzzy patterns, generative output, open-ended search) + a 2nd question — "could a conventional baseline cover 70% at 10% of the cost?"

**What happens**: PM must name the matching traits and justify why conventional won't cover it. If baseline covers it, conventional MVP ships first; AI deferred to Phase 2.

### Gate 2 — Outcome Discipline (Step 3)

**The problem it solves**: PMs pick output metrics (feature usage, acceptance rate, plans created) as North Stars. Output metrics always move; outcomes often don't.

**The gate**: 3-question outcome test — (1) does the business measurably improve, (2) un-gameable if 10x'd by any means, (3) traceable to the problem statement.

**What happens**: output metrics get rewritten as the outcomes they serve. "AI Overview usage" → "multi-turn research session share."

### Gate 3 — Traceability Check (Step 8 end)

**The problem it solves**: metrics silently drift across Steps 3 → 6 → 8. The product "succeeds" on its own metrics while the business doesn't move.

**The gate**: `Problem metric === Hypothesis metric === North Star`. Enforced by `metrics-architect`.

**What happens**: if the chain is broken, the plugin blocks progress until you reconcile — usually by rewriting Step 3 with the sharper metric or rewriting Step 8 to match Step 3.

---

## Install

### Claude Code

```bash
/plugin install pm-design-coach
```

### Non-Claude-Code users

Copy the raw prompts from [`/prompts/`](prompts/) into any LLM (ChatGPT, Claude.ai, Gemini). Each prompt is fully self-contained with the framework inlined.

Full install guide: [INSTALL.md](INSTALL.md)

---

## Quick start

### Design a new product

```
/design

Design an AI-powered research assistant for product managers.
```

The plugin walks the 9-step flow, Socratically. Writes to `./pm-design-coach/design.md`.

### Diagnose a metric drop

```
/diagnose

Trial-to-paid conversion dropped 12% WoW. US only. Cliff on Monday.
```

6-step playbook starting with the instrumentation check.

### Review a PRD

```
/review

Here's my PRD: [paste or @file]
```

Scored against the 9-dimension rubric (10 if AI product) + traceability check with specific critical gaps surfaced.

### Full design → delivery pipeline

```
/design              # produces design.md
/epics               # produces epics.md
/stories             # produces stories.md + jira-import.csv
```

Import the CSV into Jira. Ship.

### Change the design after stakeholder feedback

```
/iterate

Change the target user to "mid-career switchers" instead of new grads.
```

Rewrites affected sections, re-runs gates, flags stale epics.

```
/update-plan         # regenerates affected epics + stories
```

Full usage guide: [USAGE.md](USAGE.md)

---

## The 9-step framework

Every product design moves from **clarification → scoping → user → pain point → hypothesis → solution → MVP → metrics → evaluation.** No skipping to solutions.

1. **Clarify** — user segment, geography, business goal, timeline, resources
   - **1.5 — AI vs Conventional gate** (mandatory): 6 traits? baseline covers 70%? → AI / Conventional / Hybrid, with reasoning
2. **State assumptions** — so the user can redirect early
3. **Problem statement** — `product + user + location + goal + OUTCOME metric X→Y + timeline` (passes 3-question outcome test)
4. **Pick a specific user type** — breadth kills depth
5. **List pain points** — pick one tight cluster
6. **Hypothesis statement** — testable, falsifiable X→Y with timeline and guardrail (→ `hypothesis-sharpener`)
7. **Solutioning** — 1–3 solutions, prioritized Impact × Effort; pick MVP
8. **MVP definition** — inputs, outputs, happy/unhappy paths, risks, metrics (→ `metrics-architect`)
   - **Traceability check**: `Problem metric === Hypothesis metric === North Star`. Broken chain → go back and fix.
9. **Evals** — offline + online + hallucination/safety + rollout gates (AI only) (→ `ai-eval-designer`)

For conventional products, Step 9 is skipped and Step 8's risk section is lighter. Everything else is the same.

---

## End-to-end flow (design → delivery)

```
/design
  └── writes ./pm-design-coach/design.md (with traceability check)
       │
       ▼
/epics
  └── writes ./pm-design-coach/epics.md (workstream-organized)
       │
       ▼
/stories
  └── writes ./pm-design-coach/stories.md + ./pm-design-coach/jira-import.csv
       │
       ▼
   (Import CSV into Jira)

   ──── Design changes after launch? ────

/iterate
  └── updates design.md + flags stale epics/stories
       │
       ▼
/update-plan
  └── regenerates affected epics + stories + jira-import.csv
  └── appends to CHANGELOG.md
```

All session files live in `./pm-design-coach/` in your working directory. Commit to git for version control.

---

## Why this plugin exists

The product-design interview question is really just the standard PM job compressed into 45 minutes. The same framework that lands senior PM offers is the one that produces strong PRDs on the job.

Most PMs — even experienced ones — skip steps:

- Jump to solutions before clarifying
- Pick "all users" because it's safer
- Restate the mission as the hypothesis
- Track a North Star without guardrails
- **Add AI because it's trendy — or dismiss AI when it's the only thing that would work**
- **Pick output metrics (feature usage, acceptance rate) instead of outcome metrics** (revenue, retention, handle time)
- **Let the metric drift silently across the problem → hypothesis → North Star chain**
- Ship AI products without an eval plan

This plugin enforces the full flow. Every. Single. Time.

Including:
- The **AI-vs-Conventional decision gate** (Step 1.5) — forces PMs to justify AI with trait matching and baseline comparison
- The **outcome discipline** (Step 3) — rejects output metrics as North Stars via the 3-question test
- The **traceability check** (Step 8) — blocks progress if `Problem metric !== Hypothesis metric !== North Star`
- The **delivery pipeline** (`/epics` + `/stories`) — carries the traceability discipline all the way to the Jira backlog

---

## Docs

- **[USAGE.md](USAGE.md)** — detailed usage scenarios for every command
- **[INSTALL.md](INSTALL.md)** — install for Claude Code, local checkout, or standalone
- **[ARCHITECTURE.md](ARCHITECTURE.md)** — for maintainers and contributors
- **[CONTRIBUTING.md](CONTRIBUTING.md)** — how to contribute
- **[CHANGELOG.md](CHANGELOG.md)** — version history
- **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** — Contributor Covenant
- **[SECURITY.md](SECURITY.md)** — security policy + privacy stance

---

## Contributing

PRs welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Especially useful contributions:
- New worked examples (industries, product types)
- Better trigger phrasing for skill descriptions
- Rubric refinements based on PRD reviews that didn't match
- Additional ticket-system output formats (Linear, GitHub Issues, Asana)

---

## License

MIT — see [LICENSE](LICENSE).

## Attribution

This plugin encodes product-management best practices accumulated across the PM community over decades. Key frameworks referenced:

- **HEART** (Happiness, Engagement, Activation, Retention, Task success) — Kerry Rodden et al., Google
- **AARRR (Pirate Metrics)** — Dave McClure
- **INVEST** (story quality) — Bill Wake
- **Working Backwards** (press release / FAQ structure) — Amazon
- **Jobs To Be Done** (user-centric framing) — Clayton Christensen et al.

The plugin's gates (AI vs Conventional, Outcome Discipline, Traceability) are the plugin's own synthesis based on observed PM failure patterns.
