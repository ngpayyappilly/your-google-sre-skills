# Cloud reliability and shared responsibility

**Use when:** running on a public cloud or other providers and you must reason about who owns what and how provider reliability affects your targets.

**Gather first**
- Services consumed (compute, managed databases, networking, SaaS) and their regions.
- Provider SLAs and published limits.
- Your journeys and SLOs.

## Steps
1. Draw the responsibility boundary per service: what the provider operates, what you configure, what you must monitor yourself.
2. Compare provider SLA to your need: an SLA is a commercial commitment with credits, not an engineering guarantee, and often excludes what hurts you. Compute your composed availability (`slo-composition`).
3. Design for provider failure domains: multi-zone by default for critical services, multi-region where the target requires it, and test failover.
4. Watch for hidden shared fate: control planes, global services, shared identity, quota systems, and a single account or project as a blast-radius unit.
5. Monitor externally: probes from outside the provider, provider status feeds, and your own SLIs; do not rely on the provider's dashboard alone.
6. Manage quotas and limits as capacity items; request increases ahead of events.
7. Control cost with reliability: tagging, right-sizing, autoscaling bounds, commitments for stable baselines; avoid removing redundancy for savings without a risk decision.
8. Reduce lock-in selectively: portable data and config where the cost is justified, with exit and migration plans for the most critical dependencies.
9. Keep an escalation path with the provider and practice using it.

## Judgment calls
- Managed service versus self-run: choose managed unless control, cost, or reliability data says otherwise, and plan for its incidents.
- Multi-cloud: adds complexity; justify with specific failure scenarios.

## Deliverable
```
Service | provider SLA | your SLI | failure domain | fallback | quota
Shared-fate risks: <list>   Escalation contact: <role>
```

## Traps
- Quoting the SLA as if it were your SLO.
- Single-account everything.
- Unmonitored quota cliffs.

## Next
`slo-composition`, `capacity-planning`, `resilience-design`

## Done when
- Responsibility boundary drawn per service
- Provider SLA compared with your SLO
- Shared-fate risks and quotas listed

## Starter prompt
"Is our cloud provider's SLA enough for our 99.95% target?"

## Sources
- SRE on Google Cloud (Google SRE site)
- SRE Book (first edition), chapter "The Production Environment at Google"
