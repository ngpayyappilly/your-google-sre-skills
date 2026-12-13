# Canary rollouts

**Use when:** introducing a change to a live system gradually and deciding automatically whether to continue.

**Gather first**
- Metrics that reflect user impact and are quick to move (SLI proxies).
- Traffic shape and the smallest slice that gives a signal.
- Rollback mechanism and time to execute.

## Steps
1. Define stages: for example one instance, a small percent, a zone, a region, global. Set minimum bake time per stage based on how quickly problems appear and how much traffic is needed for significance.
2. Choose canary metrics: error ratio, latency percentiles, saturation, key business indicators, and crash or restart counts. Compare the canary with a control group running the old version at the same time.
3. Define pass and fail thresholds in advance. Use a statistical margin appropriate for low traffic; prefer a conservative fail and a human review for ambiguous results.
4. Automate promotion and abort: fail fast on clear regressions, hold on ambiguity, notify owners.
5. Make aborts safe: automatic rollback or traffic shift, with state and data compatibility handled.
6. Cover the blind spots: rare code paths, per-tenant behavior, background jobs, and slow-burn issues like memory leaks require longer bake or targeted tests.
7. Avoid overlapping rollouts that confound the signal; serialize or tag them.
8. Record outcomes and tune stages and thresholds from experience.

## Judgment calls
- Low traffic service: use synthetic load and longer bake.
- Stateful or migration change: canary the compatibility step separately from the behavior change.
- Emergency fix: shorten stages but keep a canary; the cost of skipping it is the next incident.

## Deliverable
```
Stages: <list + bake>   Metrics + thresholds: <table>
Control group: <how>   Abort action: <what>   Owner on call: <name>
```

## Traps
- Comparing the canary to a stale baseline instead of a concurrent control.
- Canary traffic too small to detect anything.
- Promoting on a timer without checking metrics.

## Next
`release-pipeline`, `config-safety`, `burn-rate-alerts`

## Done when
- Stages and bake times are justified
- A concurrent control group and thresholds exist
- Abort is automatic or has an owner

## Starter prompt
"Design a canary process for our API fleet."

## Sources
- SRE Workbook, chapter "Canarying Releases"
- SRE Book (first edition), chapter "Release Engineering"
