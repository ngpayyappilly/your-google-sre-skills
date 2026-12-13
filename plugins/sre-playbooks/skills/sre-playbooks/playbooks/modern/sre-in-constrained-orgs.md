# SRE in small, legacy, or constrained environments

**Use when:** you are a solo SRE, in a startup, a regulated or legacy shop, or without the resources the books assume.

**Gather first**
- Team size, on-call reality, budget, and the top business risks.
- Systems you cannot change quickly (legacy, vendor, compliance).

## Steps
1. Pick the few things that matter most: one or two critical journeys, their SLIs, and a simple, honest target.
2. Get measurement cheaply: load balancer logs, a basic probe, managed monitoring; start rough and improve.
3. Reduce pager pain first: cut noisy alerts, write short runbooks for the top five pages, ensure someone else can respond.
4. Automate the repeated, risky tasks first; use existing tools before building.
5. Create safety nets for single points of failure: backups tested, restore documented, secrets recoverable, access shared appropriately.
6. Lightweight process: a one-page incident template, a short postmortem for every notable incident, a monthly review of actions.
7. For legacy: wrap with monitoring, add safe rollback, isolate behind interfaces, and plan incremental replacement with the strangler pattern.
8. For regulated environments: build evidence into the pipeline (audit trails, approvals as code) so compliance helps rather than blocks.
9. Say no with data: show the budget and trend; negotiate scope rather than absorbing everything.

## Judgment calls
- One person on call forever is a business risk: escalate it as such, propose contractors, shared rotation, or reduced coverage commitments.
- Cannot meet the target: change the target or the investment, explicitly.

## Deliverable
```
Top risks: <3>   Minimal SLIs: <list>   First 30 days: <actions>
Single points of failure: <list | mitigation>
```

## Traps
- Copying big-company process wholesale.
- Heroics substituting for fixes.

## Next
`risk-appetite`, `toil-reduction`, `oncall-health`, `disaster-readiness`

## Done when
- Top risks limited to three
- Minimal SLIs are practical to measure
- Single points of failure have mitigations

## Starter prompt
"I'm the only SRE at a 30-person startup. Where do I start?"

## Sources
- SRE Workbook, chapter "SRE Team Lifecycles"
- SRE Book (first edition), chapter "Introduction"
