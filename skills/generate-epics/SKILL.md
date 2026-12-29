---
name: generate-epics
description: Takes a finalized product design (./pm-design-coach/design.md) and generates a workstream-organized epic breakdown with dependencies, acceptance criteria tied to outcome metrics, and T-shirt sizing. On-demand only — does NOT trigger from design conversations. Use when the user says "generate epics", "break this into epics", "create delivery plan", "I'm ready to plan delivery", or after `/design` completes and the user wants to move to planning.
---

# Generate Epics

Takes the output of the product-design flow and produces an epic breakdown ready for engineering refinement and stakeholder review. Every epic traces back to a hypothesis step and an outcome metric.

## When to use

- After a `/design` session is complete and the user wants to move to delivery planning
- When the user says "generate epics", "create the delivery plan", "break this down into epics"
- NOT during a design session — this is an on-demand next step, not a built-in part of `/design`

## Voice and style

Start with the shape of the delivery plan in prose — "There are really [N] workstreams here: data instrumentation needs to go first because nothing downstream can be measured without it; [other dependencies] flow from there; and [legal/compliance/etc.] is a blocker for anything touching [X]." Then confirm scope with the user (v1 only or Phase 2+?) before the agent produces the epic breakdown.

**Readability rules** (same as `product-design` SKILL):
- Short sentences. Plain words. One idea per paragraph.
- No plugin-internal words with the user.

When pushing back (e.g., if the user asks to skip the Data workstream), do it like a colleague, not a gatekeeper: "I wouldn't skip Data — if we can't measure the outcome, we can't prove the launch worked. Let me include it."

## Core rules

1. **Design must be final.** If `./pm-design-coach/design.md` is missing, incomplete, or the traceability check failed, refuse. Send user back to `/design`.
2. **Every epic traces to the design.** No epic ships without a named hypothesis step, user, and outcome metric.
3. **Delegate to `epic-architect`.** This skill is the orchestrator; the agent does the heavy work.
4. **Session-file first.** Write output to `./pm-design-coach/epics.md`; don't just dump to chat.

## Workflow

1. **Read** `./pm-design-coach/design.md`. If missing, inform the user and recommend `/design`.
2. **Validate** the design is complete:
   - Problem statement has metric X → Y and timeline
   - Hypothesis is sharp (not a restated mission)
   - Metric tree has NS + leading + guardrails + counter
   - Traceability check passed
   - (AI products only) Eval plan exists
3. **Confirm with user**:
   - Scope: v1 MVP only, or include Phase 2/3 roadmap epics?
   - Any workstreams to exclude? (default: all applicable)
4. **Delegate to `epic-architect`** with the design doc and scope decision.
5. **Write** output to `./pm-design-coach/epics.md`.
6. **Report** to user: epic count per phase, dependency summary, next step (`/stories`).

## Output written to `epics.md`

See `references/epic-structure.md` for the exact structure the `epic-architect` agent produces.

Summary of what the file contains:
- Header (source design, date, total count)
- Phase 1 MVP epics in dependency order
- Phase 2 and 3 epics (if requested)
- Dependency graph (ASCII)
- Phase totals table

## When to push back (conversationally)

- **Missing design file** — tell the user there's nothing to generate epics against; recommend `/design` first
- **Failed traceability check in design.md** — explain that if the design's chain is broken, the epics will inherit it; recommend `/iterate` to fix before generating
- **User asks for "just the frontend epics"** — explain that an incomplete plan ships a broken product (you can't deploy frontend without backend + data + feature flag); produce the full set and tell them they can filter afterward
- **User wants to skip Data workstream** — push back in a sentence: "Without instrumentation we can't prove the launch worked — I'd leave Data in."

## Reference material

- `references/epic-structure.md` — full epic template and workstream patterns

## Hand-off

After writing epics.md, tell the user:
- File path written
- Epic count per phase
- Recommended next step: `/stories` to generate user stories per epic
- If design later changes: `/iterate` to update design, then `/update-plan` to propagate
