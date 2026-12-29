# Jira CSV Mapping

How the `story-writer` agent produces Jira-importable CSV and how to import it into your Jira instance.

## CSV schema

Standard Jira CSV import format. File: `./pm-design-coach/jira-import.csv`

```csv
Issue Type,Summary,Description,Epic Name,Epic Link,Priority,Story Points,Labels,Components
```

### Column details

| Column | For Epic | For Story | Notes |
|---|---|---|---|
| **Issue Type** | `Epic` | `Story` | Required |
| **Summary** | Epic title | Story title | Required; max 255 chars |
| **Description** | Epic body (Markdown) | Story body (Markdown) | Jira renders markdown; include full AC + dev notes here |
| **Epic Name** | Epic title (same as Summary) | *(empty)* | Required for epics; Jira links stories via this |
| **Epic Link** | *(empty)* | Epic Name of parent | Links story to epic |
| **Priority** | P0 → `Blocker`, P1 → `Critical`, P2 → `Major` | same | Map per your Jira's priority scheme if different |
| **Story Points** | *(empty)* — sum from children | T-shirt mapping (2/3/5/8) | Numeric |
| **Labels** | `pmdc`, phase (e.g., `v1-mvp`), hypothesis step (e.g., `hyp-step-6`) | same + workstream (e.g., `backend`) | Semicolon-separated |
| **Components** | Workstream | Workstream | Must exist in your Jira project |

### Priority mapping

| PM priority | Jira priority |
|---|---|
| P0 | Blocker |
| P1 | Critical |
| P2 | Major |

If your Jira uses different names (e.g., Highest/High/Medium), edit the CSV before import.

### Story Points mapping (T-shirt → numeric)

| T-shirt | Story Points |
|---|---|
| S | 2 |
| M | 3 |
| L | 5 |
| XL | 8 |

## Import instructions (Jira Cloud + Server)

### Jira Cloud

1. In Jira, go to **Settings → System → External System Import → CSV**
2. Upload `./pm-design-coach/jira-import.csv`
3. Select target project
4. Map fields:
   - CSV `Issue Type` → Jira Issue Type
   - CSV `Summary` → Jira Summary
   - CSV `Description` → Jira Description
   - CSV `Epic Name` → Jira Epic Name (custom field — select it)
   - CSV `Epic Link` → Jira Epic Link (custom field — select it)
   - CSV `Priority` → Jira Priority
   - CSV `Story Points` → Jira Story Points (custom field — select it)
   - CSV `Labels` → Jira Labels
   - CSV `Components` → Jira Components
5. Preview and confirm — Jira will validate custom fields exist
6. Import

### Jira Server / Data Center

Same flow via **Jira Administration → System → External System Import → CSV**.

## Troubleshooting

### "Epic Name field doesn't exist"
Older Jira versions call this "Epic Name" but newer versions (and Advanced Roadmaps) call it just "Summary" for epics. If the import fails, delete the `Epic Name` column and ensure epics have `Issue Type = Epic` with the title in `Summary`.

### "Epic Link doesn't match"
Jira matches `Epic Link` to the `Epic Name` of an epic in the same project. If stories import but aren't linked, verify the epic was imported first (import epics in a first pass, stories in a second pass if needed).

### "Priority values rejected"
Your Jira instance uses different priority names (e.g., Highest/High/Medium instead of Blocker/Critical/Major). Open the CSV in a text editor and find/replace.

### "Components don't exist"
Jira requires components to exist in the project before import. Either:
- Create components first in Jira project settings (Backend, Frontend, Data, etc.)
- Or remove the Components column from the CSV (stories import without component assignment)

### "Story Points field missing"
Story Points is a custom field in Jira that may not be enabled on your project. Enable it via Project Settings → Issue Types → [Story] → Fields → Add "Story Points".

## Custom fields (Acceptance Criteria, etc.)

Many Jira teams use a custom "Acceptance Criteria" field separate from Description. This plugin outputs AC *inside* the Description field (as a markdown section) to maximize compatibility.

To extract AC into a custom field:
1. After import, use Jira ScriptRunner or the REST API to parse the Description and populate your custom field
2. Or: edit the CSV before import to split the Description at the `## Acceptance Criteria` heading and add an `Acceptance Criteria` column

## Two-pass import for complex projects

If your project has strict workflows or complex custom fields:

**Pass 1** — Import epics only:
```bash
grep -E "^(Issue Type|Epic)" jira-import.csv > epics-only.csv
# Import epics-only.csv
```

**Pass 2** — Import stories (now that epics exist to link to):
```bash
grep -vE "^Epic," jira-import.csv > stories-only.csv
# Add the header row back
# Import stories-only.csv
```

## Validating the import

After import, spot-check:
- [ ] Epic count matches `epics.md`
- [ ] Story count matches `stories.md`
- [ ] Each story has `Epic Link` set
- [ ] Story Points sum per epic reasonable (not 100+)
- [ ] All P0 stories flagged correctly
- [ ] Components assigned where expected

## Round-trip workflow (design changes → Jira update)

The plugin does NOT write back to Jira. The intended workflow is one-directional:

```
design.md → epics.md → stories.md → jira-import.csv → Jira
              ↓
         (design changes)
              ↓
         /iterate updates design.md
              ↓
         /update-plan flags stale epics/stories
              ↓
         Regenerate stories.md + jira-import.csv
              ↓
         Re-import affected items into Jira (or update manually)
```

If you need bi-directional sync (Jira changes back into the plugin), that's not supported — intentionally. The plugin is the source of truth for scope; Jira is the source of truth for progress.
