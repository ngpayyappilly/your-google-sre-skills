# SRE engagement model

**Use when:** deciding whether and how SRE should support a service, and how that support starts, changes, or ends.

**Gather first**
- Service importance, maturity, and current reliability.
- Product team's capacity and willingness to improve.
- SRE capacity.

## Steps
1. Set entry criteria: a business-critical service, a defined owner, baseline SLOs, monitored and documented, load within a sustainable range, and a commitment to fix the top reliability issues.
2. Assess readiness with a production readiness review: architecture, capacity, monitoring, rollout, failure handling, data protection, operations.
3. Agree on outcomes: targets, scope of SRE responsibilities, joint goals, and a time-bound plan.
4. Choose the engagement mode: consultation and review; embedded partnership on specific improvements; or full operational ownership.
5. Establish shared practices: error budgets, postmortems, planning, escalation.
6. Review at set intervals: is the service meeting targets, is SRE time well spent, is the product team investing?
7. Define exit and pivot: if the service stabilizes, hand back or reduce support; if the team will not fix the root issues, reduce or withdraw support with clear notice.
8. Keep engagement records and lessons for the next onboarding.

## Judgment calls
- Service too unstable to take: require remediation first and offer guidance.
- Product pressure to take a service with no investment: decline or time-box with measurable conditions.

## Deliverable
```
Service: <name>  Mode: <consult|partner|own>  Entry checks: <results>
Goals: <list>   Review dates: <dates>   Exit conditions: <list>
```

## Traps
- Taking pager duty for fragile services with no reliability plan.
- Engagements with no end condition.

## Next
`launch-readiness`, `sre-team-shapes`, `slo-design`

## Done when
- Entry criteria checked
- Mode and goals agreed
- Exit conditions stated

## Starter prompt
"Should SRE take on this service? Run an engagement assessment."

## Sources
- SRE Book (first edition), chapter "Evolving SRE Engagement Model"
- SRE Workbook, chapter "Engagement Model"
