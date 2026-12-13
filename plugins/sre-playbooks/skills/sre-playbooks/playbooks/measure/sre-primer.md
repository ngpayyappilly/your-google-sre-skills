# SRE primer: what the discipline is and how to start one

**Use when:** someone asks what SRE is, how it differs from ops or DevOps, or wants a charter for a first SRE effort.

**Gather first**
- Which services matter most to the business, and who runs them today.
- Current pain: pages, outages, release friction, manual work.
- Who can say "no" to a launch and who owns the roadmap tradeoff.

## Steps
1. State the core idea in one sentence: apply software engineering to operations, so reliability becomes a measured, engineered property rather than a heroic effort.
2. Name the four moving parts: a reliability target (SLO), a budget for unreliability (error budget), a cap on manual work (toil), and a feedback loop from incidents into engineering.
3. Pick one or two services as the pilot. Prefer ones with real users, real pain, and an owner who will engage.
4. Write a half-page charter: scope, target, what the SRE team will do, what the product team keeps, and the escalation path when targets are missed.
5. Set the working agreement: operational load capped (a common starting rule is no more than half of engineering time on toil and interrupts), with surplus load handed back to the product team.
6. Define the first 90 days: SLOs documented, paging cleaned up, one automation win, one blameless postmortem.
7. Choose how success will be shown: fewer pages, budget compliance, faster mitigation, reclaimed engineering hours.

## Judgment calls
- No agreed SLO yet: start with `slo-design`; nothing else in the charter is credible without it.
- Team is mostly ticket work: begin with `toil-reduction` before taking pager ownership.
- Product team resists a budget: use `reliability-business-case` first.

## Deliverable
```
Charter: <service set>
Target: <SLO summary>   Budget policy: <link>
Load cap: <rule>        Hand-back trigger: <rule>
90-day goals: 1) 2) 3)
Success measures: <list>
```

## Traps
- Renaming an ops team without changing the work or the incentives.
- Promising "100%" or "zero outages".
- Owning the pager without authority to block risky launches.

## Next
`slo-design`, `error-budget-rules`, `toil-reduction`, `sre-team-shapes`

## Done when
- Charter names scope, target, load cap, and hand-back rule
- 90-day goals are measurable and dated
- Pilot services have a named owner who agreed

## Starter prompt
"We want to start SRE for our payments and search services. Draft a charter and 90-day plan."

## Sources
- SRE Book (first edition), chapter "Introduction"
- SRE Workbook, chapter "How SRE Relates to DevOps"
