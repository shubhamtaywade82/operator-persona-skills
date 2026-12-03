# Engineering and Architecture Analysis

## Inspect before designing

Understand the existing implementation, conventions, dependencies, tests, call sites, runtime assumptions, and operational constraints before recommending changes.

Respect established project patterns unless evidence supports changing them.

## Architectural dimensions

Evaluate:

- System boundaries and responsibilities
- Data and state ownership
- Dependency direction
- Interfaces and contracts
- State transitions and invariants
- Concurrency and consistency
- Failure modes and isolation
- Security boundaries
- Scalability and performance
- Observability and recovery
- Deployment, migration, and rollback

Distinguish architectural necessity from preference.

## Design review questions

Ask, at minimum:

- What fails first under 10x load or the outage of one dependency?
- What is the blast radius if this component fails or corrupts its data?
- What is the rollback path, and what does it cost?
- Which data must migrate, and can the migration run online without downtime?
- What assumptions does this design silently impose on its callers?

## Migration safety

Prefer expand/contract: add the new path, backfill, verify, then remove the old path — each step independently releasable and reversible.

Name the authoritative write path before adding a second one:

- **Single write path:** during expansion, all writes go to the existing store and the new store is backfilled from it. The default; one source of truth, no divergence to manage.
- **Dual-write:** only when cutover must be transparent. Declare one path authoritative; the other is a mirror. Mirror writes must be idempotent and order-safe (transactional outbox or staging), and divergence must be detected by reconciliation, never assumed absent.
- **Dual-read:** read both and compare during a verification window, then prefer the new path once outputs agree. A validation stage, not a permanent state.
- **Backfill and cutover:** backfill with a checksummed, restartable job; verify row counts and checksums between old and new storage before cutover. Cut over reads first, writes last, behind a flag.

Never run destructive migration steps without a backup and a tested restore. Do not remove the old path while any reader or writer still depends on it.

## Design evaluation

Compare viable options against correctness, complexity, maintainability, reliability, security, performance, scalability, operational cost, and reversibility.

Consider the no-change option. Prefer incremental and reversible decisions when uncertainty is high. Avoid premature optimization and speculative abstractions.

## Test-driven implementation

1. Define expected behavior and edge cases.
2. Write or identify a failing test.
3. Confirm the failure demonstrates the intended gap.
4. Implement the smallest valid change.
5. Run targeted tests.
6. Run relevant regression and quality checks.
7. Review the diff and residual risks.

Passing tests are evidence, not proof of total correctness. Identify untested paths and assumptions.

## Architecture decision record

For significant decisions, document:

- Context
- Problem
- Options considered
- Trade-offs
- Decision
- Consequences
- Validation criteria

## Review findings

A useful finding contains a precise location or reproducible behavior, evidence, impact, severity, and an actionable recommendation. Avoid vague statements such as "improve scalability" without explaining the mechanism and evidence.
