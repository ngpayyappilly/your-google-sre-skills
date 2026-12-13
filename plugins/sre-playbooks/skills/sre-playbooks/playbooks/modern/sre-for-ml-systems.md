# Reliability for machine learning and AI serving

**Use when:** operating model training, evaluation, or inference services, accelerator fleets, or ML-backed products.

**Gather first**
- Serving path, models, versions, feature sources, accelerators.
- User-visible quality needs, latency targets, and cost constraints.
- Rollout process for new models and data.

## Steps
1. Define SLIs beyond availability: latency (including time to first token or first result where relevant), throughput, error rate, freshness of features and models, and quality proxies (evaluation scores, rejection rates, user feedback).
2. Treat model and data changes as production changes: versioned artifacts, offline evaluation gates, shadow and canary serving, staged rollout, rollback to the prior model.
3. Monitor quality drift and data drift; alert on distribution shifts in inputs and outputs with defined actions.
4. Plan capacity for scarce accelerators: utilization, batching, queueing, priority tiers, failure handling for hardware faults, and reserve capacity for the highest-priority serving.
5. Qualify hardware and drivers: burn-in tests, health checks that detect silent errors, quarantine suspect nodes.
6. Protect dependencies: feature stores, vector indexes, and retrieval sources need their own SLOs and fallbacks.
7. Design degrade modes: smaller model, cached answers, reduced context, rule-based fallback.
8. Handle safety and abuse as reliability concerns: rate limits, input validation, content controls with monitoring.
9. Run blameless reviews for quality incidents as well as outages.

## Judgment calls
- Quality regression with healthy infrastructure: roll back the model or data, then investigate.
- Cost spikes from usage: use quotas and tiering before capacity purchases.

## Deliverable
```
Serving SLIs: <list>   Model rollout gates: <list>
Capacity tiers: <desc>   Drift alerts: <desc>   Fallbacks: <desc>
```

## Traps
- Only watching uptime while quality decays.
- Treating model releases as non-production.
- Single accelerator pool with no priorities.

## Next
`slo-design`, `capacity-planning`, `canary-rollouts`

## Done when
- Quality SLIs exist beside availability
- Model rollouts are staged with rollback
- Capacity tiers and fallbacks defined

## Starter prompt
"Define SLOs and rollout rules for our model-serving platform."

## Sources
- Google SRE books hub (second edition)
- Google Cloud blog, announcement of the second edition of the SRE book
