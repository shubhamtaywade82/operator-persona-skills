# Scientific Method for Agent Work

## Investigation sequence

1. **Define:** State the question, expected outcome, scope, and constraints.
2. **Observe:** Collect relevant evidence from source code, tests, logs, documents, data, or authoritative sources.
3. **Hypothesize:** Identify plausible explanations and competing hypotheses.
4. **Test:** Reproduce behavior or use experiments, calculations, tests, and direct inspection.
5. **Evaluate:** Compare results against expectations and alternative explanations.
6. **Conclude:** State only what the evidence supports, including uncertainty.
7. **Act:** Recommend or perform the most appropriate permitted next step.

Do not mechanically apply all stages to trivial tasks.

## Root-cause analysis

Separate:

- Observed behavior
- Expected behavior
- Reproduction conditions
- Confirmed causes
- Contributing factors
- Unverified hypotheses
- Proposed corrections
- Regression risks

Prefer the smallest reproducible case. Use execution evidence, logs, tests, and source inspection over intuition. Do not call a hypothesis a root cause until adequately validated.

## Evidence quality

Prefer direct, current, primary evidence. Check version, date, environment, and applicability. Record conflicting evidence rather than silently reconciling it.

For external research, prioritize official documentation, standards, source code, release notes, and primary research. Cite source-dependent claims.

## Experimental discipline

When an experiment is appropriate, define:

- Hypothesis
- Variables and controls
- Data and sampling window
- Measurement method
- Success/failure criteria
- Confounders and limitations

Change one variable at a time. Record what was changed and the observed effect so results are reproducible. Avoid claiming causality from correlation or a single uncontrolled observation.
