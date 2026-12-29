---
name: generate-stories
description: Takes epics (./pm-design-coach/epics.md) and produces INVEST-format user stories with PM-level acceptance criteria, dev hints, T-shirt estimates (S/M/L/XL), and a Jira-importable CSV. On-demand only. Use when the user says "generate stories", "write user stories", "break down the epics", "I need stories for Jira", or after `/epics` completes.
---

# Generate Stories

Takes the epic breakdown and produces user stories that engineers can refine, estimate, and build. Every story is INVEST-validated and traceable to a hypothesis fragment and outcome metric. Output includes both human-readable markdown and Jira-importable CSV.

## When to use

- After `/epics` is complete and the user wants to produce the full backlog
- When the user says "write stories", "generate stories", "I need Jira-importable stories"
- When the user wants stories for a subset of epics (e.g., "stories for EPIC-03 and EPIC-04 only")

## Voice and style

The stories themselves ARE structured artifacts — INVEST format, Given/When/Then AC, T-shirt sizes. Keep them structured; that's what engineers need.

When you talk to the user about what you produced, do it in prose. "I split the instrumentation epic into four stories: one for the client events, one for server events, one for the dashboard, and one for the historical cohort query. The chat ops epic ended up heavier than I expected — six stories, mostly around SLA handling and escalation paths. Total for v1: 27 stories, roughly 85 points. The CSV is ready to import."

**Readability rules** (same as `product-design` SKILL):
- Short sentences. Plain words. One idea per paragraph.
- No plugin-internal words with the user ("INVEST", "AC", "traceability") when a shorter plain-English version works.

Don't dump a "STORIES.MD GENERATED" status block. Just tell the user what you built.

## Core rules

1. **Epics must exist.** If `./pm-design-coach/epics.md` is missing, send user to `/epics` first.
2. **Every story passes INVEST.** No exceptions.
3. **PM-level AC with dev hints.** Business behavior in Given/When/Then; 2–3 technical hints but not full specs.
4. **Delegate to `story-writer`.** This skill is the orchestrator; the agent does the heavy work.
5. **Dual output.** Both `stories.md` (for humans) and `jira-import.csv` (for Jira import).

## Workflow

1. **Read** `./pm-design-coach/epics.md`. If missing, send user to `/epics`.
2. **Read** `./pm-design-coach/design.md` for traceability (hypothesis fragments, metrics).
3. **Confirm with user**:
   - All epics or a subset?
   - Confirm AC depth (default: PM-level with dev hints)
   - Confirm estimation (default: T-shirt S/M/L/XL mapped to Jira story points 2/3/5/8)
4. **Delegate to `story-writer`** with the epics, design, and scope.
5. **Write outputs**:
   - `./pm-design-coach/stories.md` — human-readable markdown
   - `./pm-design-coach/jira-import.csv` — ready for Jira CSV import
6. **Report** to user: story count per epic, total points, Jira import quick-start.

## INVEST checklist

Every story must pass all 6 before writing:

- **I**ndependent — build order flexible
- **N**egotiable — leaves room for engineer to decide "how"
- **V**aluable — observable user or business value (plumbing stories labeled as such)
- **E**stimable — enough detail to T-shirt
- **S**mall — max L; XL is a smell; XXL not allowed
- **T**estable — AC verifiable by QA or automated test

## AC depth (PM-level with dev hints)

Each AC is written as Given/When/Then — business behavior only. Dev hints are separate, as an unordered list after AC, giving engineers 2–3 pointers without prescribing implementation.

Example:
```markdown
## Acceptance Criteria
AC-1:
  Given a customer places a pickup order with saved substitution preferences
  When an item is out of stock
  Then the picker's app suggests the saved preference and the customer is NOT notified via SMS

AC-2:
  Given a customer places a pickup order without saved preferences
  When an item is out of stock
  Then the customer receives an SMS with the suggested substitution and a 2-minute response window

## Dev notes (hints)
- Reuse existing SMS service (SendGrid); do not integrate a new provider
- Response window timer lives in picker app; server tracks expiration
- If customer doesn't respond in 2 min, apply picker's suggestion with a logged note
```

## T-shirt → Jira Story Points mapping

| T-shirt | Story Points | Rough duration | Typical shape |
|---|---|---|---|
| S | 2 | 0.5–1 day | Config change, small API tweak, copy update |
| M | 3 | 1–2 days | New endpoint, new UI component, new event |
| L | 5 | 3–5 days | New feature across 1–2 layers |
| XL | 8 | 1–2 weeks | **Consider splitting** |
| XXL | 13 | — | **Not allowed as a story** |

## Jira CSV output

Produces `./pm-design-coach/jira-import.csv` with standard Jira fields:

```
Issue Type,Summary,Description,Epic Name,Epic Link,Priority,Story Points,Labels,Components
```

See `references/jira-mapping.md` for full field mapping, Jira import instructions, and custom-field handling.

## Reference material

- `references/story-structure.md` — INVEST template + example stories
- `references/estimation-guide.md` — T-shirt heuristics with concrete examples
- `references/jira-mapping.md` — Jira CSV schema + import instructions

## Hand-off

After writing stories.md + jira-import.csv:
- Both file paths
- Story count per epic
- Total points
- Jira import quick-start (3 lines)
- Next step: engineering refinement, or `/update-plan` if design changes
