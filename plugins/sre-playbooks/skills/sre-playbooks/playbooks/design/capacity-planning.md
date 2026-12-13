# Capacity planning

**Use when:** forecasting demand, sizing for failure domains, or planning hardware, quota, or accelerator fleets.

**Gather first**
- Historical demand by journey and component; growth rate; seasonality.
- Per-unit capacity from load tests, with the limiting resource.
- Lead times for procurement, quota approval, and rollouts.
- Redundancy policy: how many failure domains can be lost.

## Steps
1. Forecast demand as a range, using organic growth plus known events (launches, campaigns). Keep a separate line for step changes.
2. Convert demand to resource need using measured capacity per unit and the resource that binds first (CPU, memory, I/O, connections, GPU memory, licenses).
3. Add headroom: failure domains (N+1 or N+2 at the domain level), maintenance, traffic spikes, and model error.
4. Check non-obvious limits: quotas, IP ranges, database connections, per-account rate limits, network egress, vendor contracts.
5. Compare with current capacity and lead times; schedule procurement or scaling in time, with decision dates.
6. Validate with load tests and canary growth; track forecast versus actual and learn from error.
7. Plan cost: right-size, use autoscaling where demand is bursty, commit where stable; avoid savings that remove failure headroom.
8. For accelerator or scarce fleets: plan utilization, queueing, and priority tiers, and keep a reserve for serving.

A worked sizing with failure-domain headroom and a hidden-limit catch is in `examples/capacity-sizing.md`.

## Judgment calls
- Organic growth plus a launch: model launch separately with wide bounds; pre-provision and release after proof.
- Autoscaling reliant on a dependency that cannot scale: capacity is bounded by that dependency.

## Deliverable
```
Demand low/exp/high: <n>   Need per unit: <x>   Headroom rules: <list>
Gap: <n> by <date>   Lead time: <t>   Decision date: <date>
Forecast error last quarter: <%>
```

## Traps
- Planning for average, failing at peak.
- Ignoring regional loss.
- Treating autoscaler as a plan for sudden spikes.

## Next
`peak-season-readiness`, `overload-protection`, `availability-arithmetic`

## Done when
- Demand is a range with sources
- Binding resource and hidden limits are named
- A decision date accounts for lead time

## Starter prompt
"Plan capacity for the next 12 months given 8% monthly growth and a launch."

## Sources
- SRE Book (first edition), chapter "Software Engineering in SRE"
- SRE Workbook, chapter "Managing Load"
