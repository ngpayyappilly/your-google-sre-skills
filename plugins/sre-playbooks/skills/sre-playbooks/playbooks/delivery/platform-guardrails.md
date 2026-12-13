# Platform engineering with paved paths

**Use when:** building or evaluating an internal platform so teams ship reliably without every team reinventing operations.

**Gather first**
- Teams and workloads served; their common needs and pains.
- Existing platform capabilities, adoption, and support load.

## Steps
1. Identify the common journeys: create a service, deploy, observe, scale, rotate secrets, handle incidents, decommission.
2. Offer a paved path for each: opinionated defaults that already include telemetry, SLO scaffolding, safe rollout, autoscaling limits, and security baselines.
3. Encode guardrails as defaults and policy checks: resource limits, required health checks, mandatory canaries for risky changes, access controls, cost tags.
4. Keep an escape hatch with higher cost: teams may leave the path with explicit ownership of the extra risk.
5. Treat the platform as a product: user research, roadmap, documentation, support SLAs, versioning and migration help.
6. Give the platform its own SLOs; it is a dependency of every team (`slo-composition`).
7. Measure outcomes: time to first deploy, adoption, incidents tied to the platform, support tickets, developer satisfaction.
8. Avoid becoming a bottleneck: self-service first, human approval only for high-risk actions.

## Judgment calls
- Teams diverge in needs: provide composable building blocks beneath the paved path.
- Forcing adoption by mandate rarely works; make the path the easiest option.

## Deliverable
```
Journey | paved path | guardrails | SLO | adoption %
Escape-hatch policy: <desc>   Roadmap: <top 3>
```

## Traps
- A platform that nobody wants to use.
- Guardrails without explanations.
- No support model.

## Next
`automation-levels`, `sre-engineering-work`, `release-pipeline`

## Done when
- Journeys have paved paths
- Escape hatch has stated cost
- Platform has its own SLOs

## Starter prompt
"Design paved paths and guardrails for our internal platform."

## Sources
- Google SRE books hub (second edition)
- SRE Book (first edition), chapter "Software Engineering in SRE"
