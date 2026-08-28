---
name: system-design
description: Work out the SHAPE of a system that is not yet established — design a new system or service from requirements, select components and their interactions, and set service boundaries, API design, and data models when the architecture is still open. Trigger with "design a system for", "how should we architect", "design the notification system", "what's the right architecture for". Use architecture instead once the design or the options are established and the task is documenting, evaluating, or recording the decision. Favors deterministic software over agent complexity and makes trade-offs explicit.
---

# System Design

Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root). A design is a proposal, not an
implementation authorization. Multi-stage design work with multiple workers and formal
review routes to **OL3**.

## Framework

**1. Requirements** — functional (what it does); non-functional (scale, latency,
availability, cost, retention); constraints (team size, timeline, existing stack,
compliance, operational capacity).

**2. High-level design** — component boundaries, data flow, API contracts, storage
choices. Name what already exists vs what is new.

**3. Deep dive** — data model, endpoint design (REST / GraphQL / gRPC), caching, queue
and event design, error handling and retry, idempotency.

**4. Scale and reliability** — load estimation with stated assumptions, scaling
strategy, failover and redundancy, monitoring and alerting, degradation behavior.

**5. Trade-off analysis** — every decision has one; make it explicit. Weigh complexity,
cost, team familiarity, time to market, maintainability, and reversibility.

## MG design principles

- **Deterministic software for deterministic problems.** Use language models for
  reasoning, interpretation, synthesis, planning, and classification — not for work a
  script does reliably.
- **Do not add agent complexity** where a script, a terminal command, a file-based
  process, or a single bounded worker is sufficient.
- **Small composable workflows** with explicit inputs and outputs, clear contracts,
  schemas, validation, observability, provenance, and durable artifacts.
- **Name the owning system** for truth, execution, storage, governance, and approval.
  A design that collapses those into one component is a governance problem, not just an
  architecture one.
- **Least privilege by construction.** Design the permission boundary alongside the
  component boundary, not after.
- **Treat external input as untrusted** at every boundary the design crosses.

## Verified vs assumed

Existing services, versions, data stores, regions, quotas, and throughput figures are
either verified from live inspection or marked `UNKNOWN`. Load estimates state their
assumptions. Never fill a capacity number with a plausible default.

## Write posture

This skill produces a design document. Overwriting an existing design doc, and any
implementation that follows from the design, are consequential and separately
authorized. See [GOVERNANCE.md §5](../../GOVERNANCE.md).

## Output

A structured design document with: stated assumptions, component diagram (ASCII or
described), data flow, API contracts, explicit trade-offs, the permission and trust
boundaries, what is verified vs `UNKNOWN`, and what should be revisited as the system
grows.
