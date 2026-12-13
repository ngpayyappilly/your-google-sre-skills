# Risk appetite: choosing a real reliability target

**Use when:** someone asks for 100%, a target is picked by vibe, or you must balance feature speed against stability.

**Gather first**
- The user journeys and their business importance.
- What users already tolerate: their own connectivity, retries, competing options.
- Current measured reliability and its trend.
- Cost to improve by the next increment.

## Steps
1. Reject "100%" explicitly: it is unreachable, extremely costly, and often invisible to users behind unreliable networks.
2. List what limits user-perceived reliability outside your control (client, ISP, upstream providers).
3. Estimate the cost of each step up (for example 99.9 to 99.95): redundancy, slower change, more staff.
4. Estimate the value of each step: avoided loss, retention, trust.
5. Choose the point where marginal cost meets marginal value; round to a target you can explain in one sentence.
6. Different tiers may deserve different targets: a payment path versus a settings page.
7. Record the unused remainder as the budget, and agree how it will be spent (launches, experiments, risk).
8. Revisit quarterly. Over-delivering consistently means you can afford more change or lower cost.

## Judgment calls
- Always far above target: spend the surplus on velocity or retire expensive redundancy.
- Always below target: slow change and fix causes; do not quietly lower the target.
- Hard dependency is worse than your target: your target cannot exceed it; see `slo-composition`.

## Deliverable
```
Journey: <name>  Target: <x%> over <window>
Why not higher: <cost/limit>   Why not lower: <user impact>
Budget spending policy: <short>   Next review: <date>
```

## Traps
- Picking nines by copying another company.
- Targets that are technology-shaped ("CPU < 70%") instead of user-shaped.
- Treating the target as a ceiling to defend rather than a tradeoff to tune.

## Next
`slo-design`, `error-budget-rules`, `availability-arithmetic`

## Done when
- Target is stated with its window and rationale
- The cost of the next step up is compared with its value
- A budget-spending rule and review date exist

## Starter prompt
"Product wants 100% uptime for the dashboard. Help me pick a real target."

## Sources
- SRE Book (first edition), chapter "Embracing Risk"
- SRE Book (first edition), chapter "Service Level Objectives"
