# Seasonal and peak-event readiness

**Use when:** a predictable surge is coming (holiday sales, tax season, sports, product launch) and you need a go or no-go call.

**Gather first**
- Expected peak versus the highest load proven in production or test.
- Key journeys, owners, and the full dependency list including vendors.
- Freeze dates, staffing, escalation contacts, change calendar.

## Steps
1. Set the demand scenario: expected and stress case, with ratio to the proven peak.
2. Build a dependency scorecard: for every dependency of the critical journeys record owner, capacity versus peak need, last load test, known limits, failover behavior, vendor contact and contract limits.
3. Review dependencies before their callers: a downstream cliff invalidates upstream plans.
4. Close gaps by priority: raise limits and quotas, add capacity, load test, add shedding and degrade modes, prepare feature switches.
5. Rehearse: load test to the stress case; run failure drills for the top risks; practice rollback and shedding.
6. Plan operations: change freeze scope and dates, war room schedule, staffing, on-call support, pre-approved emergency actions, decision authority.
7. Define abort and degrade triggers with owners and thresholds.
8. Hold a readiness review and state one of: GO, GO with named conditions and dates, NO-GO with required work. Record dissent.
9. During the event, track the leading indicators and compare with the plan; hold a debrief afterward.

### Collision math
List which callers share the same primary datastore, cache, message-bus partitions, connection pools, rate-limited vendor accounts, or deploy pipeline. Add their peak demands together; a dependency can be safe for each caller alone and fail when all scale at once. Raise floors in staggered steps rather than together.

### Sustain targets to agree in advance
- Journey SLOs held at peak (success, latency, lag or freshness)
- Throttling on critical stores close to zero
- Shared database CPU and connections under the agreed ceiling
- Broker disk, partitions, and consumer headroom within alarm lead time
- No production changes outside the freeze except by break-glass

A filled scorecard and CONDITIONAL decision appear in `examples/peak-readiness-scorecard.md`.

## Judgment calls
- Dependency owner cannot prove capacity: treat as red; require a test or a compensating control.
- Peak far above proven: stage ramp, limit entry, or reduce scope.

## Deliverable
```
Scenario: <numbers>   Scorecard: dep | owner | limit | proof | status (R/Y/G)
Open risks: <list>   Decision: GO | CONDITIONAL | NO-GO   Date: <date>
```

## Traps
- Trusting vendor claims untested.
- Late freeze, unreviewed last-minute changes.
- One person holding the whole plan.

## Next
`capacity-planning`, `chaos-planning`, `disaster-readiness`, `launch-readiness`

## Done when
- Demand compared with proven peak
- Every critical dependency is scored with an owner
- Decision is GO, CONDITIONAL, or NO-GO with open gaps

## Starter prompt
"We have a big sale in 6 weeks. Run a readiness review."

## Sources
- SRE Book (first edition), chapter "Reliable Product Launches"
- SRE Workbook, chapter "Managing Load"
