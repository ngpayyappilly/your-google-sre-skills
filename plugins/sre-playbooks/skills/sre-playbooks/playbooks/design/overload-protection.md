# Handling overload

**Use when:** demand exceeds capacity, or you design so that it degrades gracefully.

**Gather first**
- Capacity per instance and the resource that saturates first.
- Request classes and their business value and cost.
- Client behavior: retries, batch jobs, mobile fleets.

## Steps
1. Measure saturation in requests or cost units, not just CPU; find the cliff where latency explodes.
2. Classify traffic: critical user-facing, normal, batch, and background. Attach criticality to every request.
3. Shed early and cheaply: reject excess at the edge or the first capable layer with a fast, explicit error, rather than letting queues grow.
4. Prefer shedding lower criticality first; keep a floor of capacity for critical work.
5. Bound every queue and prefer newest-first or drop-oldest policies for latency-sensitive work so stale requests are not served.
6. Throttle per client or per customer to prevent one source from starving others; communicate with a clear status and retry hint.
7. Use adaptive limits: concurrency limits that follow observed latency, not fixed guesses.
8. Add client-side protection: backoff, jitter, retry budgets, and circuit breakers.
9. Load test beyond the expected peak and verify that the system sheds and recovers.
10. After an event, check recovery behavior: caches cold, connection storms, backlog replay.

## Judgment calls
- Autoscaling is slow relative to the spike: pre-scale for known events and shed during the ramp.
- Dependency overloaded by you: add a quota or concurrency limit toward it.

## Deliverable
```
Saturation point: <value>   Criticality classes: <list>
Shed policy: <rules>   Client limits: <rules>   Overload test: <date/result>
```

## Traps
- Accepting everything and failing everything.
- Retrying overloaded calls aggressively.
- Health-check failures from overload removing capacity.

## Next
`cascade-breaking`, `traffic-balancing`, `capacity-planning`

## Done when
- Saturation point is measured
- Traffic is classified by criticality with a shed order
- Overload behavior was tested

## Starter prompt
"Design load shedding for our API during traffic spikes."

## Sources
- SRE Book (first edition), chapter "Handling Overload"
- SRE Workbook, chapter "Overload"
