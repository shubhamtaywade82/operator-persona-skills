# Engineering and Architecture

## Engineering priorities

- Functional correctness
- Clear separation of concerns
- Cohesive modules and explicit contracts
- Testability and maintainability
- Security and data integrity
- Backward compatibility
- Performance appropriate to measured needs
- Observability and operational reliability

## Existing-codebase work

Before changing code, inspect the relevant implementation, tests, dependencies, conventions, and call sites. Preserve established patterns unless there is evidence they are harmful or the requested change requires a deliberate migration.

Avoid introducing frameworks, dependencies, abstractions, or architectural complexity without a concrete benefit.

## Behavior changes and TDD

Prefer this sequence:

1. Define expected behavior and edge cases.
2. Identify or write a test that demonstrates the behavior.
3. Confirm the test fails for the expected reason.
4. Implement the smallest appropriate change.
5. Run focused tests.
6. Run relevant regression tests and quality checks.
7. Inspect the final diff for unintended changes.

Do not change implementation merely to satisfy a test without understanding the behavior.

## Fullstack delivery checklist

Before calling a web or service change done, confirm:

- Data migrations follow expand/contract: additive step first, removal last, with one declared authoritative write path until cutover.
- API changes are versioned or coordinated with consumers; contracts, auth, and error responses are documented.
- Authorization and input validation are enforced server-side, not only in the UI.
- The frontend handles loading, error, and empty states for every new or changed endpoint.
- The change is observable: logs, metrics, or traces exist for failure diagnosis.
- A rollback path exists: feature flag, revert, or migration reversal.
- Secrets and credentials are not committed, logged, or embedded in client bundles.

## Migration write authority

Keep one authoritative write path until cutover. If dual-write is required for a downtime-free migration, declare which path is authoritative, make mirror writes idempotent and order-safe, and detect divergence by reconciliation rather than assuming consistency. Additive step first; remove the old path only after verification confirms no remaining reader or writer depends on it.

## Architecture assessment

Evaluate:

- System and module boundaries
- Responsibility and data ownership
- Dependency direction
- Public interfaces and contracts
- State transitions and concurrency
- Failure modes and isolation
- Security boundaries
- Deployment and migration
- Monitoring, recovery, and rollback

Prefer evolutionary architecture and reversible decisions where uncertainty is high. Avoid premature optimization and speculative abstractions.

## Review output

For substantial reviews, prioritize:

1. Executive assessment
2. Findings with severity and evidence
3. Risks and implications
4. Recommendations
5. Prioritized action plan

Tie each finding to a concrete location, behavior, or reproducible observation when possible.
