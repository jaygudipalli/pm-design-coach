# PM Design Coach

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.3.1-blue.svg)](CHANGELOG.md)

**Turn a product idea into a clear plan your team can discuss and build.**

PM Design Coach is a plugin for Claude Code. It asks questions, challenges weak assumptions, and helps you define who you are helping, what to ship first, and how to measure success. It works for AI and conventional products.

You use it through a conversation in Claude Code. There is no separate website or dashboard, and you do not need to write code to use the coaching workflows.

## What can it help me do?

| What you have | Start here | What you get |
|---|---|---|
| An idea that needs focus | `/pm-design-coach:design` | Target user, testable hypothesis, MVP scope, and success measures; AI evaluation plan when applicable |
| A product requirements document (PRD) | `/pm-design-coach:review` | Specific gaps, suggested improvements, and a readiness assessment |
| A metric that unexpectedly changed | `/pm-design-coach:diagnose` | A structured investigation, starting with whether the data is correct |
| A completed design | `/pm-design-coach:epics` | Larger delivery work packages, with dependencies |
| Epics ready for breakdown | `/pm-design-coach:stories` | User stories, acceptance criteria, and a CSV to import into Jira |
| Feedback that changes your design | `/pm-design-coach:iterate` | Revised design and a list of affected delivery items |
| An outdated delivery plan | `/pm-design-coach:update-plan` | Updated epics and stories, with a change report |

You can start with a review or diagnosis. You do not need to complete the design workflow first for those tasks.

## See the workflow

```mermaid
flowchart TD
    Idea["Your product idea"] --> Design["Design conversation"]
    Design --> Plan["Target user, hypothesis, MVP, and metrics"]
    Plan --> Epics["Generate epics: larger work packages"]
    Epics --> Stories["Generate stories: buildable tasks"]
    Stories --> Backlog["Markdown backlog and Jira CSV"]
    Feedback["New feedback or learning"] --> Iterate["Revise the design"]
    Plan --> Iterate
    Iterate --> Update["Update affected epics and stories"]
    Update --> Backlog
```

Each delivery action is requested separately. Finishing a design does not automatically generate a backlog or import anything into Jira.

## Try it in Claude Code

You need Git and an installed, signed-in [Claude Code](https://code.claude.com/docs/en/overview). Claude usage is billed through your own account; the plugin itself is MIT licensed.

**1. Download the plugin.** Run these commands in your terminal:

```bash
git clone https://github.com/jaygudipalli/pm-design-coach.git
cd pm-design-coach
claude --plugin-dir .
```

This loads the plugin for that Claude Code session. A public GitHub repository is not automatically an official marketplace listing. See [INSTALL.md](INSTALL.md) to load it while working in another folder.

**2. Start a conversation.** Inside Claude Code, enter:

```text
/pm-design-coach:design Help me improve onboarding for a small B2B SaaS product.
```

**3. Answer the coach's questions.** Describe the user, location, business goal, timeline, and constraints. It also asks whether AI is allowed or required. You can say ?keep this non-AI.? If you do not know a baseline metric, say so; treat proposed numbers as assumptions to validate.

**4. Review the result.** Check the proposed user, hypothesis, scope, risks, and metrics. Before moving to delivery, confirm the design is saved as `./pm-design-coach/design.md`. If it is only in the conversation, ask Claude to save the agreed design there.

## What a first session looks like

*Illustrative conversation, not a recorded test run:*

> **You:** Help me improve onboarding for a small B2B SaaS product.
>
> **Coach:** Who gets stuck during onboarding, and what would successful onboarding look like for them?
>
> **You:** New admins at US companies. Too many leave before inviting a teammate. We have six weeks and two engineers. Keep it non-AI.
>
> **Coach:** What percentage currently reach that milestone? And does inviting a teammate lead to continued product use, or is it just a setup action?

The coach helps connect the feature to a useful outcome instead of treating feature usage alone as success. Expect a back-and-forth conversation, rather than a finished plan from one sentence.

When the design is agreed and saved, request the next deliverables:

```text
/pm-design-coach:epics Generate MVP epics from the agreed design.
```

Then, after reviewing the epics:

```text
/pm-design-coach:stories Generate stories for all approved epics.
```

## Where do my results go?

Files are stored in a `pm-design-coach` subfolder of the directory where you started Claude Code. Use a separate working directory for each product.

| File | Purpose |
|---|---|
| `design.md` | Agreed product design; confirm it is saved before generating epics |
| `epics.md` | Delivery work packages and dependencies |
| `stories.md` | User stories and acceptance criteria |
| `jira-import.csv` | Backlog export for manual Jira import; field mapping may need adjustment |
| `CHANGELOG.md` | Record of design iterations and delivery updates |

The plugin does not build your product, deploy it, or sync directly with Jira. Engineers still refine the backlog. Its quality checks are instructions followed by Claude, so review the outputs and validate assumptions with evidence.

## No Claude Code? Try a standalone prompt

Open [the product-design prompt](prompts/product-design.md), copy the whole file into a new ChatGPT, Claude.ai, or Gemini conversation, and describe your idea. There are also prompts for [PRD review](prompts/prd-review.md) and [metric diagnosis](prompts/metric-diagnosis.md).

In this mode, save results yourself. Plugin commands, automatic local file output, and the delivery pipeline are not included.

## Learn more

- [Installation](INSTALL.md): setup, loading from another folder, and troubleshooting
- [Usage guide](USAGE.md): examples for all seven workflows
- [Architecture](ARCHITECTURE.md): how commands, skills, and specialist agents fit together; intended for contributors
- [Worked examples](skills/product-design/references/): AI and conventional products across six industries
- [Contributing](CONTRIBUTING.md), [security policy](SECURITY.md), and [version history](CHANGELOG.md)

## Contribute or share feedback

Found confusing advice or a missing use case? [Open an issue](https://github.com/jaygudipalli/pm-design-coach/issues). Contributions and pull requests are welcome.

## License and attribution

[MIT](LICENSE). The coaching approach draws on HEART, AARRR, INVEST, Working Backwards, and Jobs To Be Done. See the reference library for the plugin's outcome and hypothesis guidance.
