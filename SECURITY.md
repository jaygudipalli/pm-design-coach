# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.3.x   | ✅ (current — 1.3.1) |
| 1.2.x   | ✅                 |
| 1.1.x   | ⚠️  Security fixes only |
| 1.0.x   | ❌                 |
| < 1.1   | ❌                 |

## Reporting a Vulnerability

This is a documentation and prompt-based plugin — it does not execute code against external systems, make network calls, or handle user secrets. However, we take security considerations seriously.

### What counts as a security issue?

- **Prompt-injection vulnerabilities** in the skills or agents that could be exploited to manipulate PMs into unsafe decisions
- **Data-handling issues** — if a reference doc inadvertently recommends unsafe handling of PII, PHI, or credentials
- **Supply-chain concerns** — if the plugin references external resources (URLs, packages) that could be compromised
- **CSV injection** in the Jira export format (formula injection via crafted field values)

### What is NOT a security issue?

- Disagreement with the PM framework recommendations (open a feature request instead)
- Requests to add telemetry or usage tracking (this plugin intentionally does not collect any data)
- Jira import failures due to custom field mismatches (see [jira-mapping.md](skills/generate-stories/references/jira-mapping.md) for troubleshooting)

### How to report

**Please do NOT open a public GitHub issue for security vulnerabilities.**

Instead:

1. Open a [GitHub Security Advisory](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) on this repository (Settings → Security → Advisories → New draft advisory), OR
2. Email the maintainers at the address listed in the repository's GitHub profile

Include:
- A description of the vulnerability
- Steps to reproduce (if applicable)
- Potential impact
- Any suggested fix

### What to expect

- Acknowledgment within 7 days
- Initial assessment within 14 days
- Fix (or mitigation) target: 30 days for critical, 90 days for others
- Public disclosure coordinated with you after fix is released

### Scope

This policy applies to the content of the `pm-design-coach` plugin itself. It does not cover:
- The Claude Code CLI (report to Anthropic)
- Jira, Confluence, or other third-party systems the plugin produces output for
- Your organization's handling of the plugin's output

## Privacy

This plugin:
- Does **not** collect telemetry
- Does **not** make network requests of its own
- Does **not** transmit your product designs, epics, or stories anywhere beyond the LLM you've chosen to run it with
- Writes only to your local filesystem (`./pm-design-coach/` in your working directory)

All data generated stays on your machine unless you explicitly share it.

## AI usage transparency

This plugin is a set of prompts, skills, and workflows that are executed by a Large Language Model (Claude Code, Claude.ai, ChatGPT, Gemini, or whatever LLM you choose). Every interaction with the plugin involves sending your inputs — including product designs, PRDs, hypotheses, metrics, epics, and stories — to whichever LLM you've chosen to run it with. That LLM provider's data-handling policies apply to the content of your session.

**What this means in practice:**

- If you're using Claude Code with the Anthropic API → Anthropic's [data usage policy](https://www.anthropic.com/legal/privacy) applies to your session content
- If you're using the standalone prompts in ChatGPT / Gemini / another LLM → that provider's policy applies
- If you're on an enterprise plan with zero-data-retention terms (Claude Enterprise, OpenAI Enterprise, etc.) → your session content follows those terms

The plugin itself adds no data transmission. It is pure markdown and prompts.

**For regulated industries** (healthcare, finance, legal, government): verify your LLM provider's agreement covers your regulatory posture (HIPAA BAA, SOC2, FedRAMP, etc.) before using the plugin on PHI, PCI, or other regulated data. The plugin's own file outputs stay local; the LLM interaction is where the compliance perimeter matters.

**Technology-constraint clarification in-product:** Step 1 of the `product-design` skill explicitly asks the user whether AI is a permitted solution in their product. "No AI allowed" (regulation, no ML capability, cost, trust) skips the AI gate entirely and routes to the conventional branch. This is separate from the question of whether the plugin itself uses an LLM to execute (it does, unavoidably).

## Dependencies

This plugin has zero runtime dependencies. It is pure prompts, skills, and markdown. There is no `package.json`, no `requirements.txt`, no binary. Supply-chain attack surface is limited to:
- The Claude Code CLI itself (upstream Anthropic concern)
- The LLM provider you use

Both are outside the scope of this plugin's security policy.
