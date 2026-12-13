# Testing for reliability

**Use when:** deciding which tests give confidence in failure behavior, recovery, and change safety.

**Gather first**
- Current test layers and flaky-test rate.
- Known failure modes and past incidents.
- Environments available that resemble production.

## Steps
1. Map risks to test types:
   - unit and integration tests for logic and contracts
   - system tests and staging soak tests for end-to-end behavior and leaks
   - load and stress tests to find limits and the failure mode beyond them
   - fault injection for dependency failure, latency, packet loss, disk full, clock skew
   - configuration and upgrade tests, including mixed-version operation
   - restore and failover drills
2. Prioritize by incident history and blast radius; regress every outage with a test or a drill.
3. Make tests trustworthy: deterministic, fast, isolated; track and fix flakiness instead of re-running.
4. Test the emergency path: rollback, feature kill, failover, access break-glass, and the runbooks themselves.
5. Run production-adjacent checks safely: canaries, shadow traffic, synthetic probes, with strict scope and abort criteria.
6. Test observability: confirm alerts fire and dashboards show failures.
7. Schedule recurring drills and record outcomes as evidence for readiness.

## Judgment calls
- Cannot replicate production scale: test components to their limits and extrapolate carefully; validate with canaries.
- Fault injection in production requires explicit approval and rules of engagement (see `chaos-planning`).

## Deliverable
```
Risk | test type | frequency | owner | last result
Gaps: <list>   Drill calendar: <dates>
```

## Traps
- Green tests for the happy path only.
- Ignoring slow degradation and capacity limits.
- Runbooks never rehearsed.

## Next
`chaos-planning`, `canary-rollouts`, `data-durability`

## Done when
- Tests map to risks and incidents
- Emergency paths are tested
- A drill calendar exists

## Starter prompt
"Build a testing strategy for failover and recovery."

## Sources
- SRE Book (first edition), chapter "Testing for Reliability"
