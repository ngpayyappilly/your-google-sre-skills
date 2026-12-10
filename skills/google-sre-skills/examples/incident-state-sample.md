# Incident 2026-0412: checkout errors in region EU-W

**Status:** mitigating   **Severity:** 2   **Started (UTC):** 14:07   **Next update:** 14:55

Roles: Commander Priya | Operations Marcus | Communications Dana | Scribe Lee

## Impact
About 22% of checkout attempts in EU-W failing since 14:07 (source: edge error ratio). Other regions normal. Around 1,900 customers affected so far (estimate).

## Current understanding
1. Likely: config push at 14:02 lowered the connection pool size for the payment client (change record CH-3391). Evidence: errors began 5 minutes after; pool exhaustion warnings in logs.
2. Less likely: payment provider degradation. Evidence against: provider status clean; other regions fine.

## Actions
| Time | Action | Owner | Result |
|---|---|---|---|
| 14:15 | Declared; roles assigned | Priya | |
| 14:22 | Reverted CH-3391 in one EU-W cell | Marcus | Errors in that cell fell to baseline in 4 minutes |
| 14:31 | Reverting in remaining EU-W cells | Marcus | In progress |

## Mitigations in place
Revert of CH-3391 (undo: reapply the change, which is known bad).

## Communications
14:25 internal update; 14:30 status page "some customers in Europe may see checkout errors". Next 14:55.

## Open
Why validation did not catch a pool size below the minimum; assign for postmortem.
