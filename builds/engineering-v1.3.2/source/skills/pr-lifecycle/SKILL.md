---
name: pr-lifecycle
description: Branch, commit, and pull-request MECHANICS for The Miliare Group — exact-path Git index staging, pre-PR verification, capturing the real PR number, and assembling PR evidence for handoff. Use when preparing a branch or commit, opening or updating a PR, or gathering what a reviewer needs. Produces no governance verdict and no merge decision for MG Guide / AI Rolodex PRs — those belong to mg-pr-governance-reviewer, which this skill hands off to.
argument-hint: "[PR number, branch, or description of the change]"
---

# PR Lifecycle (mechanics)

Handles: `$ARGUMENTS`

Governed branch → commit → PR → evidence handoff.
Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root).

## Scope boundary — read first

The default repository is inside `mg-pr-governance-reviewer`'s scope, so **deference is
the normal case**. That skill owns triage, classification, required-check policy,
lane-control scope, evidence freshness, verdict precedence, and the reviewer
disposition schema.

This skill owns the **mechanics only**: ground truth, Git index staging hygiene, pre-PR
verification, capturing PR identity, and assembling evidence into a handoff.

**Do not restate that skill's rules here.** Do not hardcode required check names, judge
whether a skipped check is acceptable, name verdicts, or template a disposition. Report
CI observations as observations and hand them over.

`code-review` supplies the engineering-quality read.

## Write posture

Everything that mutates is drafted and held for explicit go-ahead: branch creation,
Git index staging, commit, push, PR creation, PR edit, comment, review submission,
merge — and
**running the repository's build, test, or lint commands**, which executes repository
code. Read-only inspection runs freely.

**Exception:** inside a validly authorized OL3 lane or worker attempt, repository-local
execution already covered by that authorization proceeds under lane authority without a
fresh per-command gate — see the Claude / Cowork execution boundary in
[GOVERNANCE.md §5](../../GOVERNANCE.md). Branch, commit, push, PR, and merge are not
repository-local execution and stay held regardless.

Every non-read-only command block below carries `**Human action required:**`, except
where such an authorization already reaches it.

## Step 0 — Ground truth (read-only, always first)

```
git rev-parse --show-toplevel
git branch --show-current
git rev-parse HEAD
git status --porcelain
gh repo view --json nameWithOwner,defaultBranchRef
```

State: repository · branch · head SHA · worktree · working-tree cleanliness · default
branch. Default repository is `themg-max/A.I-Rolodex---Context` **only when none is
named**; branch, worktree, and revision are never assumed. Anything unread is `UNKNOWN`.

Confirm before proceeding: allowed paths · blocked paths · current lane · applicable
AGENTS or instruction files · the plan or authorization permitting the change · which
of the repository's test/lint/build commands must be executed and who authorizes running
them. Missing any of these is a stop condition.

Never mutate `main` when repository governance prohibits it.

## Step 1 — Branch

Confirm the target branch, or create one. Never mutate `main` when repository
governance prohibits it, and never reuse an unrelated branch.

**Human action required:** confirm the branch name and base, then run:

```
git switch -c <branch> <base>
```

## Step 2 — Git index staging

Stage **exact paths only**. `git add .`, `git add -A`, and `git commit -a` are
prohibited — they capture unrelated work and silently broaden scope.

**Human action required:** confirm the path list matches authorized scope, then run:

```
git add <exact path> [<exact path> ...]
```

Then verify read-only:

```
git diff --cached --stat
git diff --cached --name-only
```

A staged path outside allowed scope is a stop, not a judgment call.

## Step 3 — Commit and pre-PR verification

**Read-only — run freely** (GOVERNANCE.md §5 FREE list):

- `git diff --check` — whitespace and conflict-marker damage
- `git diff --cached --name-only` — confirm only intended changes exist
- `gh pr checks` / `gh run view` — read **existing** CI results
- Confirm the branch is pushed and the remote head matches local head

**HELD — executing the repository's test, lint, or build commands** runs
project-controlled code (§5 HELD list). Resolve the actual commands from this
repository's own configuration — never invent one — present them under
`**Human action required:**`, and run only on explicit go-ahead.

If this work is already inside a validly authorized OL3 lane or worker attempt covering
this exact scope, that authorization governs and no fresh per-command gate applies — see
the Claude / Cowork execution boundary in [GOVERNANCE.md §5](../../GOVERNANCE.md). A
command reaching beyond the named scope is a STOP.

If a command is blocked, denied, or held, do not achieve the same effect through an
alternate command, runner, or API — see "A held boundary is semantic" in
[GOVERNANCE.md §5](../../GOVERNANCE.md).

Do not open a PR while any check is failing or `UNKNOWN`.

**Human action required:** commit the staged set, with a message describing the actual
change and its lane or authorization:

```
git commit -m "<message>"
```

**Human action required:** push the branch:

```
git push -u origin <branch>
```

## Step 4 — Create the PR and capture its identity

**Human action required:** creating a PR is consequential. Confirm base, head, title,
and body first:

```
gh pr create --repo <owner/repo> --base <base> --head <branch> --title "<title>" --body "<body>"
```

On creation, immediately capture the **actual** PR number and URL from the command
output. Never infer a PR number, and never treat "the latest PR" as the intended PR.

```
gh pr view <N> --repo <owner/repo> --json number,url,title,headRefName,headRefOid,baseRefName,state,files
```

Record: PR number · URL · head ref · head SHA · base ref · changed paths.

## Step 5 — Assemble evidence (observations, not judgments)

| Item | How | Report as |
|---|---|---|
| Exact head | `headRefName` + `headRefOid` | fact |
| Base | `baseRefName` | fact |
| Changed scope | `files` | fact, plus whether it matches the authorized path list |
| CI | `gh pr checks <N> --repo <owner/repo>` | **raw observed states per check on the head SHA** — do not classify them as pass or gap |
| Reviewer feedback | every thread, verbatim status | fact |
| Proof artifacts | present / absent, with path | fact |
| `git diff --check` | result | fact |

Whether a pending, skipped, or missing check is acceptable is a policy question owned
by `mg-pr-governance-reviewer`, which applies conditional exemptions this skill does not
model. Do not answer it here.

## Step 6 — Handoff

```markdown
## PR Evidence Handoff — PR #[N]

**Repository:** [owner/repo]  **Head:** [ref @ SHA]  **Base:** [ref]
**Changed paths:** [list]  **Within authorized scope:** [yes | no | UNKNOWN]
**CI checks observed on head SHA:** [check → state, verbatim]
**git diff --check:** [result]
**Reviewer threads:** [thread → current status]
**Proof artifacts present:** [path → present | absent]
**Engineering read:** [from `code-review`, or not run]
**UNKNOWN:** [item → smallest safe verification step]

**Verdict and merge readiness:** not determined here — route to
`mg-pr-governance-reviewer` for disposition in its own schema.
```

For a repository genuinely outside that skill's scope, an ordinary engineering
merge-readiness opinion may be given, labelled explicitly as an engineering opinion and
not a governance verdict.

Merge is a consequential action: propose it, do not perform it.

## Step 7 — After merge

A merged implementation does **not** authorize deployment or activation. Announce the
phase boundary and route activation through its own gate (`deploy-checklist`,
`cloud-change-gate`, or OL3 closeout as applicable).
