# Changelog

All notable changes to PM Design Coach are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Beginner-focused README with a visual workflow, command chooser, sample conversation, and output guide.
- Clone-and-load setup instructions and namespaced commands for Claude Code.
- Clear separation between user guidance and maintainer architecture documentation.

---

## [1.3.1] — 2026-12-15

### Changed (readability pass + missing-answer rule)

User testing after v1.3.0 showed that even with the "prose over templates" shift, the plugin's output was still hard to read for a normal human — dense walls of text, long sentences with multiple clauses, jargon the user hadn't heard from the plugin before ("gate", "trait check", "retention leak", "baseline question"), and tables added where they didn't help. Also, the coach was silently filling in missing clarifying answers (e.g., assuming "US" for geography when the user hadn't answered it) instead of following up.

**Added to every skill and agent voice section**:
- **Short sentences.** If a sentence has three clauses, split it.
- **Plain words.** "Big" not "substantial." "Use" not "leverage." "Help" not "facilitate."
- **One idea per paragraph.** Four sentences max.
- **Skip tables that don't add clarity.** Only use tables when comparing 3+ things across 3+ dimensions.
- **Never use plugin-internal words with the user** ("gate", "trait check", "traceability chain", "outcome test", "baseline question", "MECE buckets", "senior-vs-junior tell"). Rephrase in plain English.
- **A PM who's never used the plugin should understand the response without decoding anything.**

**Added to `product-design/SKILL.md` Step 1**:
> If the user answers only some of your questions, don't assume the missing ones. Follow up briefly before moving on. "Got the user and the AI pick — what about geography? US only, or global?" Keep the follow-up short. Then wait.

### Files updated
- All 7 skills: added readability rules to the voice section
- All 5 agents: added readability rules to the voice section
- `prompts/product-design.md`: added readability rules + missing-answer rule
- `product-design/SKILL.md`: added missing-answer rule to Step 1

### Rationale
Direct user feedback: "most of this doesn't look like human... the responses this plugin generated should be easy to read for a normal human." The v1.3.0 "prose over templates" shift was necessary but not sufficient — prose can still be unreadable if it's dense, jargon-heavy, and long-winded. v1.3.1 adds explicit readability rules.

### Preserved
All capabilities, all gates, all delegations, all deliverables unchanged.

---

## [1.3.0] — 2026-12-15

### Changed (plugin-wide human-experience rewrite)

Based on an audit of every skill and agent, this release removes the remaining template-heavy residue that was leaking through as rigid headers and field-filled blocks even after the v1.2.4 voice shift. All framework capabilities, gates, delegations, and deliverables are preserved — only the surface (how the coach talks to the user) changed.

**Skills updated:**
- **`product-design/SKILL.md`** — rewrote all 9 steps as "what you need to figure out" rather than "format to produce." Explicit note that step numbers are internal reference, not output headers. Step 2 assumptions block removed in favor of natural-language assumption statement. Step 3 problem statement keeps the structured deliverable but introduces it conversationally. Step 4 user pick is a sentence or two, not a labeled list. Step 8 MVP described as paragraphs covering inputs/outputs/paths/risks, not a 6-field template. Summary close is a conversational wrap, not a 7-field form. Step 1.5 trait-table deliverable kept, but introduced with a conversational conclusion first.
- **`metric-diagnosis/SKILL.md`** — replaced strict "Output format" template with "What your response should cover" — a checklist of points for the coach to hit in natural prose. Copy-paste-ready incident document still offered on request.
- **`prd-review/SKILL.md`** — replaced strict output template with guidance on what the review should cover in prose. Verdict and critical gaps lead; rubric table surfaces as supporting detail, not as the opening.
- **`design-iterate/SKILL.md`** — added voice-and-style section; replaced "DESIGN ITERATION" block with conversational reporting. Traceability check stays as a visible verification block.
- **`generate-epics/SKILL.md`** — added voice-and-style section; softened push-back language from "refuse" to colleague-style pushback.
- **`generate-stories/SKILL.md`** — added voice-and-style section making clear that stories themselves stay structured (that's what engineers need) but the user-facing summary is prose.
- **`update-delivery-plan/SKILL.md`** — added voice-and-style section; replaced rigid change-preview template with a prose walkthrough of the delta.

**Agents updated:**
- All 5 agents had their "Hand-off" sections rewritten from bulleted field-lists to a single-sentence conversational nudge toward the next step.

### Preserved (capabilities and goals unchanged)
- 9-step design flow with all steps enforced
- 3 mandatory gates: AI vs Conventional decision, outcome discipline (3-question test), traceability check
- Default disposition: CONVENTIONAL — AI must earn its place via ≥2 Strong trait matches + failing baseline question
- Hypothesis format (If we X for Y, they will Z, moving metric A→B in time T, without degrading guardrail W)
- 5-layer metric tree (North Star + leading + guardrails + counter + diagnostic)
- AI eval framework (offline evals + online + hallucination/safety + staged rollout with kill switch)
- INVEST story discipline + Jira-importable CSV
- Workstream-organized epics with dependency ordering (Data always first)
- Session files written to `./pm-design-coach/` (design, epics, stories, Jira CSV, CHANGELOG)
- Change management via `/iterate` + `/update-plan` with ID preservation
- All agent delegations at Steps 6, 8, 9 of design flow
- All anti-pattern pushback (just phrased more conversationally now)

### Rationale
A full audit surfaced that the "Voice and style" sections added in v1.2.4 improved tone, but the step-by-step instructions below them still provided rigid templates that the coach mirrored in output. Headers like "### Step 1 — Clarify requirements" and "## Output format" with field-by-field templates leaked into the user experience. v1.3.0 fixes the mismatch — the instructions themselves are now consistent with the voice guidance.

---

## [1.2.5] — 2026-12-15

### Changed
- **AI question rephrased in plain language.** Previous versions asked the user to "pick (a) / (b) / (c)" with options that leaked internal plugin jargon ("the gate," "mandated by leadership"). PMs new to the plugin didn't know what "the gate" meant, and the wording felt like a form rather than a conversation.
- The coach now asks the AI question naturally — "can we use AI in the solution if it turns out to be the right fit?" — with three answers in plain language:
  - "Yes, if it genuinely helps" (open to either AI or conventional)
  - "No, keep this non-AI" (regulation / team / cost / trust / explainability blocks AI for v1)
  - "AI is required" (someone upstream has already decided)
- When the "AI is required" path collides with a trait check that favors conventional, the plugin surfaces the mismatch conversationally ("heads up — you said AI is required, but here's why conventional looks stronger...") instead of a formal "⚠️ Stakeholder escalation needed" warning header.
- Files updated: `skills/product-design/SKILL.md`, `prompts/product-design.md`

### Rationale
User feedback: "these options aren't straightforward at least for new users. (a) — I don't even know what these gates are. (c) — could AI be allowed to create a better experience? These should look like human questions." Fixed.

---

## [1.2.4] — 2026-12-15

### Changed
- **Voice shift: skills + agents now coach in prose, not templates.** Previous versions produced heavy structured output (headers for every sub-step, tables for narrative content) that felt like filling out a form. The plugin's role is a senior PM coaching a colleague — so the voice is now conversational prose by default. Structure is reserved for actual deliverables (hypothesis statement, metric tree, Impact×Effort table, final summary, eval plan, epic/story templates).
- Added "Voice and style" section to the top of:
  - `skills/product-design/SKILL.md`
  - `skills/metric-diagnosis/SKILL.md`
  - `skills/prd-review/SKILL.md`
  - `agents/hypothesis-sharpener.md`, `metrics-architect.md`, `ai-eval-designer.md`, `epic-architect.md`, `story-writer.md`
- Updated `CLAUDE.md` with voice guidance as a critical behavior
- Updated `CONTRIBUTING.md` style section to reflect the coaching voice

### Rationale
User feedback: "the output doesn't appear like human conversation. I want the skill to have human explanation." The step numbers and section headers were leaking into the user experience, making the coach sound like a spec document instead of a PM. The 3 gates (AI vs Conventional, outcome discipline, traceability) still fire — they just get surfaced through prose reasoning instead of pre-announced headers.

### Impact
Behavioral only. No file/output format changes. Existing worked examples, reference docs, and session-file templates unchanged.

---

## [1.2.3] — 2026-12-15

### Changed
- **AI constraint question upgraded from bullet-list item to a mandatory verbatim question.** The coach must now explicitly ask the user to pick (a) None / (b) No AI allowed / (c) AI mandated by leadership before proceeding to Step 1.5. Vague answers are re-asked, not inferred.
- Rationale: a buried bullet got glossed over in practice. An explicit multiple-choice question gets a direct answer, which is the whole point of a user-consent gate.
- Files: `skills/product-design/SKILL.md`, `prompts/product-design.md`

---

## [1.2.2] — 2026-12-15

### Added
- **Upfront technology-constraint question** added to Step 1 of `product-design`. Users now explicitly declare one of:
  - **None** — normal flow
  - **No AI allowed** — regulatory / capability / cost / trust constraint. Step 1.5 AI gate is skipped; conventional branch is loaded; AI noted as "constrained out, revisit when constraint lifts."
  - **AI mandated by leadership** — Step 1.5 still runs. If gate concludes conventional, output includes an explicit "stakeholder escalation needed" flag so the PM can take the gate's reasoning back to the mandating stakeholder.
- **AI usage transparency section** in `SECURITY.md` — explicit disclosure that the plugin executes via whichever LLM the user runs (Claude Code, ChatGPT, Gemini, etc.), with guidance for enterprise and regulated-industry users on which provider agreements govern session content.

### Changed
- `skills/product-design/SKILL.md` — Step 1 clarifications include technology-constraint; Step 1.5 handles all three constraint outcomes
- `prompts/product-design.md` — same updates for non-Claude-Code users
- `SECURITY.md` — expanded Privacy section + new AI usage transparency section

### Rationale
Three user scenarios weren't being handled:
1. Regulated / no-ML-capability / cost-constrained PMs who already know AI is off the table (wasted time walking the gate)
2. Leadership-mandated AI where the gate disagrees (plugin was silently either complying or going conventional without flagging the mismatch)
3. Users unclear whether using the plugin itself constitutes "sending data to AI" (it does — through the LLM they're running it with)

This release makes all three explicit.

---

## [1.2.1] — 2026-12-15

### Changed
- **AI vs Conventional gate (Step 1.5) tightened** — default disposition is now explicitly CONVENTIONAL; AI must be positively justified.
  - Trait classification sharpened to **Strong / Weak / No** (previously binary: applies or not). Only STRONG matches count toward AI justification.
  - Threshold raised: 0 Strong → conventional, 1 Strong → conditional (test baseline), ≥2 Strong → likely AI (still test baseline).
  - Baseline question (Q3) applies even when Strong matches exist — "AI as last resort" posture enforced.
  - New pushback patterns for the four most common misuses: "AI because leadership asked," "AI because competitor has it," "AI because we work at an AI company," "dismissing AI when it clearly fits."
- Updated: `skills/product-design/references/ai-vs-conventional-decision.md` (full rewrite with Strong/Weak/No examples per trait)
- Updated: `skills/product-design/SKILL.md` (Step 1.5 threshold + pushback)
- Updated: `skills/product-design/references/common-traps.md` (trap #8 reflects new default)
- Updated: `prompts/product-design.md` (standalone prompt for non-Claude-Code users)

### Rationale
PM feedback surfaced that the previous gate ("≥1 trait match") was too permissive — a single weak trait could justify AI when conventional would have shipped faster, cheaper, and solved the real problem. The tightened gate preserves the ability for AI to earn its place while making over-direction (the common failure) much harder.

### Impact on existing worked examples
No existing worked examples were affected:
- Google Search follow-up still → AI (4 Strong trait matches)
- Kroger pickup accuracy still → Conventional (0 Strong traits)
- Waymo first-ride pickup still → Conventional (0 Strong, 2 Weak)
- All other examples unchanged

---

## [1.2.0] — 2026-12-15

### Added
- **Delivery pipeline** — 4 new on-demand skills for taking a finalized design through to a Jira-ready backlog:
  - `generate-epics` — workstream-organized epic breakdown with dependencies, AC tied to outcome metrics, T-shirt sizing
  - `generate-stories` — INVEST stories with PM-level AC + dev hints, Jira-importable CSV output
  - `design-iterate` — modify an existing design in place; auto-rewrites affected sections, re-runs gates, flags stale epics/stories
  - `update-delivery-plan` — propagate design changes into existing epics/stories; preserves IDs; regenerates Jira CSV
- **2 new specialist agents**:
  - `epic-architect` — produces epic breakdown with workstream organization and dependency graph
  - `story-writer` — produces INVEST-validated stories with Jira-ready output
- **4 new slash commands**: `/iterate`, `/epics`, `/stories`, `/update-plan`
- **Session files** — plugin now writes to `./pm-design-coach/` in the working directory:
  - `design.md`, `epics.md`, `stories.md`, `jira-import.csv`, `CHANGELOG.md`
- **T-shirt sizing** with explicit Jira Story Point mapping (S=2, M=3, L=5, XL=8)
- **Jira CSV export** with standard field mapping and troubleshooting docs
- **Open-source governance**: Code of Conduct (Contributor Covenant 2.1), SECURITY.md, CHANGELOG, GitHub issue/PR templates, CODEOWNERS, basic CI validation workflow
- **Expanded docs**: USAGE.md, INSTALL.md, ARCHITECTURE.md

### Changed
- `plugin.json` bumped to 1.2.0; added repository/homepage placeholders
- README expanded with the new delivery pipeline and installation instructions
- CLAUDE.md updated with new component map

### Notes
- All v1.2 additions are **on-demand** — none of them trigger during a design conversation. They activate only on explicit user request.

---

## [1.1.0] — 2026-12-15

### Added
- **AI vs Conventional Decision Gate** at Step 1.5 — mandatory 2-question gate (6 traits + conventional baseline test) before branching; prevents PMs from adding AI without justification or dismissing AI when it fits
- **Outcome discipline** at Step 3 — 3-question outcome test (business impact, un-gameable, traceable) rejects output metrics (feature usage, acceptance rate) as North Stars
- **Traceability check** at Step 8 — `Problem metric === Hypothesis metric === North Star`; blocks progress if the chain breaks
- `ai-vs-conventional-decision.md` reference doc (full framework)
- `outcomes-and-traceability.md` reference doc (outcome test + lineage enforcement)
- Traps 8 (AI without justification), 10 (output metrics), 11 (broken chain) added to common-traps.md

### Changed
- `product-design` SKILL updated to make Step 1.5 gate mandatory
- `hypothesis-sharpener` agent now enforces metric-match with Step 3 problem statement
- `metrics-architect` agent now enforces 3-question outcome test + traceability check
- PRD rubric adds "Traceability" dimension
- Common traps grew from 8 to 12
- README highlights the three gates as the plugin's core value proposition

---

## [1.0.0] — 2026-12-15

### Added
- **Initial release** of PM Design Coach
- **3 skills**: `product-design` (9-step flow), `metric-diagnosis` (6-step playbook), `prd-review` (rubric audit)
- **3 specialist agents**: `hypothesis-sharpener`, `metrics-architect`, `ai-eval-designer`
- **3 slash commands**: `/design`, `/diagnose`, `/review`
- **6 worked examples** across AI and conventional:
  - AI: Uber drivers, Career Coach, Grocery Smart Basket, Healthcare Claims Review
  - Conventional: SaaS onboarding, Fintech fraud alerts
- **Supporting docs**: AI branch, conventional branch, common traps, cheat sheet, PRD rubric, metric-drop example
- **Standalone prompts** (`/prompts/`) for non-Claude-Code users (ChatGPT, Claude.ai, Gemini)
- MIT License
- README, CONTRIBUTING, CLAUDE.md

[Unreleased]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.2.5...v1.3.0
[1.2.5]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/jaygudipalli/pm-design-coach/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/jaygudipalli/pm-design-coach/releases/tag/v1.0.0
