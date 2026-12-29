# Installation

Choose the option that matches how you want to use PM Design Coach.

| Your setup | Option |
|---|---|
| Claude Code installed, and you want all workflows | Load the cloned plugin below |
| ChatGPT, Claude.ai, or Gemini chat | Copy a standalone prompt |

## Load the plugin in Claude Code

You need [Git](https://git-scm.com/downloads) and an installed, signed-in [Claude Code](https://code.claude.com/docs/en/overview). No Node.js or Python setup is required by this plugin.

### 1. Clone the repository

Run in your terminal (PowerShell on Windows, Terminal on macOS or Linux):

```bash
git clone https://github.com/jaygudipalli/pm-design-coach.git
cd pm-design-coach
claude --plugin-dir .
```

`--plugin-dir` loads this folder as a plugin for the session. Reuse the flag whenever you start a new session this way. This repository is public on GitHub; that does not mean it has an official marketplace listing. A bare `/plugin install pm-design-coach` is not a setup path provided by this repository.

### 2. Check that it loaded

Inside the Claude Code conversation, enter:

```text
/pm-design-coach:design Help me scope an onboarding improvement.
```

The coach should start asking about the product. Plugin commands use the `pm-design-coach:` prefix to distinguish them from other commands. Short forms such as `/design` elsewhere in the contributor docs refer to the same workflow; use the full command when running it.

### 3. Work in a separate product folder

For real work, start Claude Code in the directory where you want the results saved, and pass the absolute path to the cloned plugin. Replace the example paths with your own.

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force "$HOME/Documents/onboarding-plan"
Set-Location "$HOME/Documents/onboarding-plan"
claude --plugin-dir "C:/path/to/pm-design-coach"
```

**macOS or Linux:**

```bash
mkdir -p ~/Documents/onboarding-plan
cd ~/Documents/onboarding-plan
claude --plugin-dir /path/to/pm-design-coach
```

Outputs belong in `onboarding-plan/pm-design-coach/`. The plugin source stays in its cloned location. Use one working directory per product, and confirm `design.md` exists before requesting epics.

See [the first-session walkthrough](README.md#what-a-first-session-looks-like) or [all usage scenarios](USAGE.md).

## Update your downloaded copy

From the cloned plugin directory, run:

```bash
git pull --ff-only
```

Then start a new Claude Code session with `--plugin-dir`. If you customized the plugin, commit or preserve your edits before updating.

## Use without Claude Code

1. Open [product design](prompts/product-design.md), [PRD review](prompts/prd-review.md), or [metric diagnosis](prompts/metric-diagnosis.md).
2. Copy the entire file into a new conversation in your preferred LLM.
3. Describe your idea, paste your PRD, or explain the metric change.
4. Save the results yourself.

Standalone prompts do not include plugin commands, local file persistence, or epic/story generation workflows.

## Troubleshooting

| Problem | What to check |
|---|---|
| `git` or `claude` is not recognized | Install that tool, then reopen your terminal. |
| Plugin command is missing | Start with `claude --plugin-dir` pointing at the folder containing `.claude-plugin/plugin.json`; type `/pm-design-coach:` to find the commands. |
| `/epics` or `/stories` is not recognized | Use `/pm-design-coach:epics` or `/pm-design-coach:stories`. |
| No design file was created | Ask Claude to save the agreed design to `./pm-design-coach/design.md`; check its working directory and file permissions. |
| Epics cannot be generated | Confirm the design file exists and the problem, hypothesis, and success metric agree. |
| Jira rejects the CSV | Review [Jira field mapping](skills/generate-stories/references/jira-mapping.md); your project may use different custom fields. |

If it still fails, [open an issue](https://github.com/jaygudipalli/pm-design-coach/issues) with the command, expected behavior, and actual result. Remove confidential product information first.

## Stop using the plugin

Exit the session and start Claude Code without `--plugin-dir`. Your generated documents remain on disk. Loading this way does not require a persistent marketplace installation to uninstall.

Setup follows Claude Code's [plugin overview](https://code.claude.com/docs/en/plugins/overview) and [local plugin development guidance](https://code.claude.com/docs/en/plugins/create).
