---
name: update-delivery-plan
description: Propagates design changes into existing epics and stories. Reads design.md, epics.md, and stories.md; identifies stale items based on the change log; regenerates affected epics/stories while preserving IDs; produces a change report. Use when the user says "update the plan", "propagate the changes", "my design changed — update epics", "refresh the stories", or after /iterate has been run.
---

# Update Delivery Plan

After a design change (via `/iterate`), the existing epics and stories may be stale. This skill reconciles them — identifies what needs regenerating, preserves IDs where possible, and produces a clean change report.

## When to use

- Immediately after `/iterate` flags stale downstream artifacts
- When the user says "update the plan", "regenerate the affected epics", "refresh the stories after my design change"
- NOT for initial generation — use `/epics` and `/stories` for that

## Voice and style

Walk the user through the delta, not a change-request form. Start by scanning for stale items and summarizing what you found in prose — "Looking at epics.md, three epics got flagged stale by the last design change: EPIC-01 just needs its AC updated for the new metric, EPIC-05 is a major restructure (workstream shifted to AI-ML), and EPIC-07 is actually no longer needed since we dropped NPS from the leading indicators." Then ask what they want to do before regenerating anything.

**Readability rules** (same as `product-design` SKILL):
- Short sentences. Plain words. One idea per paragraph.
- No plugin-internal words with the user.

After regeneration, summarize what you changed and point to any manual Jira actions they need to take. Don't output a "DELIVERY PLAN UPDATE PREVIEW" block with every field pre-labeled.

## Core rules

1. **Session files must exist.** Requires `design.md`, `epics.md`, and (optionally) `stories.md`.
2. **Preserve IDs where possible.** EPIC-01 stays EPIC-01 even if content changes; only renumber if an epic is split or removed.
3. **Don't silently overwrite.** Show a change preview; get user confirmation.
4. **Log everything.** Append to `./pm-design-coach/CHANGELOG.md`.
5. **Mark stale items that remain stale.** If the user declines to regenerate a flagged item, keep the ⚠️ STALE marker.

## Workflow

1. **Read** design.md, epics.md, stories.md, and CHANGELOG.md
2. **Identify stale items**:
   - Scan for ⚠️ STALE markers (added by `/iterate`)
   - Cross-check traceability fields in each epic/story against current design
3. **Classify each stale item**:
   - **Minor update** — content tweak (e.g., metric number changed); regenerate in-place
   - **Major update** — structural change (e.g., workstream changed); regenerate as new epic, mark old one superseded
   - **No longer relevant** — design change removed this capability; mark for deletion with user confirmation
4. **Produce a change preview** for the user:
   - List every affected epic / story
   - Classify each (minor update / major update / delete)
   - Ask for confirmation before writing
5. **Regenerate** as approved:
   - Delegate to `epic-architect` for epic regeneration
   - Delegate to `story-writer` for story regeneration
   - Regenerate `jira-import.csv` to reflect changes
6. **Write** updated files
7. **Append** to CHANGELOG.md

## ID preservation rules

- **Epic content changed, scope intact** → keep ID, update content, mark changelog
- **Epic split into 2** → old ID becomes first new epic; second epic gets next available ID
- **Epic deleted** → remove from epics.md, keep ID retired (do not reuse)
- **Story under same epic changes** → keep story ID
- **Story moves to a different epic** → keep story ID, update parent reference
- **Story deleted** → remove, keep ID retired

## What the change preview should cover

Before writing anything, walk the user through what you'd change in prose — don't dump a "DELIVERY PLAN UPDATE PREVIEW" block with every field labeled. Something like:

> "Three epics got flagged stale. EPIC-01 (instrument pickup events) is a minor update — just the AC needs to reference the new 90-day repeat rate instead of pickup accuracy; STORY-01 and STORY-03 come along for the ride. EPIC-05 (picker SMS flow) is bigger — the workstream shifted from Backend to AI-ML because we're now using a recommendation model, so I'd restructure the epic and regenerate STORY-08 through STORY-10. EPIC-07 (pickup NPS survey) can be deleted — the design pivot dropped NPS from the leading indicators entirely.
>
> If you've already created JIRA tickets, you'll need to: update the AC on the ticket for EPIC-01, create a new Epic for the AI-ML version of EPIC-05, and archive the ticket for EPIC-07.
>
> Want me to go ahead?"

Get explicit confirmation before regenerating. The goal is transparency about what's changing, not a formal change-request form.

## After the update

Write the updated files, then:

1. Append to CHANGELOG.md:
```
## [YYYY-MM-DD] — Delivery plan update: [summary]

**Triggered by:** design change on [date]
**Epics updated:** [list]
**Epics added:** [list]
**Epics deleted/superseded:** [list]
**Stories updated:** [N]
**Stories added:** [N]
**Stories deleted/superseded:** [N]
**Jira CSV:** regenerated
```

2. Report to user:
   - Count of changes
   - Jira CSV path
   - Any manual Jira updates needed (deletes, re-parenting)

## When to push back

- **No design.md** — refuse; this skill updates, it doesn't create
- **No stale markers and no CHANGELOG entry since last update** — ask what prompted the request; nothing to update
- **User asks to regenerate everything from scratch** — recommend archiving current epics.md + stories.md and running `/epics` + `/stories` fresh instead

## Hand-off

Report:
- Updated files + paths
- Change summary
- Jira CSV regenerated
- Manual Jira actions required
- Next step: notify engineering of changes

## Related reference material

- `../design-iterate/references/change-propagation-map.md` — the same propagation map `/iterate` uses to identify stale artifacts
- `../generate-epics/references/epic-structure.md` — epic schema (for regeneration)
- `../generate-stories/references/story-structure.md` — story schema (for regeneration)
- `../generate-stories/references/jira-mapping.md` — Jira CSV schema (for regeneration)
