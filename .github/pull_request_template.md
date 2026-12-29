# Pull Request

## What this PR does

<!-- 1–3 sentence summary -->

## Type of change

- [ ] New skill / agent / command
- [ ] New worked example
- [ ] Framework / rubric change
- [ ] Bug fix
- [ ] Documentation only
- [ ] Open-source governance

## Linked issues

<!-- Fixes #NN / Addresses #NN / Related to #NN -->

## Checklist

### For all PRs
- [ ] Changes follow the [style guide](CONTRIBUTING.md#style) (neutral voice, specifics over vague, no emojis)
- [ ] If a skill was added/modified: trigger-phrase description tested against real PM asks
- [ ] If a reference doc was added: linked from the relevant SKILL.md
- [ ] CHANGELOG.md updated under `[Unreleased]`
- [ ] Plugin still validates (see [CONTRIBUTING.md](CONTRIBUTING.md#validating-locally))

### For new skills / agents
- [ ] YAML frontmatter correct (name, description, tools for agents)
- [ ] `description` field includes concrete trigger phrases PMs actually use
- [ ] Mandatory "when to push back" section (for agents)

### For new worked examples
- [ ] All 8 (conventional) or 9 (AI) steps walked
- [ ] Hypothesis uses X → Y format with timeline and guardrail
- [ ] Traceability check in final summary: problem metric === hypothesis metric === North Star
- [ ] Industry and user named clearly in the frontmatter
- [ ] At least 3 unhappy paths listed with mitigations

### For framework changes
- [ ] Rationale documented in the PR body
- [ ] Impact on existing worked examples considered (do any need updating?)
- [ ] Impact on PRD rubric considered

## Breaking changes?

- [ ] No
- [ ] Yes — described below

<!-- If breaking, describe how users upgrade -->

## Screenshots / examples (if applicable)

<!-- Show what changed, especially for UX-sensitive items like skill descriptions -->
