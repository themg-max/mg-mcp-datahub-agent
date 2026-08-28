---
name: tech-debt
description: Identify, categorize, and prioritize technical debt. Trigger with "tech debt", "technical debt audit", "what should we refactor", "code health", or when the user asks about code quality, refactoring priorities, or maintenance backlog. Produces a prioritized, evidence-backed remediation plan — not unattributed refactoring.
---

# Tech Debt

Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root). This skill produces an
assessment and a plan. Remediation work is separately scoped and authorized —
route each item through `bounded-worker-packet` or OL3 when it is picked up.

## Categories

| Type | Examples | Risk |
|------|----------|------|
| **Code** | Duplicated logic, poor abstractions, magic numbers | Bugs, slow development |
| **Architecture** | Wrong service boundary, wrong data store, collapsed authority | Scaling and governance limits |
| **Test** | Low coverage, flaky tests, missing integration tests | Regressions ship |
| **Dependency** | Outdated or unmaintained libraries, drifted lockfiles | Security vulnerabilities |
| **Documentation** | Missing runbooks, outdated READMEs, tribal knowledge | Onboarding pain, incident delay |
| **Infrastructure** | Manual deploys, no monitoring, no IaC | Incidents, slow recovery |
| **Governance** | Over-broad IAM, unscoped service accounts, secrets in code, missing proof artifacts, phases collapsed in practice | Unauthorized change, unrecoverable state |

Governance debt is real debt. It is usually the highest-risk category and the least
visible, because nothing is failing yet.

## Prioritization

Score each item:

- **Impact** — how much it slows the team down (1-5)
- **Risk** — what happens if it is not fixed (1-5)
- **Effort** — how hard the fix is (1-5, inverted: lower effort ranks higher)

`Priority = (Impact + Risk) × (6 − Effort)`

Security and governance items carry a floor: an over-broad permission, a committed
secret, or a missing authorization gate ranks high regardless of effort score.

## Evidence

Each item cites where it was observed — file and line, or the artifact and how it was
read. An item without evidence is a hypothesis; label it as one. Do not report a
dependency as outdated without reading the manifest and lockfile, and do not propose an
upgrade without determining the owning package and required scope.

## Write posture

This skill produces an assessment. It does not refactor, upgrade a dependency, edit a
manifest, or open tickets — each of those is separately scoped and authorized. See
[GOVERNANCE.md §5](../../GOVERNANCE.md).

## Output

A prioritized list with, per item: category, evidence with provenance, impact/risk/
effort scores, business justification in plain language, and estimated effort. Then a
phased remediation plan that can run alongside feature work, with each phase naming
what authorizes it. Flag anything that must not be bundled into an unrelated change.
