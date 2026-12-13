# On-call program health

**Use when:** setting up or fixing a rotation, handoffs, load limits, or compensation and fatigue concerns.

**Gather first**
- Rotation size, time zones, coverage hours, escalation tiers.
- Pages and interrupts per shift, time to acknowledge, after-hours load.
- Training status of people on the rotation.

## Steps
1. Size the rotation: enough people that no one is primary too often (commonly at least five or six per site for a 24/7 follow-the-sun or eight for single-site) and that each gets recovery time.
2. Cap load: aim for a small number of actionable incidents per shift so each gets time for diagnosis and a written follow-up. Treat sustained excess as a staffing or reliability bug.
3. Provide a ladder: primary, secondary, and a clearly named escalation to service owners or management for scope or severity.
4. Standardize handoff: open incidents, risky changes in flight, noisy alerts, anything unusual. Use `templates/oncall-handoff.md`.
5. Make every page actionable: runbook, dashboard link, owner (see `page-gating`).
6. Train before the pager: shadowing, reverse shadowing, drills, and a checklist for first solo shift.
7. Protect people: time off after hard nights, fair compensation, no punishment for escalating.
8. Review monthly: load metrics, top alerts, near misses, morale.

## Judgment calls
- Too small a team: reduce scope, pair with a partner team, or give the pager back to developers until fixed.
- Chronic after-hours pages for one service: pause onboarding of new services until it improves.

## Deliverable
```
Rotation: <n people, shape>  Load target: <rule>  Actual: <data>
Escalation: <ladder>  Training gate: <checklist>  Review date: <date>
```

## Traps
- Heroics celebrated, rest ignored.
- Single points of knowledge.
- Treating pager pain as individual weakness.

## Next
`alert-pruning`, `page-gating`, `ops-overload-rescue`, `sre-hiring-onboarding`

## Done when
- Rotation size and load target are justified
- Escalation ladder and handoff template exist
- Training gate precedes solo shifts

## Starter prompt
"Set up a healthy on-call rotation for a team of six."

## Sources
- SRE Book (first edition), chapter "Being On-Call"
- SRE Workbook, chapter "On-Call"
- SRE Book (first edition), chapter "Accelerating SREs to On-Call and Beyond"
