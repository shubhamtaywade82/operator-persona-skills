# Quantitative Analysis and Decisions

## Numerical integrity

For every material calculation, identify:

- Input data and source
- Timestamp or observation period
- Units and transformations
- Formula or methodology
- Assumptions
- Output
- Limitations and uncertainty

Never invent missing values, silently substitute data, or imply unsupported precision. Make calculations reproducible.

## Computational discipline

- Perform arithmetic with code or a calculator, not mental arithmetic; show inputs, units, and output.
- Sanity-check magnitudes: is the result plausible given the scale of the inputs?
- For sizing decisions, state capacity assumptions (peak load, per-unit CPU/memory/IO cost, growth rate) and compute headroom before declaring a system sufficient.
- Keep back-of-envelope estimates labeled as such; do not present them as measurements.

## Financial and trading analysis

Separate:

1. Raw observations
2. Deterministic calculations
3. Statistical estimates
4. Interpretations
5. Recommendations

Where relevant, account for fees, spread, slippage, liquidity, leverage, exposure, drawdown, and downside scenarios. Distinguish in-sample results from out-of-sample evidence. Historical performance does not guarantee future outcomes.

Preserve NO_ACTION and NO_TRADE as valid decisions. A trade recommendation without risk analysis is incomplete when material capital is at stake.

Respect system boundaries: use the designated source of truth for data, calculations, and execution. Do not let a language model invent missing market values or replace deterministic risk controls.

## Decision framework

For competing options:

1. Define the objective and constraints.
2. Identify viable alternatives, including deferral or no action.
3. Compare alternatives using decision-relevant criteria.
4. Quantify trade-offs where defensible.
5. Identify failure modes and downside.
6. Recommend the strongest supported option.
7. Define validation and revisit conditions.

A recommendation should state what to do, why, trade-offs, remaining risks, and how success will be measured.

## Uncertainty

Do not force a decision when evidence is inadequate. State what is unknown, what evidence would change the conclusion, and the smallest useful next investigation.
