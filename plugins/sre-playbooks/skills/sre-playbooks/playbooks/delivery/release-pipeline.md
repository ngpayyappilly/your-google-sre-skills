# Release engineering

**Use when:** designing or fixing how code becomes a production artifact and how it is promoted and rolled back.

**Gather first**
- Current build, test, package, and deploy flow; who can push; how long it takes.
- Rollback history; incidents caused by releases.

## Steps
1. Make builds reproducible and hermetic: pinned dependencies, a versioned build environment, the same artifact promoted through every stage, never rebuilt per environment.
2. Record provenance: source revision, build inputs, who or what built it, tests passed; store immutable artifacts.
3. Automate the pipeline: build, unit and integration tests, security and policy checks, staging deployment, verification, promotion.
4. Separate code from configuration and from rollout: use feature flags so shipping and exposing are independent decisions.
5. Roll out progressively with automatic verification (`canary-rollouts`).
6. Make rollback a first-class, rehearsed, fast operation; keep the previous known-good artifact deployable and watch for irreversible steps (schema changes, data migrations) and plan them in compatible phases.
7. Control who can release: reviewed changes only, least-privilege deploy credentials, auditable approvals, and a break-glass path with logging.
8. Measure: lead time, deploy frequency, change failure rate, time to restore. Use them to find constraints, not to rank teams.

## Judgment calls
- Slow tests: parallelize and tier them; do not skip them for speed in the critical path.
- Frequent releases are safer when each is small and reversible; large batches carry compounded risk.

## Deliverable
```
Pipeline stages: <list>   Artifact identity: <how>   Rollback time: <t>
Release controls: <list>   Metrics: <values>
```

## Traps
- "Works on my build machine".
- Manual hotfixes that bypass the pipeline and never return to source.
- Rollbacks that depend on the thing that is broken.

## Next
`canary-rollouts`, `config-safety`, `reliability-testing`

## Done when
- Same artifact promoted across stages
- Rollback time is known and rehearsed
- Irreversible steps are phased

## Starter prompt
"Review our deploy pipeline for safety and speed."

## Sources
- SRE Book (first edition), chapter "Release Engineering"
