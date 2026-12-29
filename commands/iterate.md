---
description: Modify an existing product design in place — rewrites affected sections, re-runs gates, flags stale epics/stories
argument-hint: [describe what you want to change]
---

Iterate on an existing design using the `design-iterate` skill.

$ARGUMENTS

If no change was described above, ask the user:
1. Does `./pm-design-coach/design.md` exist? (If not, start a fresh `/design` session.)
2. What specifically do you want to change?
   - User segment
   - Problem statement / metric
   - Hypothesis
   - Solution / MVP
   - Metrics
   - Evals
   - Something else

Then invoke the `design-iterate` skill. It will identify which Steps are affected by the change, rewrite them (delegating to specialist agents where appropriate — hypothesis-sharpener, metrics-architect, ai-eval-designer), re-run the traceability check, and flag any stale epics/stories for update via `/update-plan`.
