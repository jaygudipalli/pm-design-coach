---
description: Propagate design changes into existing epics and stories (preserves IDs, regenerates stale items, logs to CHANGELOG)
argument-hint: [optional — specific epic IDs or "all stale"]
---

Update the delivery plan to match recent design changes using the `update-delivery-plan` skill.

$ARGUMENTS

If no scope was specified above, the skill will scan `./pm-design-coach/epics.md` and `./pm-design-coach/stories.md` for ⚠️ STALE markers (added by `/iterate`).

Then invoke the `update-delivery-plan` skill. It will:
1. Identify stale epics and stories
2. Classify each as minor update / major update / delete
3. Show a change preview and ask for confirmation
4. Regenerate affected items while preserving IDs
5. Regenerate `jira-import.csv`
6. Log changes to `./pm-design-coach/CHANGELOG.md`
7. Report any manual Jira actions needed (deletes, re-parenting)
