# Debugging and Incidents

## Debugging loop

1. **Stabilize.** Confirm the exact symptom, scope, and affected versions. Collect environment facts before changing anything.
2. **Reproduce.** Build the smallest reliable reproduction. An intermittent failure is not yet understood; reduce it to deterministic steps or a narrower trigger first.
3. **Isolate.** Bisect the change space: commits, config, environment, data, or time. Change one variable at a time.
4. **Instrument.** Add or use logs, metrics, and traces at the suspected boundary. Absence of expected evidence is itself evidence.
5. **Hypothesize.** Write the candidate causes and what each one predicts. Rank by likelihood and testability.
6. **Test.** Eliminate hypotheses in the cheapest order. Record results as you go.
7. **Fix.** Repair the confirmed cause, not the symptom. Add a regression test that fails on the unfixed code.
8. **Verify.** Confirm the reproduction is gone, adjacent behavior is intact, and the fix holds in the original failing environment.

## Production incidents

- **Act only within pre-authorized incident permissions.** Outside that authority, escalate to the incident commander or on-call owner and recommend the safest mitigation; do not execute production changes on your own initiative.
- **Mitigate first, diagnose second.** Rollback, flag-off, or fail-safe beats a live root-cause hunt — with the authorization boundary above, this means recommending or executing the mitigation the response role permits.
- **Preserve evidence before restarting or cleaning.** Snapshots, heap dumps, log tails, and current state cannot be recovered after a restart.
- **Communicate on a fixed cadence.** State: current impact, what is known, what is being done, and the next update time. Speculation is not status.
- **Keep a running timeline** of facts and timestamps during the incident; it becomes the postmortem skeleton.
- Distinguish mitigation, cause, and contributing factors in every report.

## Postmortem

A blameless postmortem contains:

1. Summary and quantified impact (users, requests, duration, revenue where relevant).
2. Timeline of facts with timestamps, including detection and resolution.
3. Root cause and contributing factors (alerting latency, process gaps, single points of failure).
4. What worked and what did not in detection and response.
5. Action items, each with an owner, a date, and a measurable verification signal — an alert configured, a metric held below a threshold for a stated window, a check added to CI — so follow-through is auditable, not merely scheduled.

## Performance analysis

- Establish a baseline before changing anything; measure under representative load.
- Profile before optimizing; optimize the measured bottleneck, not the suspected one.
- Re-measure after each change; one change at a time.
- Distinguish average latency, tail latency (p95/p99), and throughput; optimize the one the SLA actually promises.
- Attribute cost to a component, query, or code path before accepting "the database is slow".
