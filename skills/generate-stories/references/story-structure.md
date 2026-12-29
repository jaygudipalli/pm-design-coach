# Story Structure Reference

INVEST-format story template with PM-level acceptance criteria and dev hints. Produced by the `story-writer` agent.

## Standard story structure

```markdown
## STORY-01: Add client events for pickup order lifecycle

**Parent Epic:** EPIC-01 (Instrument pickup order events)
**Workstream:** Data
**Priority:** P0
**T-shirt:** M
**Story Points (Jira):** 3

### Traceability
- **Hypothesis fragment:** "customers will trust the service and return"
- **Metric moved:** Enables measurement of 90-day repeat-order rate (North Star)
- **Eval criterion:** (N/A — conventional product)

### User story
As a **data analyst on the pickup team**
I want **client-side events firing at every stage of the pickup order lifecycle**
So that **I can measure substitution rate, SMS response rate, and pickup NPS in a dashboard**

### Acceptance Criteria (Given / When / Then)
AC-1:
  **Given** a customer places a pickup order
  **When** the order transitions through states (placed, pick-started, substitution-decision, pick-complete, picked-up)
  **Then** each state transition fires a client event with order_id, state, timestamp, and customer_id_hash

AC-2:
  **Given** events are firing in production
  **When** compared against server-side order-state transitions
  **Then** event delivery rate is ≥99% within 24h

AC-3:
  **Given** events contain customer information
  **When** inspected in the data warehouse
  **Then** no raw PII (email, phone, address) appears in event payload — only customer_id_hash

### Dev notes (hints — not full spec)
- Use existing event SDK; do not add a new client dependency
- customer_id_hash should use the same salt as existing analytics pipeline for joinability
- Event schema should be versioned (v1) to allow future evolution
- Backfill not required — forward-looking only

### Out of scope
- Server-side substitution events (handled in STORY-02)
- Dashboard construction (handled in STORY-03)
- Data warehouse schema changes (handled in parallel Infra epic)

### Definition of Done
- [ ] All AC pass
- [ ] Unit tests for event emission logic
- [ ] E2E test: full pickup flow emits expected event sequence
- [ ] Event schema documented in team wiki
- [ ] Analytics team notified; signoff received
- [ ] PR reviewed and merged
- [ ] Deployed to production; monitoring shows events flowing
```

## Variations

### Technical / infrastructure story

Technical stories still need a user (the developer, operator, or SRE) and still need business value traceability:

```markdown
### User story
As a **backend engineer on the pickup team**
I want **a feature flag wrapping the new substitution flow**
So that **we can kill the rollout in <2 minutes if guardrail metrics breach, protecting the 90-day repeat-rate goal**
```

### Spike / research story

Spikes are time-boxed investigations, not shipped work:

```markdown
### User story
As the **pickup PM**
I want **a 3-day spike into Jira's SMS webhook pricing at our volume**
So that **we can set a realistic SMS cost guardrail for the full rollout**

### Acceptance Criteria
- Report delivered documenting: estimated SMS volume per pickup order, 3 vendor pricing options, recommendation
- Decision captured in design.md under "Risks & costs"
```

## INVEST validation (checklist before writing)

Before producing a story, confirm each INVEST principle:

- [ ] **Independent** — can be built without finishing another story in the same epic first?
- [ ] **Negotiable** — the AC describe behavior, not implementation?
- [ ] **Valuable** — delivers observable value (even if internal)?
- [ ] **Estimable** — an engineer could T-shirt this?
- [ ] **Small** — fits in one sprint (max L; XL is a smell)?
- [ ] **Testable** — every AC is verifiable?

If any NO → rewrite.

## Common anti-patterns to avoid

- **"As a user, I want the system to work"** — no specific role, no specific capability, no value tied to outcome. Reject.
- **AC as technical specs** — "The API returns HTTP 200 with JSON schema X" — too prescriptive. Push to behavior.
- **AC as implementation steps** — "Create the table, write the migration, add the endpoint" — these are tasks, not AC.
- **Stories without epics** — every story has a parent. If no epic exists, create the epic first.
- **5+ ACs per story** — story is too big; split.
- **XL story** — recommend splitting. Usually hidden complexity.

## Story title conventions

- **Imperative verb** first: "Add", "Build", "Instrument", "Integrate", "Migrate"
- **Specific noun**: not "the dashboard" but "the pickup quality dashboard"
- **Short**: aim for 6–10 words max
- Examples:
  - ✅ "Add client events for pickup order lifecycle"
  - ✅ "Build pickup quality dashboard"
  - ❌ "Dashboard work" (too vague)
  - ❌ "Implement the full pickup order quality metrics dashboard with all 7 charts and segmentation filters" (too long; multiple stories)
