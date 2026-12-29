---
description: Generate INVEST user stories from epics — writes stories.md and Jira-importable CSV
argument-hint: [optional — "all epics" or "EPIC-01,EPIC-02" to scope]
---

Generate stories using the `generate-stories` skill.

$ARGUMENTS

If no scope was specified above, ask the user:
1. Does `./pm-design-coach/epics.md` exist? (If not, send to `/epics` first.)
2. Which epics? (default: all)
3. Confirm AC depth: PM-level with dev hints (default) or something else?
4. Confirm estimation: T-shirt S/M/L/XL mapped to Jira points 2/3/5/8 (default) or estimate-free?

Then invoke the `generate-stories` skill. It will delegate to the `story-writer` agent, produce INVEST-validated stories with Given/When/Then acceptance criteria and dev hints, write to `./pm-design-coach/stories.md` and `./pm-design-coach/jira-import.csv`, and provide Jira import instructions.
