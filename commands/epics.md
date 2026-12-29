---
description: Generate workstream-organized epics from a finalized product design (writes ./pm-design-coach/epics.md)
argument-hint: [optional — "v1 only" or "include Phase 2+"]
---

Generate epics from an existing design using the `generate-epics` skill.

$ARGUMENTS

If no scope was specified above, ask the user:
1. Does `./pm-design-coach/design.md` exist and has the traceability check passed? (If not, send to `/design`.)
2. Scope: v1 MVP epics only, or include Phase 2 and Phase 3 roadmap epics?
3. Any workstreams to exclude? (default: include all applicable)

Then invoke the `generate-epics` skill. It will delegate to the `epic-architect` agent, produce the epic breakdown with dependencies and workstream organization, write to `./pm-design-coach/epics.md`, and recommend `/stories` as the next step.
