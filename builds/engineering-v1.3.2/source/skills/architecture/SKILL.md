---
name: architecture
description: DOCUMENT or EVALUATE an architecture that already exists or has already been proposed — architecture decision records (ADRs), bounded technology choices between known options (e.g. Kafka vs SQS), reviews of a proposed design, and consequence/trade-off analysis of an established design. Use when the options or the design are already on the table. Use system-design instead when the shape of the system is still open and must be worked out from requirements. An accepted ADR records a decision; it does not authorize implementation.
argument-hint: "<decision to record, or architecture to evaluate>"
---

# Architecture Decision Record

Subject: `$ARGUMENTS`

Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root).

## An ADR is not an authorization

An ADR records a decision and its reasoning. It does not authorize implementation,
deployment, or spend. `Accepted` means the decision stands; the implementation still
enters `implementation → validation → independent review → reconciliation → activation`
with its own
gates. State this explicitly in the record so it is not read as a work order.

Multi-stage architecture work with multiple workers, independent review, and formal
closeout routes to **OL3**. This skill produces the record and the analysis.

## Write posture

Producing a new ADR proceeds normally. **Overwriting or superseding an existing ADR is
consequential** — an ADR is a durable decision record, so show the change and hold for
explicit go-ahead, and mark the superseded record rather than deleting it. See
[GOVERNANCE.md §5](../../GOVERNANCE.md).

## Before writing

- **Check for a prior decision.** Search MG MCP decision history and approved docs
  before proposing a new one — an ADR that contradicts a standing approved decision is
  a conflict to surface, not a fresh choice to make. If retrieval returns nothing, walk
  the fallback ladder (exact title → shortened → normalized → alias → packet ID) before
  concluding none exists.
- **Do not invent the current state.** Existing services, versions, data stores,
  regions, and quotas are verified or `UNKNOWN`.
- **Name real constraints.** Team size, timeline, existing stack, budget, compliance.
  An ADR written without constraints optimizes for the wrong thing.

## Modes

**Create an ADR** — "should we use Kafka or SQS for our event bus?"
**Evaluate a proposed or existing architecture** — "review this microservices proposal"
**Analyze consequences and trade-offs of an established design**

All three modes assume the design, or the set of options, is already on the table. This
skill does **not** do open-ended system design. When the shape of the system is still
open and has to be worked out from requirements, that is `system-design` — run it first,
then return here to document or decide.

## Output

```markdown
# ADR-[number]: [title]

**Status:** Proposed | Accepted | Deprecated | Superseded
**Date:** [date]
**Deciders:** [who must sign off — named, not "the team"]
**Supersedes / superseded by:** [ADR reference, if any]
**Authorization note:** This record documents a decision. It does not authorize
implementation, deployment, or spend.

## Context
[situation and forces at play; verified current state, with UNKNOWNs named]

## Constraints
[timeline, team, existing stack, budget, compliance, operational capacity]

## Decision
[the change being proposed]

## Options Considered

### Option A: [name]
| Dimension | Assessment |
|-----------|------------|
| Complexity | |
| Cost | |
| Scalability | |
| Operational burden | |
| Team familiarity | |
| Reversibility | |

**Pros:** · **Cons:**

### Option B: [name]
[same]

## Trade-off Analysis
[the real trade-offs, with reasoning — not a scorecard]

## Consequences
- [what becomes easier]
- [what becomes harder]
- [what must be revisited, and when]

## Prior decisions consulted
[MG MCP decision history / approved docs, with record identifiers — or "none found
after fallback ladder"]

## Open questions / UNKNOWN
[what could not be established, and the smallest step that would resolve it]

## Action Items
1. [ ] [implementation step — owner]
2. [ ] [follow-up — owner]

## Next governed action
[the next phase and what authorizes entering it]
```

Action items describe work; they do not authorize it. Each one still enters its own
phase gate when it is picked up.

## Tips

1. **State constraints upfront** — "ship in 2 weeks" or "must handle 10K rps" shapes
   the answer more than the technology comparison does.
2. **Name your options** — explicit alternatives produce a more balanced analysis, even
   when you already lean one way.
3. **Include non-functional requirements** — latency, cost, team expertise, and
   maintenance burden usually decide it.
4. **Prefer the boring option** — deterministic software for deterministic problems;
   reserve agent complexity for interpretation, synthesis, and classification.
