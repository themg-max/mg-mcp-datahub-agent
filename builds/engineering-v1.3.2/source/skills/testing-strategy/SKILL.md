---
name: testing-strategy
description: Design test strategies and test plans. Trigger with "how should we test", "test strategy for", "what tests do we need", "test plan", "where are our coverage gaps", or when the user needs help with testing approaches, coverage, or test architecture. Produces a plan with example cases, not authored test files. Resolves real test commands from the repository rather than assuming them.
---

# Testing Strategy

Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root).

**A passing test is evidence, not authorization.** Green tests do not authorize merge,
deployment, or production activation.

## Resolve, never assume

Test commands, framework, runner, coverage tooling, and CI check names come from the
repository's own configuration — manifest, lockfile, CI workflow, contributor docs.
Never invent a test command or a check name. If they cannot be read, mark `UNKNOWN` and
name the file that would resolve it.

Do not add a test framework or dependency because one is missing. Determine the owning
package, manifest, lockfile, and existing dependency state; report that finding.

## Pyramid

```
        E2E            few, slow, high confidence
   Integration         some, medium speed
    Unit tests         many, fast, focused
```

## By component type

- **API endpoints** — unit tests for business logic, integration tests for the HTTP
  layer, contract tests for consumers
- **Data pipelines** — input validation, transformation correctness, idempotency,
  replay safety
- **Frontend** — component tests, interaction tests, visual regression, accessibility
- **Infrastructure** — smoke tests, load tests, failure-injection where safe
- **Governed workflows** — that the authorization gate actually blocks, that scope
  limits are enforced, that a missing proof artifact fails rather than passes silently

## What to cover

Focus on business-critical paths, error handling, edge cases, **security and
authorization boundaries**, and data integrity. A test that only proves the happy path
proves little.

Skip trivial getters and setters, framework code, and one-off scripts.

## Test data

Never use real credentials, real secrets, or production personal data in tests or
fixtures. Fixtures containing protected values are a finding, not a convenience.

## Write posture

Writing a test plan, and reading test files and **existing** CI results, proceed
normally. **Executing the repository's test, lint, or build commands runs
project-controlled code and is HELD** — present the command under
`**Human action required:**` and run only on explicit go-ahead. Inside a validly
authorized OL3 lane or worker attempt covering this exact scope, that authorization
governs instead and no fresh per-command gate applies. See
[GOVERNANCE.md §5](../../GOVERNANCE.md) for the canonical read/execute line and the
Claude / Cowork execution boundary.

## Output

A test plan with: what to test, test type per area, coverage targets with reasoning,
the **actual** commands resolved from the repository, example test cases, identified
gaps in existing coverage, and what remains `UNKNOWN`.
