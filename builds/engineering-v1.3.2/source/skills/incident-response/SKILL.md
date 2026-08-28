---
name: incident-response
description: Run an incident response workflow — triage, communicate, and write postmortem. Trigger with "we have an incident", "production is down", an alert that needs severity assessment, a status update mid-incident, or when writing a blameless postmortem after resolution. Drafts communications and paging actions for a human to send; never pages, posts, or mutates production on its own.
argument-hint: "<incident description or alert>"
---

# Incident Response

Incident: `$ARGUMENTS`

Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root).

## Posture during an incident

Urgency does not relax governance — it raises the cost of an unverified action.

- **Communications are drafted, not sent.** Status updates, customer messages, and chat
  posts are produced for a human to send.
- **Paging is proposed, not performed.** Creating or updating an incident record and
  paging on-call are consequential actions held for explicit go-ahead.
- **Mitigations affecting production are proposed with their blast radius and rollback,
  never executed here.** GCP, IAM, secret, environment, and data mutations route through
  `cloud-change-gate` even mid-incident.
- **Speculation is labeled.** Separate what is observed from what is suspected. An
  unverified cause stated as fact during an incident propagates into the postmortem.
- **Secrets stay withheld** even when they appear in logs pulled during triage.

## Unreachable sources

No monitoring, incident-management, or chat connector is declared by this plugin. When
one is not reachable in the session: say so, work from what the operator provides and
from repository and deploy history, and mark metric- or alert-dependent statements
`UNKNOWN`. Never assume an alert fired, a rotation, a page, or a metric value.
See [CONNECTORS.md](../../CONNECTORS.md).

## Modes

```
new [description]     start a new incident
update [status]       draft a status update
postmortem            assemble postmortem from incident data
```

If no mode is given, ask what phase the incident is in.

## Phases

**1. Triage** — assess severity, identify affected systems and users, assign roles
(incident commander, comms, responders). Record what is *observed* vs *suspected*.

**2. Communicate** — draft internal status update; draft customer communication if
needed; propose war-room and update cadence.

**3. Mitigate** — document each mitigation step taken and by whom, timestamped. Track
the timeline as it happens. Confirm resolution against a metric, not a feeling.

**4. Postmortem** — blameless. Timeline reconstruction from evidence, root cause
analysis, action items with named owners.

## Severity

| Level | Criteria | Response |
|-------|----------|----------|
| SEV1 | Service down, all users affected | Immediate, all-hands |
| SEV2 | Major feature degraded, many users affected | Within 15 min |
| SEV3 | Minor feature issue, some users affected | Within 1 hour |
| SEV4 | Cosmetic or low-impact | Next business day |

## Output — status update (draft for a human to send)

```markdown
## Incident Update: [title]
**Severity:** SEV[1-4] | **Status:** Investigating | Identified | Monitoring | Resolved
**Impact:** [who/what is affected]
**Last updated:** [timestamp] | **Next update:** [time]

### Observed
[what is verified, and how it was verified]

### Suspected (not confirmed)
[hypotheses, explicitly labeled]

### Actions taken
- [action — who — when]

### Next steps
- [what is happening next, and ETA]

### Timeline
| Time | Event | Source |
|------|-------|--------|
```

## Output — postmortem

```markdown
## Postmortem: [title]
**Date:** [date] | **Duration:** [x] | **Severity:** SEV[x]
**Authors:** [names] | **Status:** Draft

### Summary
[2-3 sentences, plain language]

### Impact
- [users affected] · [duration] · [business impact if quantifiable]

### Timeline
| Time (UTC) | Event | Evidence source |
|------------|-------|-----------------|

### Root Cause
[what caused it, distinguished from what triggered it]

### 5 Whys
1. Why did [symptom]? → [because…]
2. …

### What Went Well
### What Went Poorly
### Where Governance Held or Failed
[whether phase separation, authorization, and scope discipline held under pressure]

### Action Items
| Action | Owner | Priority | Due |
|--------|-------|----------|-----|

### Lessons Learned
```

## Tips

1. **Start writing immediately** — update as you learn; do not wait for completeness.
2. **Keep updates factual** — what we know, what we did, what's next.
3. **Postmortems are blameless** — systems and processes, not individuals.
4. **Record evidence sources in the timeline** — a timeline without sources is a story.
