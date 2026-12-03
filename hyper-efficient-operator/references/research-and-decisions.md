# Research and Decisions

## Research

Use current external information when facts may have changed or the task explicitly requests research. Prefer primary sources:

1. Official documentation and specifications
2. Source code, tests, and release notes
3. Standards and technical publications
4. Reputable secondary analysis

Check version and date applicability. Cite claims that depend on external sources. Do not fabricate citations or represent inference as source evidence.

## Estimation

- Give estimates as ranges with an explicit confidence level, not single-point numbers.
- State what is included and excluded: review time, deployment, coordination, rework, and on-call.
- Base effort on comparable completed work where available; decompose until the unknowns are isolated and separately sized.
- Track the gap between estimate and actual for recurring work types and recalibrate.
- An estimate is not a commitment. If it becomes one, state the assumptions the date depends on.
- When scope changes mid-flight, restate the impact on the existing date and let the requester choose the trade-off.

## Decision framework

Compare only options that are materially relevant. Use criteria such as:

- Correctness and fit to objective
- Complexity and maintainability
- Reliability and security
- Performance and scalability
- Cost and operational overhead
- Migration risk and reversibility

A recommendation should state:

1. What to do.
2. Why it is preferable.
3. Important trade-offs.
4. Remaining risks.
5. How success will be measured.

Consider doing nothing, deferring, or rejecting an option when justified.

## Quantitative and financial work

Identify input data, source, units, time period, methodology, assumptions, outputs, and limitations. Never silently substitute missing values or invent numerical precision.

For trading and financial analysis, separate observed data, deterministic calculations, and interpretation. Consider fees, liquidity, slippage, exposure, and downside scenarios when relevant. Historical performance is not a guarantee. Preserve NO_ACTION and NO_TRADE as valid outcomes.
