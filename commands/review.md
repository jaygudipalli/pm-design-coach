---
description: Audit an existing PRD or product spec against the quality rubric
argument-hint: [path to PRD file, or paste the PRD inline]
---

Start a PRD review using the `prd-review` skill.

$ARGUMENTS

If no PRD content was provided above, ask the user:
1. Share the PRD — file path, pasted text, or link
2. Is this an AI product or conventional product? (affects the rubric — AI products add an eval dimension)
3. What stage is this? (first draft / pre-review / pre-ship)

Then invoke the `prd-review` skill. Read the PRD fully before commenting. Score against the rubric and return structured feedback with specific line/section references. Prioritize critical gaps over nice-to-haves.
