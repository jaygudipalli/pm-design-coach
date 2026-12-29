# Usage Guide

Everything you can do with PM Design Coach, organized by scenario.

## Table of contents

1. [Quick orientation](#quick-orientation)
2. [Scenario 1: Design a new product from scratch](#scenario-1-design-a-new-product-from-scratch)
3. [Scenario 2: Diagnose a metric drop](#scenario-2-diagnose-a-metric-drop)
4. [Scenario 3: Review an existing PRD](#scenario-3-review-an-existing-prd)
5. [Scenario 4: Generate epics from a finalized design](#scenario-4-generate-epics-from-a-finalized-design)
6. [Scenario 5: Generate Jira-importable user stories](#scenario-5-generate-jira-importable-user-stories)
7. [Scenario 6: Change the design after stakeholder feedback](#scenario-6-change-the-design-after-stakeholder-feedback)
8. [Scenario 7: Propagate design changes into epics and stories](#scenario-7-propagate-design-changes-into-epics-and-stories)
9. [End-to-end worked flow](#end-to-end-worked-flow)
10. [Session files reference](#session-files-reference)
11. [FAQ](#faq)

---

## Quick orientation

PM Design Coach has three types of components:

- **Skills** — workflows the plugin runs with you (e.g., the 9-step design flow). Trigger automatically from natural language *or* via a slash command.
- **Agents** — specialists invoked by skills at the hardest steps (hypothesis, metrics, evals, epics, stories).
- **Commands** — slash-command entry points that start a specific skill explicitly.

| Command | Skill | What it does |
|---|---|---|
| `/design` | product-design | Walk any product idea through the 9-step design flow |
| `/diagnose` | metric-diagnosis | 6-step playbook for a sudden metric change |
| `/review` | prd-review | Audit an existing PRD against the rubric |
| `/iterate` | design-iterate | Modify a prior design; auto-updates affected sections |
| `/epics` | generate-epics | Produce workstream-organized epics from a design |
| `/stories` | generate-stories | Produce INVEST stories + Jira CSV from epics |
| `/update-plan` | update-delivery-plan | Propagate design changes into existing epics/stories |

All session output is written to `./pm-design-coach/` in your working directory.

---

## Scenario 1: Design a new product from scratch

You have a product idea (or your boss just handed you one) and need to get it from "build X" to a shippable MVP with measurable outcomes.

```
/design

Design a loyalty-program redesign for a mid-size restaurant chain.
```

**What happens:**

1. Coach asks clarifying questions (user, geography, business goal, timeline)
2. **Step 1.5 — AI vs Conventional Gate** — coach walks the 6 traits + conventional baseline test; you must justify AI if you want AI
3. Coach walks Steps 2–9, Socratically
4. At Step 6, delegates to `hypothesis-sharpener` for a testable X→Y hypothesis
5. At Step 8, delegates to `metrics-architect` for the full metric tree
6. **Mandatory Traceability Check** — `Problem metric === Hypothesis metric === North Star`
7. At Step 9 (AI products only), delegates to `ai-eval-designer` for eval plan
8. Writes the complete design to `./pm-design-coach/design.md`

**Time:** 20–40 minutes for a well-scoped product.

---

## Scenario 2: Diagnose a metric drop

A metric dropped overnight. Leadership wants an answer.

```
/diagnose

Our pickup repeat rate dropped 8% week-over-week.
Started Monday morning. All stores. Unexpected.
```

**What happens:**

1. Coach clarifies (metric, period, shape, segmentation, expected?)
2. **Step 2 — Instrumentation check first** (this catches ~25% of drops as reporting artifacts)
3. Coach walks the remaining 5 steps: MECE hypotheses, data gathering, segmentation, root cause, 3-horizon solutions
4. Produces an incident response with a communication plan

**Time:** 15–30 minutes.

---

## Scenario 3: Review an existing PRD

You wrote a PRD. Before sharing it with engineering, you want a critical review.

```
/review

Here's my PRD: [paste or reference a file]
```

**What happens:**

1. Coach reads the whole PRD
2. Scores against the 9-dimension rubric (10 if AI product)
3. Returns: verdict (SHIP / REVISE / REWORK), critical gaps, suggested improvements, strengths, anti-patterns detected
4. Specific line/section references for every issue

**Time:** 5–15 minutes for the coach; follow-up fixes up to you.

---

## Scenario 4: Generate epics from a finalized design

Your design is done. Time to plan delivery.

```
/epics
```

**What happens:**

1. Coach reads `./pm-design-coach/design.md`
2. Confirms scope (v1 only or include Phase 2/3 roadmap)
3. Delegates to `epic-architect`
4. Produces 6–10 epics organized by workstream (Backend / Frontend / Data / Infra / AI-ML / DevOps / Design / PM / GTM / Legal)
5. Includes dependency graph
6. Every epic traces back to a hypothesis step and outcome metric
7. Writes to `./pm-design-coach/epics.md`

**Time:** 5–10 minutes.

**Critical:** the Data epic is always P0 and ships first. The plugin refuses to skip instrumentation.

---

## Scenario 5: Generate Jira-importable user stories

Epics are done. Time for the backlog.

```
/stories
```

**What happens:**

1. Coach reads `./pm-design-coach/epics.md` and `./pm-design-coach/design.md`
2. Confirms scope (all epics or subset) and AC depth (default: PM-level with dev hints)
3. Delegates to `story-writer`
4. For each epic, produces 2–6 INVEST-validated stories
5. Each story: user-story format + Given/When/Then AC + 2–3 dev hints + T-shirt (S/M/L/XL) + Jira story points (2/3/5/8) + traceability
6. Writes two files:
   - `./pm-design-coach/stories.md` — human-readable
   - `./pm-design-coach/jira-import.csv` — ready for Jira CSV import

**Time:** 10–20 minutes depending on epic count.

See [jira-mapping.md](skills/generate-stories/references/jira-mapping.md) for how to import the CSV into your Jira instance.

---

## Scenario 6: Change the design after stakeholder feedback

Your VP saw the design and wants to change the target user.

```
/iterate

Change the target user from "part-time drivers" to "new drivers in their first 90 days".
```

**What happens:**

1. Coach reads `./pm-design-coach/design.md`
2. Identifies that this change affects Steps 5–8 (pain points, hypothesis, solutions, MVP, metrics)
3. Shows a preview of what will be rewritten vs flagged for your review
4. Delegates to specialist agents for the rewrites (`hypothesis-sharpener` for the new hypothesis, `metrics-architect` for updated metrics)
5. **Re-runs the mandatory traceability check**
6. Writes the updated `design.md`
7. Appends the change to `./pm-design-coach/CHANGELOG.md`
8. If `epics.md` or `stories.md` exist, flags affected items with ⚠️ STALE markers

**Time:** 10–20 minutes depending on change scope.

---

## Scenario 7: Propagate design changes into epics and stories

After `/iterate`, your epics and stories may be stale.

```
/update-plan
```

**What happens:**

1. Coach scans `epics.md` and `stories.md` for ⚠️ STALE markers
2. Classifies each affected item: minor update / major update / delete
3. Shows a change preview with your confirmation gate
4. Regenerates affected epics and stories while preserving IDs where possible
5. Regenerates `jira-import.csv`
6. Appends to CHANGELOG
7. Reports any manual Jira actions you need to take (deletions, re-parenting)

**Time:** 5–15 minutes.

---

## End-to-end worked flow

Real sequence for a greenfield product:

```bash
# Day 1 — design
/design
# ... 30 minutes of Socratic conversation ...
# → writes ./pm-design-coach/design.md

# Day 1 — plan delivery
/epics
# → writes ./pm-design-coach/epics.md (8 epics)

/stories
# → writes ./pm-design-coach/stories.md (32 stories)
# → writes ./pm-design-coach/jira-import.csv

# Day 1 — import to Jira
# (see jira-mapping.md for instructions)

# Day 3 — VP review, scope changes
/iterate
# "Change timeline from 2 quarters to 1 quarter — drop Phase 2"
# → rewrites affected sections of design.md
# → flags 3 epics as stale

/update-plan
# → regenerates 3 epics, 9 stories
# → updates jira-import.csv
# → logs change to CHANGELOG.md
```

---

## Session files reference

Everything the plugin produces lives in `./pm-design-coach/` in your working directory.

| File | Produced by | Contents |
|---|---|---|
| `design.md` | `/design`, `/iterate` | The complete 9-step design + traceability check |
| `epics.md` | `/epics`, `/update-plan` | Workstream-organized epics with dependencies |
| `stories.md` | `/stories`, `/update-plan` | INVEST-format user stories |
| `jira-import.csv` | `/stories`, `/update-plan` | Jira CSV with standard field mapping |
| `CHANGELOG.md` | `/iterate`, `/update-plan` | Append-only log of changes |

**Recommended**: commit `./pm-design-coach/` to git. It gives you version history, review via PR, and share-via-link for stakeholders.

**NOT recommended**: editing the files by hand except for small tweaks. If you want substantive changes, use `/iterate` so the traceability check runs and CHANGELOG stays accurate.

---

## FAQ

### Can I use this without Claude Code?

Yes — see `/prompts/` for standalone versions you can paste into ChatGPT, Claude.ai, Gemini, or any LLM. Session-file persistence won't work automatically, but you can save output manually.

### How does the plugin know which design to work on?

One design per working directory. The plugin reads/writes `./pm-design-coach/` relative to wherever you ran Claude Code. If you want multiple concurrent designs, use multiple directories.

### What if my team uses Linear or GitHub Issues instead of Jira?

v1.2 outputs Jira CSV. For other systems:
- **Linear**: use the Jira CSV import workflow, then export from Linear to migrate
- **GitHub Issues**: manually copy from `stories.md` (each story's markdown block is import-ready)
- **Future**: open a feature request for first-class Linear / GitHub / Asana support

### Does the plugin send my data anywhere?

No. See [SECURITY.md](SECURITY.md#privacy). All files stay on your local filesystem.

### How much does one design session cost in LLM calls?

Varies by LLM. Rough order of magnitude for a full design + epics + stories:
- Opus 4.7: ~$3–8
- Sonnet 4.6: ~$0.80–2
- Haiku 4.5: ~$0.20–0.50

(Exact varies with your conversation length, model, and whether you re-run sections.)

### Can I customize the framework?

Yes — fork the plugin. All framework content is in markdown files under `skills/*/references/`. Edit, reinstall, submit a PR if you want to contribute back.

### What if I disagree with the plugin's pushback?

The plugin's pushback is based on observed PM failure patterns — not arbitrary rules. If the pushback doesn't fit your context, state your reasoning and proceed. The plugin's job is to force the decision, not override your judgment.
