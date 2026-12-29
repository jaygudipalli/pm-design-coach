---
description: Diagnose a sudden metric drop (or rise) using the 6-step playbook
argument-hint: [metric name + what changed, e.g. "DAU dropped 12% WoW on iOS"]
---

Start a metric-diagnosis session using the `metric-diagnosis` skill.

$ARGUMENTS

If no metric change was described above, ask the user:
1. What exact metric changed?
2. Over what time period?
3. Was it a cliff or gradual?
4. Which segments (platform, geography, cohort)?
5. Is it expected (seasonality, known experiment)?

Then invoke the `metric-diagnosis` skill. Always rule out instrumentation first — this is the senior-vs-junior tell. Do not jump to root-cause hypotheses before Step 2 clears.
