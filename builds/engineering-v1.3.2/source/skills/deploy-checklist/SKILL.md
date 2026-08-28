---
name: deploy-checklist
description: RELEASE-READINESS ASSESSMENT — assembles and checks the pre-deployment evidence for a release as a whole, and produces the rollback plan. Use for open questions about a release: "is this ready to ship", "what's left before we deploy", "pre-deploy checklist", releases carrying migrations or feature flags. It reports whether prerequisites are assembled; it does NOT authorize or execute any deployment. Once a specific cloud or Workspace target and mutation are identified, that individual change goes to cloud-change-gate.
argument-hint: "[service or release name]"
---

# Deploy / Activation Gate

Release: `$ARGUMENTS`

Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root).

## Activation is its own gate

`implementation → validation → independent review → reconciliation → activation → closeout`

A merged PR, a green CI run, and a successful deploy to a staging (non-production)
environment are **evidence**, not
authorization. Activation requires its own current approval, identified by name and
location. If that approval cannot be pointed at, the gate is `BLOCKED` — say so rather
than proceeding.

## What this skill does and does not do

**Does:** assemble and check release-readiness evidence; produce the rollback plan and
triggers; report whether the prerequisites for a release are in place.

**Does not:** authorize a deployment, execute a deployment, or stand in for the
authorization of any individual cloud mutation. Its output is a readiness assessment,
never a go decision.

**Deployment authority is never inherited.** A lane or worker authorization that
permits repository-local execution does not carry it — see the non-expansion list in
[GOVERNANCE.md §5](../../GOVERNANCE.md). Activation is authorized on its own, every
time.

**Boundary with `cloud-change-gate`:** this skill governs the release as a unit and is
where an open "is this ready?" question lands. Each specific GCP resource, IAM,
service-account, secret, or environment change — once the target and the mutation are
identified — is *separately* governed and runs through `cloud-change-gate`. A release
readiness assessment does not cover any of them.

## Governed-reviewer applicability — resolve first

`mg-pr-governance-reviewer` governs MG Guide / AI Rolodex pull requests. Determine
whether it applies to **this** repository and workflow, then follow exactly one branch:

| Applicability | Required behavior |
|---|---|
| **Applies** | Require its disposition according to **its own current contract**. Record what it returned. Do not re-derive it, and do not restate its check policy, verdict names, or freshness rules here. |
| **Does not apply** | Record governance disposition as `NOT_APPLICABLE`. **Do not block the release on a disposition that will never be produced.** Record the applicable review evidence directly — approvals, observed CI states, results of any test/lint/build execution — and state that the non-governed path was used. |
| **Cannot be established** | `UNKNOWN`. Stop and ask which applies. Do not guess either way. |

State the branch taken, and why, in the checklist output.

## Establish before the checklist

| Item | Verified from | Unverified → |
|---|---|---|
| Service / target | Live inspection | `UNKNOWN`, blocks |
| Release revision | `git rev-parse` / PR head SHA | `UNKNOWN`, blocks |
| Target environment | Explicit operator statement or config read | `UNKNOWN`, blocks |
| Deploy command | The repository's own tooling | Never invent one |
| Test / lint / build commands | The repository's own tooling | Never invent one; executing them is HELD unless already covered by an authorized lane or worker scope ([GOVERNANCE.md §5](../../GOVERNANCE.md)) |
| Activation authority | Named artifact or decision | `UNKNOWN`, blocks |
| Governed-reviewer applicability | Explicit determination — see above | `UNKNOWN`, stop and ask |
| Governance disposition | Its output **if it applies**; otherwise `NOT_APPLICABLE` | Only blocks when the reviewer applies and its disposition is missing |

## Checklist

```markdown
## Deploy Checklist: [Service/Release] @ [revision]
**Date:** [date] | **Deployer:** [name] | **Target env:** [env]
**Activation authority:** [artifact/decision, or UNKNOWN — BLOCKED]

### Pre-Deploy
- [ ] Governed-reviewer applicability determined: `APPLIES` | `NOT_APPLICABLE` | `UNKNOWN`
- [ ] If `APPLIES`: disposition obtained from `mg-pr-governance-reviewer` and recorded
- [ ] If `NOT_APPLICABLE`: review evidence recorded directly (approvals, observed CI
      states, test/lint/build results) and the non-governed path stated
- [ ] If `UNKNOWN`: stopped for clarification — do not continue this checklist
- [ ] No known critical bugs in the release
- [ ] Only intended changes present in the release diff
- [ ] `git diff --check` clean
- [ ] Database migrations tested, and reversibility stated (if applicable)
- [ ] Feature flags configured, default state confirmed (if applicable)
- [ ] Cloud changes inside this release each cleared through `cloud-change-gate`
- [ ] Secrets and environment values confirmed present by name — values never printed
- [ ] Rollback plan documented and tested
- [ ] Rollback triggers set with concrete thresholds (see below)
- [ ] On-call / responsible human notified

### Deploy — every step held for explicit go-ahead
- [ ] **Human action required:** deploy to the staging (non-production) environment; verify
- [ ] **Human action required:** run smoke tests
- [ ] **Human action required:** production deploy (canary where available)
- [ ] Monitor error rate and latency through the agreed window
- [ ] Verify key user flows

### Post-Deploy
- [ ] Metrics nominal against the pre-deploy baseline
- [ ] Release notes / changelog updated
- [ ] Stakeholders notified (drafted; sent on approval)
- [ ] Related tickets closed
- [ ] Proof recorded: revision, commands run, results of any test/lint/build
      execution, observed CI state, governance disposition (or `NOT_APPLICABLE`),
      who authorized activation

### Rollback Triggers
- Error rate exceeds [threshold]
- P50 / P95 latency exceeds [threshold]
- [critical user flow] fails

### Rollback Procedure
[exact steps, resolved from the repository's own tooling]
```

## Rollback thresholds

Thresholds come from an observed baseline. Sources, in order:

1. A monitoring connector, if one is reachable in the session — pull current baselines
   and pre-fill, citing the window observed.
2. Values the operator supplies from their own dashboards.
3. Otherwise: mark them `UNKNOWN`, state plainly that **rollback triggers are
   undefined**, and name what would resolve it — connect monitoring, or supply the
   baseline. Do not fill in conventional numbers.

No monitoring connector is declared by this plugin. Expect path 2 or 3 and say which
one was used.

## Write posture

The non-production (staging) deploy, the production deploy, the flag flip, the
migration run, the smoke
tests, and the stakeholder notification are all consequential — **including the
non-production ones**. Each is drafted and held for explicit go-ahead. This skill
prepares and verifies; it does not ship.

## Customization

- "we use feature flags" → flag verification and default-state steps
- "this includes a database migration" → migration reversibility and data-safety steps
- "this is a breaking API change" → consumer notification and deprecation steps
