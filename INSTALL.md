# Installation

Three ways to use PM Design Coach:

1. **Claude Code plugin marketplace** (easiest)
2. **Local install from a checkout** (for customization or contribution)
3. **Standalone prompts** (if you're not on Claude Code)

---

## Option 1: Claude Code plugin marketplace

> Note: plugin marketplace availability depends on publication status. Check the repository README for current status.

```bash
# In a Claude Code session
/plugin install pm-design-coach
```

Claude Code will fetch the latest release, install the skills/agents/commands, and make them available immediately.

**Verify installation:**

```
/design
```

If the skill triggers and asks about your product, you're good.

**Updates:**

```
/plugin update pm-design-coach
```

---

## Option 2: Local install from a checkout

Use this if you want to customize the plugin or contribute changes.

### Step 1 — Clone

```bash
git clone https://github.com/jayachandragudipalli/pm-design-coach.git
cd pm-design-coach
```

### Step 2 — Install into Claude Code

```bash
# In a Claude Code session, from any directory
/plugin install /absolute/path/to/pm-design-coach
```

### Step 3 — Verify

```
/design
```

### Step 4 — Make changes (optional)

Edit the markdown files in `skills/`, `agents/`, `commands/`, `prompts/`. Changes take effect on the next Claude Code session — or restart the current session.

---

## Option 3: Standalone prompts (no Claude Code)

If you're using ChatGPT, Claude.ai, Gemini, or any other LLM web interface:

### Step 1 — Open the prompt you need

Prompts live in `/prompts/`:
- `product-design.md` — the 9-step design flow
- `metric-diagnosis.md` — the 6-step metric drop playbook
- `prd-review.md` — the PRD audit rubric

### Step 2 — Copy the entire file

Open the file in a text editor or browser. Select all. Copy.

### Step 3 — Paste into your LLM

Paste as the first message to any LLM. Then describe your product / metric drop / PRD.

### Limitations of the standalone mode

- **No session-file persistence** — the LLM won't write to `./pm-design-coach/design.md`; save outputs manually
- **No delivery pipeline** — `/epics` and `/stories` are Claude Code only (for now)
- **No command invocation** — you'll paste the prompt once per session

---

## System requirements

### For Claude Code plugin

- Claude Code CLI installed ([install guide](https://docs.claude.com/en/docs/claude-code/quickstart))
- An LLM provider account (Anthropic API key, Claude.ai subscription, etc.)

No other dependencies. The plugin is pure markdown + prompts.

### For standalone prompts

- Any LLM web interface or API

That's it.

---

## Verifying your install

After install, test with the three main commands:

```
/design
# Should trigger product-design skill; ask about your product

/review
# Should trigger prd-review skill; ask for a PRD

/diagnose
# Should trigger metric-diagnosis skill; ask about a metric change
```

Then the delivery pipeline:

```
/epics
# If no design exists, should say "no design found; run /design first"
```

If any command isn't found, check your plugin install log.

---

## Troubleshooting

### "Skill not found" or "Command not recognized"

- Verify the plugin installed: `/plugin list` should show `pm-design-coach`
- Restart Claude Code (some skills load at session start)
- Check for file-permission issues on the plugin directory

### "Agent not found" (hypothesis-sharpener, metrics-architect, etc.)

- These are invoked by skills, not directly by the user
- Verify the agents directory has all files: `ls agents/` should show 5 `.md` files
- If files are missing, the plugin is corrupt — reinstall

### Session files not being written

- Verify your working directory is writeable
- The plugin writes to `./pm-design-coach/` relative to `pwd`
- If the directory doesn't get created, check permissions and disk space

### Jira CSV import failing

See [jira-mapping.md](skills/generate-stories/references/jira-mapping.md#troubleshooting).

### Still stuck?

Open an issue: [GitHub Issues](https://github.com/jayachandragudipalli/pm-design-coach/issues)

---

## Uninstall

### Claude Code plugin

```
/plugin uninstall pm-design-coach
```

### Standalone prompts

Just stop using them. No install footprint.

### Session files

Session files in `./pm-design-coach/` directories stay on disk after uninstall. Delete manually if desired:

```bash
# From any directory where you ran a design session:
rm -rf ./pm-design-coach
```

(Or keep them — they're useful historical artifacts.)
