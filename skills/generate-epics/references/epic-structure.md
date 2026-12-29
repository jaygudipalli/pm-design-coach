# Epic Structure Reference

The exact structure every epic follows in `./pm-design-coach/epics.md`. Produced by the `epic-architect` agent.

## Workstream taxonomy

Every epic belongs to exactly one workstream:

| Workstream | What it covers |
|---|---|
| **Backend** | APIs, services, databases, background jobs |
| **Frontend** | User-facing surfaces (web, mobile, embedded) |
| **Data** | Event instrumentation, dashboards, data warehouse schema |
| **Infra** | Scaling, observability, networking, cloud provisioning |
| **AI-ML** | Model training, serving, gold-set labeling, eval pipeline |
| **DevOps** | CI/CD, feature flags, kill switches, release engineering |
| **Design** | UX flows, interaction design, visual design, prototyping |
| **PM** | PRD finalization, stakeholder alignment, launch comms planning |
| **GTM** | Launch messaging, enablement, pricing/packaging, sales |
| **Legal** | Privacy review, ToS updates, compliance sign-off |

Cross-workstream work → split into dependent epics (e.g., "Data epic" blocks "Frontend analytics epic").

## Standard epic structure

```markdown
## EPIC-01: [Imperative title — "Instrument pickup order events"]

**Phase:** v1 MVP
**Workstream:** Data
**Priority:** P0
**T-shirt:** M
**Dependencies:** none

### Traceability
- **Hypothesis step served:** Step 6 — "pickup customers will return if they trust the service"
- **Outcome metric moved:** North Star (90-day repeat-order rate) — provides measurement infrastructure
- **MVP capability:** Measurement precondition for all leading indicators

### Description
Ship client + server events needed to measure pickup order quality, substitution handling, SMS response, and 90-day repeat behavior. Without this epic, no leading indicator can be measured and the A/B test cannot be run.

### Acceptance Criteria (epic-level)
- [ ] All events listed in design.md Metrics section firing in production within <1% loss rate
- [ ] Dashboard for pickup quality metrics live in [tool] and shared with team
- [ ] 90-day repeat cohort query defined and tested against historical data
- [ ] Documentation for event schema published

### Out of scope
- Picker-specific productivity events (deferred to Phase 2 picker incentive program)
- Real-time alerting on metric drops (handled by existing infra observability team)

### Dev notes (hints)
- Reuse existing order-event pipeline; do not stand up new ingestion
- PII must not appear in event payloads (customer_id hash only)
- Backfill not required — forward-looking only
- Expected volume: ~500K events/day

### Stories
- STORY-01: Add client events for pickup order lifecycle
- STORY-02: Add server events for substitution decisions
- STORY-03: Build pickup quality dashboard
- STORY-04: Validate 90-day repeat cohort query
```

## Typical MVP epic coverage

For any MVP, expect roughly this breakdown (adjust per product):

| Workstream | # Epics | Notes |
|---|---|---|
| Data | 1 | Always present — instrumentation is non-negotiable |
| Backend | 1–2 | Core capability service |
| Frontend | 1–2 | User-facing surface(s) |
| DevOps | 1 | Feature flag + kill switch |
| Design | 1 | UX flows + visual (parallel with Frontend) |
| PM | 1 | PRD finalization + launch comms |
| AI-ML | 1–2 | Model + eval (AI products only) |
| Infra | 0–1 | Only if new services or scale pressure |
| GTM | 0–1 | Only if customer-facing launch |
| Legal | 0–1 | Only if regulated or new PII/PCI/PHI handling |

Rough total: **6–10 MVP epics** for most products. If you're above 15, scope is too large; split into v1 and Phase 2.

## Dependency patterns

### Pattern 1 — Linear critical path
```
Data → Backend → Frontend → Launch
```
Simplest; use when MVP is one feature with one surface.

### Pattern 2 — Parallel workstreams with convergence
```
Data ──┐
        ├─→ Frontend ─┐
Backend ┘              ├─→ Launch
Design ────────────────┘
```
Use when multiple workstreams can build in parallel after Data is ready.

### Pattern 3 — AI-specific
```
Data → AI-ML (model + eval) → Backend (serving) → Frontend → Rollout gates (shadow → 1% → 10% → 50% → 100%)
```
Use for all AI products.

## Dependency rules

- **Data epic always P0 and shipped first.** No measurement = no launch.
- **Feature-flag epic (DevOps) ships before any user-facing epic.** No kill switch = no launch.
- **AI model epic must meet offline eval bar before AI-UI epic ships.** No bar = no user exposure.
- **Legal epic ships before any epic touching new PII/PHI/PCI.** No approval = no code.

## Epic sizing (T-shirt)

| Size | Duration | Story count | Example |
|---|---|---|---|
| M | 1 sprint | 1–3 | Single-endpoint service |
| L | 2 sprints | 4–6 | New feature across backend + frontend |
| XL | 3–4 sprints | 7–10 | New product surface |
| XXL | 5+ sprints | 11+ | **Not allowed — split first** |

If an epic sizes to XXL, the `epic-architect` agent will refuse and recommend splitting (usually by sub-capability or by phase).
