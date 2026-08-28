---
name: documentation
description: Write and maintain technical documentation. Trigger with "write docs for", "document this", "create a README", "write a runbook", "onboarding guide", or when the user needs help with any form of technical writing — API docs, architecture docs, or operational runbooks. Documents verified behavior, never assumed behavior, and never reproduces secrets.
---

# Technical Documentation

Authority model: [GOVERNANCE.md](../../GOVERNANCE.md) (plugin root).

Documentation is a durable artifact. What it asserts becomes what people rely on, so it
carries the same evidence standard as a review.

## Rules

- **Document verified behavior.** Read the code, config, or output before describing
  it. Never document what a name or a prior doc implies. Anything unverified is marked
  as such rather than smoothed over.
- **Never reproduce secrets.** No keys, tokens, credential payloads, secret values, or
  protected environment values — refer to them by name and say where they are stored.
  Example values in docs are obviously fake.
- **Never invent commands, endpoints, fields, env vars, or version numbers.** Resolve
  them from the source. A wrong command in a runbook fails during an incident.
- **Show authority and scope** for anything operational: who may run this, what
  authorizes it, what it changes, how it is undone.
- **Link, don't duplicate.** Duplicated content drifts; the copy becomes wrong first.
- **Date and version what changes.** Record the revision the doc was written against.

## Document types

**README** — what this is and why it exists · quick start to first success · configuration
and usage · how to contribute.

**API documentation** — endpoint reference with real request/response examples ·
authentication · error codes · rate limits and pagination · SDK usage examples.

**Runbook** — when to use it · prerequisites and access needed · **what authorizes
running it** · step-by-step procedure with exact commands · verification after each
consequential step · rollback steps · escalation path.

**Architecture doc** — context and goals · high-level design with diagrams · key
decisions and trade-offs · data flow and integration points · trust and permission
boundaries.

**Onboarding guide** — environment setup · key systems and how they connect · the
governance model and where authority lives · common tasks with walkthroughs · who to ask
for what.

**Proof / closeout artifact** — repository · branch or worktree · revision or PR · files
affected · commands or actions performed · results of any test/lint/build execution ·
observed CI state · reviewer
disposition · remaining blockers · durable proof location · next governed action.

## Write posture

Creating a new document proceeds normally. **Overwriting or materially rewriting an
existing document is consequential** — show the change and hold for explicit go-ahead.
Publishing, sharing, or changing permissions on a document is consequential in every
case. See [GOVERNANCE.md §5](../../GOVERNANCE.md).

## Principles

1. **Write for the reader** — who is reading this, and what do they need to do?
2. **Lead with the useful part** — do not bury it under context.
3. **Show, don't tell** — real commands, real examples, real output.
4. **Keep it current** — an outdated runbook is worse than none.
