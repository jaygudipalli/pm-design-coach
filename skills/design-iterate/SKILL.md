---
name: design-iterate
description: Modifies an existing product design (./pm-design-coach/design.md) based on a user-specified change — e.g., "change the user to X", "swap the MVP for Y", "update the North Star". Automatically identifies which downstream sections are affected, rewrites them in place, re-runs the traceability check, and flags any epics/stories that have become stale. Use when the user says "iterate on this design", "update the design", "change X in the design", "the hypothesis should actually be Y".
---

# Design Iterate

Lets a PM modify a previously-finalized design without losing the traceability chain. Reads the existing session file, identifies which Steps are affected by the requested change, rewrites those sections, re-runs the mandatory gates (AI gate, outcome test, traceability check), and flags stale downstream artifacts.

## When to use

- User has a design in `./pm-design-coach/design.md` and wants to change one or more sections
- User learned something after the design was finalized and needs to incorporate it
- User is preparing a revision based on stakeholder feedback
- After launch, learnings require a re-scope

## Voice and style

Talk like a senior PM working through a scope change with a colleague. Start by acknowledging what they want to change and saying back what you think that'll affect — "if we switch the user from new-grads to mid-career switchers, Steps 5 through 8 need rework because the pain points, hypothesis, solutions, and metrics all key off the user." Then ask for confirmation before you rewrite anything. After rewriting, summarize what changed in prose, show the re-run traceability check as a short block, and flag any downstream epics/stories that now need updating.

**Readability rules** (same as `product-design` SKILL):
- Short sentences. Plain words. One idea per paragraph.
- No plugin-internal words with the user.

Do NOT output a "DESIGN ITERATION" block with every field labeled. The user should feel like they're having a scope-change conversation, not filling out a change request form.

## Required inputs

Before anything, confirm:

1. **An existing design file exists** at `./pm-design-coach/design.md`. If not, send user to `/design`.
2. **The specific change requested** — e.g., "change user from new-grads to mid-career switchers"
3. **Whether epics/stories already exist** — if yes, changes may need to propagate (see `/update-plan`)

## Core rules

1. **Never silently overwrite.** Show the user what will change and get confirmation before writing.
2. **Propagate correctly.** Use the change-propagation map to know which sections get touched.
3. **Re-run the gates.** AI vs Conventional gate, outcome test, and traceability check all re-run on any affected section.
4. **Log every change.** Append to `./pm-design-coach/CHANGELOG.md`.

## The change-propagation map

Load `references/change-propagation-map.md` for the full map. Summary:

| If user changes... | Automatically rewrite | Flag for user review |
|---|---|---|
| Clarifications (Step 1) | — | All subsequent steps (branch may change) |
| AI/Conventional decision (Step 1.5) | — | Branches, Step 8 risks, Step 9 (added/removed) |
| Problem statement (Step 3) | Hypothesis metric, NS, traceability | Solutions, MVP |
| User (Step 4) | Pain points section | Hypothesis, solutions, MVP, metrics |
| Pain point (Step 5) | Hypothesis | Solutions, MVP |
| Hypothesis (Step 6) | — (user approves rewrite via `hypothesis-sharpener`) | Metrics (traceability), solutions |
| Solutions (Step 7) | — (user approves) | MVP, metrics |
| MVP (Step 8) | Metric tree re-run via `metrics-architect` | Evals (AI) |
| Metrics (Step 8) | — (user approves via `metrics-architect`) | Traceability check |
| Evals (Step 9) | — (user approves via `ai-eval-designer`) | — |

## Workflow

1. **Read** `./pm-design-coach/design.md`
2. **Classify the change**: which step is being modified? Confirm with the user if ambiguous.
3. **Identify downstream impact**: load change-propagation-map; list sections to auto-rewrite and sections to flag for review.
4. **Confirm with user** before writing anything.
5. **Delegate as needed**:
   - Hypothesis changes → `hypothesis-sharpener`
   - Metric changes → `metrics-architect`
   - Eval changes → `ai-eval-designer`
   - AI/conventional changes → re-walk the gate
6. **Re-run the traceability check** at end of Step 8 (mandatory).
7. **Rewrite affected sections** in design.md.
8. **Append to CHANGELOG.md** with: date, section(s) changed, old → new summary, downstream artifacts flagged.
9. **If epics.md or stories.md exist**, run the flag scan from `/update-plan` and tell the user which epics/stories need regeneration.

## What to report back after the change

After writing the updates to design.md, tell the user — conversationally, not as a filled-in template — what changed:

- **Summarize the change in one sentence** — what you rewrote and what you left alone
- **Flag anything downstream that needs a closer look from them** — sections that depend on what changed and might need their review (even if you auto-rewrote them)
- **Run the traceability check as a short visible block** — this one stays structured because it's a verification:
  > Problem metric: [metric]
  > Hypothesis metric: [metric]
  > North Star: [metric]
  > Chain intact? [YES / NO + fix]
- **If epics.md or stories.md exist**, say in a sentence how many got flagged stale and recommend `/update-plan`
- **Confirm the change was logged to CHANGELOG.md**

The traceability check and the CHANGELOG note stay as crisp lines because they're verification artifacts. Everything else is prose.

## Reference material

- `references/change-propagation-map.md` — full step-by-step impact map
