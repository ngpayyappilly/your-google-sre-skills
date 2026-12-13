# Load balancing and traffic management

**Use when:** designing or debugging how requests get distributed, health checked, drained, and retried.

**Gather first**
- Request path from client to backend; protocols; connection patterns.
- Backend capacity per unit, failure rates, deployment shape.
- Current balancing policy and health check definition.

## Steps
1. Layer the approach: global (DNS, anycast, global proxies) to pick a location; regional or datacenter balancing to pick a backend.
2. Define health precisely: a check that exercises real dependencies lightly, separate "alive", "ready", and "healthy enough" states, and a policy for flapping.
3. Choose a balancing policy matched to workload: round robin is simple but ignores load; least-loaded or weighted policies use feedback; consistent hashing helps caches and stateful affinity.
4. Spread load by capacity, not by count; use subsetting to limit connections per client when fleets are large.
5. Plan drains and slow starts: remove backends gracefully before maintenance and ramp new ones up.
6. Retry safely: only idempotent calls, with exponential backoff and jitter, and a per-client or per-service retry budget so retries cannot exceed a small fraction of traffic.
7. Protect with timeouts shorter than the caller's deadline, and propagate deadlines downstream.
8. Test failover of a location and verify spare capacity absorbs the displaced traffic.

## Judgment calls
- Uneven load despite equal weights: look for hot keys, large requests, or slow instances; prefer outlier ejection.
- Health checks cause load or false failovers: simplify and add hysteresis.

## Deliverable
```
Layers + policy: <table>   Health model: <alive/ready/healthy>
Retry budget: <x%>   Drain/slow-start: <procedure>   Failover test date: <date>
```

## Traps
- Retries multiplying across layers.
- Health checks that mark everything down during a shared dependency blip.
- Capacity planned for average rather than failover.

## Next
`overload-protection`, `cascade-breaking`, `capacity-planning`

## Done when
- Health definition separates alive, ready, healthy
- Retry budget and deadlines are specified
- Failover capacity was checked

## Starter prompt
"Our load balancer keeps sending traffic to a slow node. Diagnose and fix."

## Sources
- SRE Book (first edition), chapter "Load Balancing at the Frontend"
- SRE Book (first edition), chapter "Load Balancing in the Datacenter"
- SRE Workbook, chapter "Managing Load"
