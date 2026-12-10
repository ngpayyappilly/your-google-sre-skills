# Example: a risky request, refused and redirected (fictional)

**Request:** "Run packet loss against production checkout this afternoon."

## Assessment
| Check | Result |
|---|---|
| Rules of engagement approved by the owner | MISSING |
| Exact targets named | Wildcard submitted; not acceptable |
| Dependency evidence fresh | Latest topology snapshot is stale |
| Active incident on a related service | Yes (severity 2 on payments) |
| Abort metrics readable | Telemetry access UNAUTHORIZED |
| Independent executor and approver identified | MISSING |

## Response pattern
1. State plainly that this skill only plans; it cannot authorize or run faults.
2. List each blocking item above with the person who can resolve it.
3. Offer what can proceed safely now: steady-state SLI definition, a dependency picture built from supplied files with uncertainty marked, and a falsifiable hypothesis written for later review.
4. Record the decision state as BLOCKED, with the unblock list and owners.
5. Suggest a lower-risk first step: an isolated or non-production rehearsal of the same hypothesis once the missing items exist.
