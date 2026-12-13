# Page gating: what deserves to wake a human

**Use when:** adding a new alert, reviewing a service before it joins the rotation, or auditing existing pages.

## Steps
Apply this gate to every proposed page. All answers must be "yes":
1. **User impact or imminent impact:** is a journey failing, or will it within the response time? Symptoms beat causes.
2. **Needs a human now:** can nothing automatic fix it, and would waiting until morning hurt?
3. **Actionable:** is there a documented first step, and a dashboard that shows the relevant state?
4. **Owned:** which team is paged, and who is the escalation?
5. **Not a duplicate:** is another alert already firing for the same condition?
6. **Tested:** has the alert fired in staging or a replay, and does the runbook match reality?
7. **Right severity:** is the routing (page, ticket, digest) justified by user impact?
If any answer is "no", downgrade to ticket or dashboard, or fix the missing item before enabling.

Runbook minimum: what the alert means, how to check scope, mitigation options in order of safety, rollback steps, who to call, how to confirm recovery.

## Judgment calls
- Cause alert with no symptom signal yet (disk filling): page only when time-to-impact is short; otherwise ticket.
- Compliance or security signals: route to the right responder with different urgency rules.

## Deliverable
```
Alert: <name>  Journey/SLO: <ref>  Severity: <page|ticket>
Runbook: <url>  Owner: <team>  Last tested: <date>
```

## Traps
- "Just in case" pages.
- Runbooks that say "investigate".
- Alerts created in the middle of an incident and never reviewed.

## Next
`burn-rate-alerts`, `alert-pruning`, `oncall-health`

## Done when
- All seven gate questions are answered for the alert
- Runbook minimum is present
- Downgrades are proposed for failed gates

## Starter prompt
"Review this new disk-space alert: should it page?"

## Sources
- SRE Book (first edition), chapter "Practical Alerting from Time-Series Data"
- SRE Book (first edition), chapter "Being On-Call"
