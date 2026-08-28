---
name: standup
description: Generate a standup update from recent activity. Use when preparing for daily standup, summarizing yesterday's commits and PRs, formatting work into yesterday/today/blockers, or structuring a few rough notes into a shareable update. Assembles from source control and from what you describe; no project tracker or chat connector is wired in, so ticket movement and thread context are named as gaps rather than assumed. Read-only — hands the update over rather than posting it.
argument-hint: "[yesterday | today | blockers]"
---

# Standup

Read-only assembly of a standup update. Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root).

## Posture

- **Read-only.** Inspect commits and PRs. Do not comment, transition anything, or
  change any state while gathering.
- **Never posts.** The update is produced for the operator to send. Posting to a
  channel is a consequential action held for explicit go-ahead.
- **Targeted retrieval.** Pull the specific window asked for — not a full history, not
  an entire channel. Retrieval is scoped to the operator's own activity.
- **No invented references.** Cite real PR numbers and branch names read from live
  output, or omit them. Never approximate an identifier, and never state a ticket ID or
  status that was not supplied by the operator.
- **Nothing protected leaks.** Secrets, credential values, protected environment
  values, and confidential client detail never enter a standup update.

## Input

**Option A — let it be assembled.** With GitHub reachable, pull recent commits and PRs
(opened, reviewed, merged) for the requested window, plus observed CI states. This is
the only automatic source configured for this plugin.

**Ticket movement is `UNAVAILABLE` by default.** No project tracker is configured for
MG's engineering workflow, so this skill does not pull, infer, or approximate ticket
state, sprint contents, or thread context. If the operator states a ticket moved,
record what they said and attribute it to them. If a tracker is configured later, it is
added to [CONNECTORS.md](../../CONNECTORS.md) first — not assumed here.

```
git log --author="$(git config user.email)" --since="yesterday" --oneline
gh pr list --author @me --state all --limit 20 --json number,title,state,updatedAt
```

**Option B — describe it.** "Worked on the auth migration, reviewed 3 PRs, blocked on
API rate limiting." It gets structured.

## Output

```markdown
## Standup — [date]

### Yesterday
- [completed item — real commit or PR reference, only if read from live output]

### Today
- [planned item]

### Blockers
- [blocker — what is needed and who owns the decision]
```

Keep it short. A standup is a coordination signal, not a report.

## Governance blockers

When a blocker is an authorization gap rather than a technical one, say so plainly —
"blocked on activation authority for X", "blocked on an incomplete authorization
package for Y" — and name who owns the decision. Use plain language; do not borrow
verdict names from `mg-pr-governance-reviewer`, whose vocabulary carries routing rules
this skill does not model. Governance blockers that read as technical blockers stay stuck.

## Tips

1. **Run it every morning** — build the habit, never scramble.
2. **Add nuance after** — the generated draft is a starting point.
3. **Ask for a format** — chat, email, or whatever your team's standup tool expects.
