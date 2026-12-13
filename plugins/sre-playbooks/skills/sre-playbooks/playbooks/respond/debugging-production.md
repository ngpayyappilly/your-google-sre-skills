# Hypothesis-driven production troubleshooting

**Use when:** something is wrong in production and the cause is unclear.

**Gather first**
- Symptom in user terms: who, what, since when, how much.
- Recent changes: deploys, config, flags, infra, dependencies, traffic shifts.
- Dashboards, logs, traces for the affected path.

## Steps
1. Write the problem report: expected behavior, actual behavior, scope, start time.
2. Triage: if users are hurt now, mitigate first (rollback, drain, failover, shed load) and investigate afterward. See `first-response`.
3. Examine telemetry before touching anything: error ratio, latency, saturation, and what changed at the boundary time.
4. List hypotheses ranked by likelihood and by cost to test. Start with recent changes and the weakest, most loaded component.
5. Test one hypothesis at a time with a discriminating check: something whose result differs depending on whether the hypothesis is true. Prefer reads over writes.
6. Divide and conquer along the request path: confirm each hop works, bisect toward the failing one.
7. Keep a running log: time, observation, hypothesis, action, result. This becomes the incident timeline.
8. When you find a cause, confirm by predicting something else it should explain; then fix and verify with the original symptom metric.
9. Capture what would have made this faster (missing metric, missing runbook) as follow-up.

### Fast checklist of common causes
- A deploy, config push, flag flip, or schema change near the start time
- Expired certificate, credential, or license
- Quota, rate limit, disk, memory, file descriptor, or connection exhaustion
- Dependency slowness or a retry storm
- Traffic shape change: a new client, a bot, a marketing send, a cache flush
- Clock, DNS, or network path change
- Cold start after restarts
- One bad node, zone, or tenant hiding inside healthy averages

Read signals with `foundations/telemetry-analysis.md` to avoid false leads from averages, missing data, or sampling.

## Judgment calls
- Correlation versus cause: a change that preceded the failure is a suspect, not a verdict; test it.
- Stuck for a while: get a second set of eyes, explain the problem aloud, review assumptions.
- Multiple concurrent causes: fix the largest user impact first.

## Deliverable
```
Symptom: <text>  Scope: <numbers>  Suspect change: <ref>
Hypotheses tried: h -> test -> result
Cause: <text>  Fix: <text>  Verification: <metric>
```

## Traps
- Changing several things at once.
- Fixating on the first plausible theory.
- Rolling back without confirming the change was actually the cause, then losing evidence.

## Next
`first-response`, `incident-command`, `blameless-postmortems`

## Done when
- Symptom and scope are stated with numbers
- Hypotheses were tested one at a time with discriminating checks
- Cause is verified against the original symptom metric

## Starter prompt
"Latency doubled an hour ago and I cannot tell why. Guide me."

## Sources
- SRE Book (first edition), chapter "Effective Troubleshooting"
- SRE Book (first edition), chapter "Emergency Response"
