# Contributing to PM Design Coach

Thanks for considering a contribution. This plugin is for the PM community — your real-world experience makes it better.

## Code of Conduct

By contributing, you agree to abide by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

### Easiest contributions

**1. New worked examples.** Most valuable. Open `skills/product-design/references/` and look at existing examples for format. A good example:
- Names the product type (AI/conventional), user, industry clearly in the file header
- Walks all 9 steps (or 8 for conventional) — not just the fun ones
- Includes real numbers for hypothesis movement (X → Y)
- Lists at least 3 unhappy paths with mitigations
- Produces a full metric tree, not just a North Star
- **Final summary includes the traceability chain** (Problem metric === Hypothesis metric === North Star)

Industries we'd love more examples in: dev tools, logistics, climate tech, biotech, govtech, creator economy, B2B marketplaces.

**2. Trigger phrase improvements.** Skills only run if their description matches how PMs actually ask. If you catch a case where a PM asked for product design help and the skill didn't trigger, open an issue with the exact phrasing.

**3. Rubric refinements.** If a PRD review scored 4/5 on metrics but the PRD was actually weak, the rubric needs sharpening. Open an issue with the (anonymized) PRD and the expected score.

### Framework contributions

**4. Gate refinements.** The 3 gates (AI vs Conventional, Outcome Discipline, Traceability) are the plugin's core value. If you've encountered a PM failure mode none of the gates catch, propose a new one or extend an existing one.

**5. New ticket-system output.** v1.2 ships Jira CSV. Linear, GitHub Issues, Azure DevOps, Asana are all potential additions. See [ARCHITECTURE.md](ARCHITECTURE.md#adding-a-new-ticket-system-output-format).

**6. New skills / agents / commands.** Follow the structure in [ARCHITECTURE.md](ARCHITECTURE.md#extending-the-plugin).

### Documentation contributions

- Fix typos, broken links, outdated references
- Add translations (if English version is stable)
- Add real-world case studies (anonymized)

## Pull request process

1. Fork, branch from `main`
2. Make your change
3. **Update CHANGELOG.md** under `[Unreleased]` — this is required for all PRs
4. Validate your plugin locally (see below)
5. Open a PR using the [PR template](.github/pull_request_template.md)

### PRs we'll close without review

- PRs that add telemetry, analytics, or any form of usage tracking
- PRs that make the plugin call external APIs
- PRs that add emojis to framework content (only the README/badges use them)
- PRs that bundle unrelated changes (split into multiple PRs)

## Style

The plugin is a product manager coaching a colleague — not a spec template. When writing or editing skill/agent content, write for that voice:

- **Prose by default, structure for deliverables.** A paragraph explaining reasoning > a bullet list. Tables are for genuine comparisons (Impact × Effort, metric tree) — not for narrative content.
- **First-person-ish coaching voice.** "Here's what I'd push on..." / "The thing I'd worry about is..."
- **Address the user directly** like a colleague, not a spec.
- **Tight by default.** A sentence often beats a paragraph. A paragraph often beats a table.
- **Don't pre-announce steps.** The step numbers are for the skill's internal reference, not headers for the user.
- **Specific over vague.** Numbers over adjectives.
- **Define jargon on first use.** Especially industry terms (healthcare, fintech).
- **No emojis in framework content.** README/badges only.
- **Push back with reason.** Agents that refuse should say why, not just refuse.

The structured artifacts (hypothesis statement block, metric tree, eval plan, epic breakdown, INVEST stories) remain structured — those are the deliverables the user takes away. Everything leading up to them is prose.

### Markdown style

- Use `##` for section headers, `###` for subsections
- Fenced code blocks with language (` ```markdown`, ` ```bash`)
- Tables for structured comparison (not for narrative content)
- Links should be relative (`[CONTRIBUTING.md](CONTRIBUTING.md)`), not absolute URLs

## Validating locally

Before submitting:

### 1. Manual smoke test
```bash
# Install your branch into Claude Code
/plugin install /path/to/your-fork

# Run the affected skill end-to-end on a realistic scenario
/design   # (for product-design changes)
/epics    # (for delivery pipeline changes)
```

### 2. Automated validation
```bash
# Run the GitHub Actions workflow locally (requires act: https://github.com/nektos/act)
act -j validate-manifest
act -j validate-frontmatter
act -j validate-references
```

Or push a PR and let the CI run.

### 3. Verify gates still fire
After a framework change, run the Google scenario (`/design` → AI product) and the Kroger scenario (`/design` → conventional product). Verify:
- AI gate still enforces the 2-question test
- Outcome test still catches output metrics
- Traceability check still blocks broken chains

## Versioning

See [ARCHITECTURE.md § Versioning](ARCHITECTURE.md#versioning).

- **Major** — breaking changes to skill behavior or file formats
- **Minor** — new skills, agents, commands, worked examples, gates
- **Patch** — bug fixes, trigger tuning, doc improvements

Bump `plugin.json` version and update CHANGELOG with every PR.

## License

By contributing you agree your contribution is licensed under MIT, same as the rest of the plugin.

## Thank you

Every contribution — big PR, small typo fix, feature request — makes this plugin more useful to the PM community. Thanks for being part of it.
