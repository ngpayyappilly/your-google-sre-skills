# Preventing and breaking cascading failures

**Use when:** a local failure risks spreading, or an incident shows load or errors amplifying across services.

**Gather first**
- Dependency graph with call volumes and timeouts.
- Retry and queue settings; autoscaling and health-check behavior.
- Timeline of the spread (for an incident).

## Steps
1. Recognize the loop: failure reduces capacity, remaining capacity takes more load, so more failures; or retries and timeouts multiply work.
2. Common causes to check: server overload, resource exhaustion (memory, threads, file descriptors), unbounded retries, long timeouts holding resources, cold caches after restart, restarts that drop capacity further.
3. During an incident, break the loop at the cheapest point:
   - reduce load: shed, throttle, disable non-critical features, pause batch jobs
   - increase capacity if safe; avoid restarting overloaded healthy-looking instances
   - fail fast: shorten timeouts and stop retrying a failing dependency
   - isolate: block traffic from the offender, fence off a bad shard
4. Bring services back gradually, warming caches and ramping traffic.
5. After the event, design in: capacity headroom per failure domain, bounded concurrency, deadlines and propagation, retry budgets, request priority, graceful degradation, and tests that push beyond limits.
6. Review dependency timeouts as a set: downstream timeouts must be lower than upstream budgets.

## Judgment calls
- Restart seems tempting: check whether it will worsen cold-start load; stagger instead.
- A health check kills instances under load: relax it or separate liveness from readiness.

## Deliverable
```
Amplifier(s): <list>   Break point used: <action>
Design fixes: <item | owner | due>   Test to prove: <description>
```

## Traps
- Adding capacity into a retry storm.
- All instances restarting together.
- Deep call chains without deadlines.

## Next
`overload-protection`, `resilience-design`, `traffic-balancing`

## Done when
- Amplification loop is identified
- A break point and safe re-entry plan are chosen
- Design fixes have owners

## Starter prompt
"A retry storm took down three services. Explain and prevent."

## Sources
- SRE Book (first edition), chapter "Addressing Cascading Failures"
- SRE Book (first edition), chapter "Handling Overload"
