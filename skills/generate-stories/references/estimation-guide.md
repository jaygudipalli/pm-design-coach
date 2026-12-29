# T-Shirt Estimation Guide

Heuristics for T-shirt sizing stories. PMs sizing stories is a *hint* for engineering; engineers may refine during refinement. PM estimates should be defensible, not authoritative.

## The sizes

| T-shirt | Jira Points | Duration | What it means in practice |
|---|---|---|---|
| **S** | 2 | 0.5–1 day | Small, well-understood, 1 person, 1 file-ish |
| **M** | 3 | 1–2 days | Standard, understood, 1 person, a few files |
| **L** | 5 | 3–5 days | Multi-component, 1–2 people, some unknowns |
| **XL** | 8 | 1–2 weeks | Significant, multiple people OR substantial unknowns — **consider splitting** |
| **XXL** | 13 | — | **Not allowed — must split before writing** |

## S — Small (2 points)

### Characteristics
- Fits in half a day to a full day
- 1 engineer, no coordination needed
- Well-understood, no new patterns
- Touches 1–3 files

### Examples
- Config change to feature flag default
- Copy change (text in UI)
- Add a single new event to an existing event stream
- Bump a dependency version with no API change
- Add a new label to a Jira import mapping

### Red flag it's NOT an S
- Requires a code review from more than one reviewer
- Touches more than 5 files
- Needs a new test file

## M — Medium (3 points)

### Characteristics
- 1–2 days of work
- 1 engineer
- Standard pattern (similar to work already done in the codebase)
- Minor unknowns (easy to resolve in <2h)

### Examples
- New endpoint with CRUD on existing table
- New UI component following existing design system
- Add a new chart to an existing dashboard
- Implement a new event with full instrumentation
- Integrate a new webhook with an existing third-party service

### Red flag it's NOT an M
- Requires database migration beyond adding a column
- Introduces a new pattern not seen in the codebase
- Requires decision-making from stakeholders mid-sprint

## L — Large (5 points)

### Characteristics
- 3–5 days of work
- 1–2 engineers
- Some unknowns (will likely need 1–2 calls with other teams)
- Introduces or extends a pattern

### Examples
- New feature across backend + frontend (standard pattern)
- New third-party integration from scratch
- New table with migration + backfill
- Instrumentation epic across 5 event types
- UI redesign of an existing surface

### Red flag it's NOT an L
- Requires architectural review
- Depends on another team shipping something first
- Touches a system nobody on the team fully understands

## XL — Extra Large (8 points)

### Characteristics
- 1–2 weeks of work
- Multiple engineers OR substantial unknowns
- Likely requires architectural review
- Likely has cross-team dependencies

### Default action: SPLIT

XL often masks 2+ stories that weren't separated. Before accepting XL, try to split:
- Can you ship a subset first? → split into S+M
- Is there a "foundation" and a "feature" piece? → split into infra-S + feature-M
- Is there a happy path + an unhappy path? → split into primary-M + edge-cases-S

If splitting is not possible, XL is OK but flag it as high-risk in the story.

### Examples (when XL is unavoidable)
- Migration from one auth provider to another
- New service with scaling design + monitoring setup
- Model retraining with new feature set + deployment
- Full UI flow for a new user journey (multi-screen)

## XXL — Extra Extra Large (13 points)

**Not allowed as a story. Always split first.**

If a story feels XXL, the issue is almost always:
1. It's actually an epic (split into multiple stories)
2. There are hidden sub-features that should be their own stories
3. There's spike work mixed in with build work (separate the spike)

The `story-writer` agent will refuse to produce XXL and recommend splitting.

## Common PM sizing mistakes

### Mistake 1 — Under-sizing because "it sounds easy"
"Add an undo button" sounds like S. Reality: needs undo state management, UI, backend coordination, race-condition handling → L minimum.

### Mistake 2 — Over-sizing because "it sounds complex"
"Integrate ChatGPT" sounds like XL. Reality: if the codebase already calls OpenAI for one feature, adding a second call is often M.

### Mistake 3 — Confusing calendar time with work time
A story that takes 1 week of calendar time (waiting on reviews, coordination) may be M in work time. Size the work, not the wait.

### Mistake 4 — Sizing without talking to an engineer
When in doubt, T-shirt with an engineer. PM-only sizing for new patterns is often wrong by 2 sizes.

## Decision heuristic

Ask these 3 questions:

1. **Have we done this type of work before?**
   - Yes, many times → S or M
   - Yes, once or twice → M or L
   - No, first time → L or XL

2. **How many things need to coordinate?**
   - 1 engineer, 1 service → S–M
   - 1 engineer, 2 services → M–L
   - 2+ engineers OR 3+ services → L–XL

3. **What's the unknown?**
   - No unknowns → S or M
   - Minor unknowns → M or L
   - Major unknowns → L or XL (consider spike first)

If any answer pushes to XL or larger, split before writing.
