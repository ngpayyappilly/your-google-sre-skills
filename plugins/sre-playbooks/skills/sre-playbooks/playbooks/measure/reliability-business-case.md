# Reliability business case

**Use when:** you must justify reliability investment to leadership, finance, or a product owner who sees only feature velocity.

**Gather first**
- Revenue or value per minute of availability, or a defensible proxy.
- Recent outages: duration, users affected, support cost, refunds, churn signals.
- Engineering hours consumed by firefighting and manual work.
- The competing investment you are asking them to trade against.

## Steps
1. Translate reliability into the audience's currency: lost transactions, support contacts, contractual credits, engineer-hours, delayed roadmap.
2. Build a simple range, not a point: low, expected, high. Show assumptions beside every number.
3. Compare cost of the next nine (engineering, infrastructure, slower releases) with the loss avoided. Reliability has diminishing returns; show where the curve flattens.
4. Add the hidden cost side: toil, burnout, attrition, and feature delay caused by instability.
5. Propose a bounded bet with a measurable outcome and a review date, rather than an open-ended program.
6. Name what you will stop doing or what budget it replaces.

## Judgment calls
- Value per minute unknown: say so, give a bracket from comparable systems, and make "measure it" part of the proposal.
- Leadership wants more nines than users can perceive: show user-visible limits (client network, dependencies) and recommend `risk-appetite`.
- Benefits are mostly avoided incidents: tie to the incident history, not hypotheticals.

## Deliverable
```
Ask: <one sentence>   Cost: <range>   Horizon: <dates>
Avoided loss: low/expected/high with assumptions
Other benefits: hours returned, release speed
Review: <metric, date>
```

## Traps
- Presenting precision you do not have.
- Counting every outage minute as full lost revenue.
- Arguing for uptime as a virtue instead of a business outcome.

## Next
`risk-appetite`, `availability-arithmetic`, `slo-design`

## Done when
- Every number shows its assumption and a low/expected/high range
- The ask has a cost, a horizon, and a review date
- Unknown values are listed with how to measure them

## Starter prompt
"Help me justify two engineers for reliability work to our CFO."

## Sources
- SRE Book (first edition), chapter "Embracing Risk"
- SRE Book (first edition), chapter "Introduction"
