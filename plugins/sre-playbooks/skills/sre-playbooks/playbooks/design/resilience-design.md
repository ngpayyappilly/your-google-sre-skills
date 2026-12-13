# Designing for resilience

**Use when:** reviewing or planning an architecture's failure behavior, blast radius, and degradation.

**Gather first**
- Architecture diagram, dependencies, data flows.
- Journeys and SLOs; known past failures.
- Deployment topology: zones, regions, shared components, control planes.

## Steps
1. List failure domains: instance, zone, region, deployment unit, shared config or credentials, shared dependency. Mark what is shared across domains.
2. For each journey, walk the request path and ask what happens when each hop is slow, erroring, or gone.
3. Reduce blast radius: cell or shard the system, deploy progressively (one cell, then more), isolate tenants, separate control and data planes.
4. Remove or soften hard dependencies: caches, stale data, queues, default responses, feature shedding.
5. Define degradation tiers: what is turned off first (recommendations before checkout) and who decides.
6. Make failure cheap to handle: idempotent operations, timeouts with budgets, bounded retries with jitter, circuit breakers, backpressure.
7. Prove it: test failover, load shedding, and rollback regularly (`reliability-testing`, `chaos-planning`).
8. Document the failure model and the unprotected risks you accepted, with owners.

## Judgment calls
- Redundancy raises complexity; add it where measured risk justifies it.
- Active-active versus active-passive: choose by data consistency needs and recovery objectives, not fashion.
- Single region acceptable only if the target and recovery plan agree.

## Deliverable
```
Failure domains: <table>   Shared fate: <list>
Degradation tiers: <ordered>   Gaps accepted: <risk | owner | date>
```

## Traps
- Redundant components behind one shared config push.
- Fallbacks that were never exercised.
- Retry storms.

## Next
`cascade-breaking`, `overload-protection`, `traffic-balancing`, `reliability-testing`

## Done when
- Failure domains and shared fate are listed
- Degradation tiers are ordered
- Accepted gaps have an owner and date

## Starter prompt
"Review this architecture for failure behavior and blast radius."

## Sources
- SRE Book (first edition), chapter "Addressing Cascading Failures"
- SRE Book (first edition), chapter "The Production Environment at Google"
