---
description: Start a product design session — walks you from idea to shippable MVP + metrics + evals
argument-hint: [optional 1-sentence product idea]
---

Start a product design session using the `product-design` skill.

$ARGUMENTS

If no product idea was provided above, ask the user:
1. What product or feature are you trying to design? (one sentence is fine)
2. Is this an AI product, a conventional product, or unsure?

Then invoke the `product-design` skill and walk the 9-step Socratic flow. Do not skip steps. Delegate to `hypothesis-sharpener` at Step 6, `metrics-architect` at Step 8, and `ai-eval-designer` at Step 9 (AI only).
