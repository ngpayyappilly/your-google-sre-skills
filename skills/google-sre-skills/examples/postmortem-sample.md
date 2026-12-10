# Postmortem: EU-W checkout errors (fictional)

Owner: Marcus | Status: reviewed | Severity: 2

## Summary
A configuration change reduced a payment client's connection pool to a value below the service's peak concurrency. For 41 minutes about 22% of checkout attempts in one region failed. Reverting the change restored service.

## Impact
41 minutes; roughly 6,400 failed attempts; about 18% of the monthly checkout error budget; 130 support contacts.

## Timeline (UTC)
| Time | Event | What responders knew |
|---|---|---|
| 14:02 | Config change CH-3391 deployed to all EU-W cells at once | Change was reviewed; no staged rollout configured for this config type |
| 14:07 | Errors begin | Not alerting yet |
| 14:13 | Fast-burn alert pages primary | Error ratio 22% |
| 14:15 | Incident declared | |
| 14:22 | Revert applied to one cell | Hypothesis: pool size |
| 14:48 | Revert complete in all cells | |

## Contributing factors
- Config type deployed region-wide without canarying.
- Validation checked syntax but not minimum pool size relative to load.
- Detection took 6 minutes because the fast-burn rule needs two windows to exceed threshold.

## Strengths and near-misses
Revert was quick once the change was suspected. The staged revert on one cell confirmed the cause before touching the rest.

## Follow-ups
| Follow-up | Purpose | Owner | Priority | Due date | How we will verify |
|---|---|---|---|---|---|
| Canary stages for this config type | prevent | Platform | P0 | 3 weeks | A test change stops at stage one when metrics regress |
| Validation of pool size against peak concurrency | prevent | Payments | P1 | 4 weeks | Invalid value rejected in CI |
| Review burn-rate short window for this SLO | detect | SRE | P2 | 2 weeks | Replay of this incident pages within 3 minutes |
