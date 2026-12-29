# Architecture

For plugin maintainers and contributors. New users should start with the [README walkthrough](README.md#try-it-in-claude-code), then use [USAGE.md](USAGE.md) for scenarios. This page explains internal components; the README shows the user workflow.

---

## Design philosophy

PM Design Coach has four load-bearing principles. Every architectural decision follows from these.

### 1. Enforce the hard steps, delegate the specialist work

Most PM failure happens at three steps: hypothesis (vague), metrics (vanity), evals (missing). The plugin's job is to *force* these steps to happen *and* to delegate them to focused specialists who can produce defensible artifacts.

**Implication**: skills orchestrate the flow; agents do the deep work. A skill that tries to do everything is a skill that produces mush at the hard steps.

### 2. Traceability beats elegance

A product succeeds when its North Star moves because of the feature the team shipped. That causal chain — problem → hypothesis → MVP → metric → outcome — is fragile. Every step is an opportunity for the metric to silently drift.

**Implication**: every artifact (hypothesis, metric tree, epic, story) traces back to the problem statement. The traceability check at Step 8 blocks progress if the chain breaks.

### 3. Push back by default

Soft guidance produces soft output. The plugin pushes back — rejects "all users," rejects output metrics, rejects AI without justification, refuses XXL stories, refuses to skip Data instrumentation.

**Implication**: agents include explicit "when to refuse" sections. Skills have gates that block progress. The plugin's value is in what it won't let you do.

### 4. Progressive disclosure over kitchen sink

Reference docs are loaded only when their step is active. The hero SKILL.md stays lean. A 2,000-line single file is unmaintainable and triggers on too much.

**Implication**: each skill is ≤200 lines; details live in `references/`. Skills explicitly state when to load which reference.

---

## Component model

```
Commands ──────────► Skills ──────► Reference docs (loaded on demand)
                        │
                        └──────────► Agents (delegated specialist work)
```

### Commands (`commands/*.md`)
Thin entry points. Each command invokes one skill and optionally provides initial arguments.

### Skills (`skills/<name>/SKILL.md` + `references/`)
Orchestrators. Walk the user through a workflow. Delegate to agents at hard steps. Manage session files.

### Agents (`agents/*.md`)
Specialists. Focused on one output type (hypothesis, metric tree, eval plan, epic breakdown, user stories). Include "when to refuse" sections.

### Reference docs (`skills/<name>/references/*.md`)
Loaded on demand by a skill. Contain detailed framework, worked examples, checklists, templates.

### Standalone prompts (`prompts/*.md`)
Self-contained versions for non-Claude-Code users. Each prompt bundles the equivalent skill + agent logic into one pasteable chunk.

---

## Skill-agent map

| Skill | Agents it delegates to | When |
|---|---|---|
| `product-design` | `hypothesis-sharpener` | Step 6 (hypothesis) |
| | `metrics-architect` | Step 8 (metric tree) |
| | `ai-eval-designer` | Step 9 (AI only) |
| `metric-diagnosis` | (none — walks solo) | — |
| `prd-review` | (none — scores solo) | — |
| `design-iterate` | `hypothesis-sharpener` | If hypothesis changes |
| | `metrics-architect` | If metrics change |
| | `ai-eval-designer` | If evals change |
| `generate-epics` | `epic-architect` | Always |
| `generate-stories` | `story-writer` | Always |
| `update-delivery-plan` | `epic-architect` | For stale epics |
| | `story-writer` | For stale stories |

---

## Gates (the plugin's core value)

Three gates are enforced at specific points in the flow:

### Gate 1 — AI vs Conventional Decision (Step 1.5)
**File**: `skills/product-design/SKILL.md` (gate logic) + `skills/product-design/references/ai-vs-conventional-decision.md` (framework)

Forces PMs to justify AI (6 traits + baseline question) before branching. Prevents over-direction (AI because trendy) and under-direction (dismissing AI when it fits).

### Gate 2 — Outcome Discipline (Step 3)
**File**: `skills/product-design/SKILL.md` (gate logic) + `skills/product-design/references/outcomes-and-traceability.md` (framework)

3-question outcome test rejects output metrics (feature usage, acceptance rate) as North Stars.

### Gate 3 — Traceability Check (Step 8 end)
**File**: `agents/metrics-architect.md` (enforcement) + `skills/product-design/references/outcomes-and-traceability.md` (framework)

Verifies `Problem metric === Hypothesis metric === North Star`. Blocks progress if the chain breaks.

---

## Session files

### Location
`./pm-design-coach/` in the user's working directory. One project per directory.

### Files

```
./pm-design-coach/
├── design.md           # Produced by /design and /iterate
├── epics.md            # Produced by /epics and /update-plan
├── stories.md          # Produced by /stories and /update-plan
├── jira-import.csv     # Produced by /stories and /update-plan
└── CHANGELOG.md        # Append-only; written by /iterate and /update-plan
```

### Rationale for file-based state
- **Portable** — commit to git, share via PR, review in any editor
- **Diffable** — markdown + CSV both readable in git diffs
- **Transparent** — no hidden state; the file IS the state
- **LLM-agnostic** — doesn't require Claude Code's memory system

### Why one project per directory
Keeps the mental model simple. If you want multiple concurrent projects, use multiple directories (as you would with git repos).

---

## The 9-step flow (reference for contributors)

```
Step 1   — Clarify (user, geo, goal, timeline, resources)
Step 1.5 — AI vs Conventional gate ◄── Gate 1
Step 2   — State assumptions
Step 3   — Problem statement + OUTCOME test ◄── Gate 2
Step 4   — Pick ONE user type
Step 5   — List pain points, pick ONE
Step 6   — Hypothesis (delegate to hypothesis-sharpener)
Step 7   — Solutioning (1–3 solutions, pick MVP)
Step 8   — MVP + metric tree (delegate to metrics-architect)
           + TRACEABILITY check ◄── Gate 3
Step 9   — Evals (AI only; delegate to ai-eval-designer)
Summary  — 1-page close with full chain restated
```

For conventional products, Step 9 is skipped.

---

## Extending the plugin

### Adding a new skill

1. Create `skills/<new-skill>/SKILL.md` with YAML frontmatter (`name`, `description`)
2. Keep the SKILL.md ≤200 lines; put details in `skills/<new-skill>/references/*.md`
3. If the skill triggers an agent, create or reuse an agent in `agents/`
4. Add a slash command in `commands/<name>.md` if explicit invocation makes sense
5. Update README.md and USAGE.md
6. Add to CHANGELOG under `[Unreleased]`
7. Update plugin.json version per semver

### Adding a new agent

1. Create `agents/<new-agent>.md` with YAML frontmatter (`name`, `description`, `tools`)
2. Include mandatory sections: "Required inputs", "Output format", "When to push back / refuse", "Hand-off"
3. State which skills invoke this agent
4. Update CHANGELOG + README

### Adding a worked example

1. Add to `skills/product-design/references/example-<industry>-<product>.md`
2. Walk all 9 steps (or 8 for conventional)
3. Final summary must include the traceability chain
4. Add to README's "worked examples" list
5. Link from `skills/product-design/SKILL.md` reference material section

### Adding a new ticket-system output format

Currently Jira-only. To add Linear / GitHub / Asana:

1. Add `skills/generate-stories/references/<system>-mapping.md`
2. Update `story-writer` agent to produce the alternate output
3. Update `generate-stories` SKILL.md to let user pick the output format
4. Update USAGE.md FAQ

---

## Versioning

- **Major (X.0.0)** — breaking changes to skill behavior, file formats, or framework
- **Minor (1.X.0)** — new skills, agents, commands, worked examples, gates
- **Patch (1.2.X)** — bug fixes, trigger-phrase tuning, doc improvements

Update `plugin.json` + CHANGELOG.md with every change.

---

## Testing

Currently informal. To test a change:

1. Install the local plugin (`/plugin install /path/to/pm-design-coach`)
2. Run the affected skill end-to-end on a realistic scenario
3. Verify session files are written correctly
4. Verify the three gates still fire
5. Run the GitHub Actions `validate.yml` locally (or push a PR to trigger it)

Future: automated eval suite for skill responses. Not in v1.2.

---

## Known limitations

- **One project per working directory** — no multi-project management
- **No bi-directional Jira sync** — plugin is source of truth; Jira is read-only target
- **English-only** — framework and reference docs are English; LLMs can respond in other languages but the framework terms stay English
- **No telemetry** — intentional; can't see how the plugin is being used in the wild
- **PM-sized acceptance criteria** — not dev-ready specs; engineers still refine during sprint planning
