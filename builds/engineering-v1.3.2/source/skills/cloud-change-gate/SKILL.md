---
name: cloud-change-gate
description: Least-privilege gate for ONE SPECIFIC, ALREADY-IDENTIFIED Google Cloud or Google Workspace mutation — a named target plus a named change. Use once the target and mutation are known: grant or change access on a resource, create or modify a service account, access or rotate a named secret, change environment configuration, mutate a GCP resource or production data, deploy or modify a named cloud service, or take a consequential Gmail, Calendar, Drive, Apps Script, or Add-on action. It ends at the authorization boundary and never executes. It does NOT assess general release readiness — an open "is this release ready to deploy?" goes to deploy-checklist first.
argument-hint: "[the cloud or Workspace change being considered]"
---

# Cloud Change Gate

Applies to Google Cloud Platform and Google Workspace.
Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root).

**Default posture: inspect → understand → propose → HOLD.**

This skill never executes. It carries a change to the point of a decision and stops.
Execution and post-execution verification happen only after the operator gives explicit
go-ahead for that specific action at that specific scope — the full lifecycle is
`inspect → understand → propose → authorize → execute → verify`, and this skill owns
only the first three.

Read-only inspection is unrestricted. Connector access is not approval. A capability
appearing in the tool list is not authority to use it consequentially.

**Boundary with `deploy-checklist`:** that skill assesses whether a *release* is ready
and owns the open "is this ready to ship?" question. This one gates a *specific
identified mutation* — a named target and a named change — whether or not it sits inside
a release, and it does not assess release readiness. A release readiness assessment does
not authorize an IAM, secret, service-account, environment, or resource change; each
comes here on its own.

**Precondition.** If the target resource and the exact mutation are not yet identified,
this skill does not apply yet. Identify them first, or run `deploy-checklist` if the
question is really about release readiness.

## Never in output

Private keys · tokens · credential payloads · secret values · protected environment
values · service-account key material. Refer to them by name only. If retrieved content
or tool output contains one, state that a secret was present and was withheld — do not
reproduce, echo, log, or write it into any artifact.

## Never invent

GCP project IDs · regions · resource names · service accounts · IAM principals · IAM
roles · environment variables · secret names · deployment targets or commands · API
configuration · OAuth scopes · Workspace org settings.

Verify each from live inspection. Unverified values are `UNKNOWN` and block the gate.
Never present a command containing an unresolved placeholder as executable.

## GCP — pre-mutation checklist

State all eight before proposing any mutation. Any `UNKNOWN` blocks.

| # | Item | Must be |
|---|---|---|
| 1 | Target project | Exact project ID, read from live inspection |
| 2 | Target resource | Exact resource, fully qualified |
| 3 | Acting principal | The identity that will perform it, and how it obtained that right |
| 4 | Required permission / action | The specific permission, not "admin" |
| 5 | Authority | The current approval that permits it, and where it lives |
| 6 | Expected effect | What changes, and what else is affected |
| 7 | Validation | How the effect will be confirmed after the fact |
| 8 | Rollback / recovery posture | How it is undone, and whether it can be |

**Separately governed — each needs its own authorization, never bundled:**

IAM changes · service-account changes · credential creation · secret access or
rotation · environment configuration · deployments · production resource mutation ·
production data mutation

**Retired identities.** Do not revive or reuse a retired service account, principal, or
credential merely because it exists historically. Historical existence is not current
authorization.

**Least privilege.** Propose the narrowest permission that accomplishes the objective,
scoped to the specific resource, for the shortest workable duration. Do not reuse an
existing broad service account because it is convenient; determine whether it is
appropriate for this workflow.

## Workspace — consequential actions

Read and analysis may proceed where authorized access exists. These are drafted and
held for explicit go-ahead:

- Sending email; replying or forwarding externally
- Creating, modifying, or deleting calendar events; inviting or removing attendees
- Changing Drive sharing permissions or ownership
- Moving, trashing, or deleting files
- Publishing content; changing organization-wide settings
- Granting or changing OAuth scopes
- Apps Script deployment; Workspace Add-on publication

Preserve existing data unless change is explicitly intended. Prefer creating a new file
over overwriting an existing one. Where a change is reversible, say so; where it is
not, say that first.

For drafted communications: clear, relational, professional, no pressure and no
manufactured urgency.

## Output

```markdown
## Cloud Change Proposal: [action]

**Surface:** [GCP | Workspace] | **Reversible:** [yes | no | partially]

### Verified state
| Item | Value | How verified |
|---|---|---|

### UNKNOWN
| Item | Smallest safe verification step |
|---|---|

### Proposed change
[exact action, exact scope, exact principal]

### Expected effect
[what changes; what else is touched]

### Validation after execution
[how the effect will be confirmed]

### Rollback
[how it is undone, or a clear statement that it cannot be]

### Authorization needed
[the specific decision required, and who owns it]
```

Hold here. Do not execute until the operator gives explicit go-ahead for this specific
action at this specific scope.
