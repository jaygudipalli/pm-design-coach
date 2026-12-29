# Change Propagation Map

When any Step in the design changes, specific downstream Steps are affected. This map tells the `design-iterate` skill what to rewrite and what to flag.

## The map

### Change to Step 1 (Clarifications: user segment, geography, business goal, timeline, resources)

- **Auto-rewrite:** none (Step 1 doesn't produce artifacts; it informs everything else)
- **Flag for review:** Step 1.5 (branch decision may change), Step 2 (assumptions), Step 3 (problem statement), Steps 4–9 (all downstream)
- **Rule:** if business goal or timeline changes, re-run entire flow — those are foundational

### Change to Step 1.5 (AI vs Conventional decision)

- **Auto-rewrite:** none directly, but branch loaded for Steps 8–9 changes
- **Flag for review:** Step 8 risks checklist (AI risks ≠ conventional risks), Step 9 (added if switching to AI, removed if switching to conventional)
- **Rule:** switching branches is a significant change; always confirm with the user and re-walk the gate

### Change to Step 3 (Problem statement)

- **Auto-rewrite:** Step 6 hypothesis metric must match; Step 8 North Star must match; traceability check re-run
- **Flag for review:** Step 7 solutions (may no longer match new problem), Step 8 MVP (may no longer serve new metric)
- **Rule:** problem statement is the contract — every downstream artifact traces back to it

### Change to Step 4 (User type)

- **Auto-rewrite:** Step 5 pain points (different users have different pains)
- **Flag for review:** Step 6 hypothesis (user is part of hypothesis), Step 7 solutions, Step 8 MVP, Step 8 metrics (may segment differently)
- **Rule:** user change often triggers full re-scope; recommend fresh `/design` if change is radical

### Change to Step 5 (Pain point)

- **Auto-rewrite:** Step 6 hypothesis (pain point drives hypothesis)
- **Flag for review:** Step 7 solutions, Step 8 MVP
- **Rule:** moderate change; usually contained to Steps 5–8

### Change to Step 6 (Hypothesis)

- **Auto-rewrite:** none — delegate to `hypothesis-sharpener` for user approval
- **Flag for review:** Step 8 metric tree (traceability may break), Step 7 solutions (hypothesis defines intervention)
- **Rule:** delegate; do not rewrite silently

### Change to Step 7 (Solutions / MVP pick)

- **Auto-rewrite:** none — user approves solution swap
- **Flag for review:** Step 8 MVP (definition changes), Step 8 metrics (leading indicators change), Step 9 evals (AI only)
- **Rule:** solution swap is a scope change; confirm with user before propagating

### Change to Step 8 (MVP definition)

- **Auto-rewrite:** metric tree re-run via `metrics-architect` (new MVP = possibly new metrics)
- **Flag for review:** Step 9 evals (AI only — new MVP capabilities may need new eval criteria)
- **Rule:** MVP scope changes are frequent; keep traceability intact

### Change to Step 8 (Metrics only — adding/removing/changing a NS or leading indicator)

- **Auto-rewrite:** none — delegate to `metrics-architect` for user approval
- **Flag for review:** Step 3 problem statement (if NS no longer matches problem metric, traceability breaks — ask which to change)
- **Rule:** re-run traceability check before accepting the metric change

### Change to Step 9 (Evals — AI products only)

- **Auto-rewrite:** none — delegate to `ai-eval-designer`
- **Flag for review:** none downstream in the design; but stories tagged with eval criteria need updating
- **Rule:** eval changes rarely propagate upward; isolated change

## Downstream artifact impact (epics.md / stories.md)

Whenever any design change writes to `design.md`, scan `epics.md` and `stories.md` for stale references:

### An epic is stale if:
- Its "Hypothesis step served" references a step that was rewritten
- Its "Outcome metric moved" references a metric that changed
- Its "MVP capability" references an input/output/path that was removed or changed

### A story is stale if:
- Its parent epic is stale
- Its traceability fields reference changed design elements

### How to mark stale

When writing to `epics.md` / `stories.md` after a change, prepend affected items with:

```
⚠️  STALE — Design change on [date] affects this epic. Review and update via /update-plan.
Change: [1-line summary of the design change]
```

Then prompt the user to run `/update-plan`.

## Protected sections (do NOT auto-rewrite)

The following always require explicit user approval before change:
- The hypothesis itself (even if the user changes the user/pain point, the new hypothesis gets generated and shown for approval before writing)
- The North Star metric (always confirm before changing)
- The MVP solution pick (confirm before swapping)
- Any eval threshold (confirm before loosening)

## CHANGELOG format

Every iteration appends to `./pm-design-coach/CHANGELOG.md`:

```markdown
## [YYYY-MM-DD] — [1-line change summary]

**User request:** [the change the user asked for]

**Sections modified:**
- [Section] — [old] → [new]
- [Section] — [old] → [new]

**Sections flagged for review:**
- [Section] — [reason]

**Downstream artifacts affected:**
- epics.md: [N stale epics] / epics.md not yet generated
- stories.md: [N stale stories] / stories.md not yet generated

**Traceability check:** [PASS | FAIL + fix]
```
