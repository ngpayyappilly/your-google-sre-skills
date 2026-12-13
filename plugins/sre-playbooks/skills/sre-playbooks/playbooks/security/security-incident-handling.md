# Security incident response with SRE discipline

**Use when:** a suspected or confirmed security event needs coordinated containment, investigation, and recovery.

**Gather first**
- What was observed: indicators, systems, accounts, data involved.
- Legal and compliance contacts; communication rules.
- Available logs and their integrity.

## Steps
1. Declare and set roles as in `incident-command`, adding a security lead and a legal or privacy contact; restrict channel membership and use out-of-band communication if systems may be compromised.
2. Protect evidence: snapshot affected systems, collect logs and memory where appropriate, record actions and timestamps; do not wipe before preserving.
3. Scope: identify affected accounts, hosts, data, and time range; assume the attacker may have visibility into your response channels.
4. Contain deliberately: weigh speed against alerting the attacker and against availability; options include credential revocation, isolating segments, disabling accounts, blocking egress.
5. Eradicate: remove persistence, patch the entry point, rotate all credentials the attacker could have touched, rebuild from known-good sources rather than cleaning when feasible.
6. Recover in stages with enhanced monitoring; verify integrity of data and code before restoring trust.
7. Communicate on a schedule: internal, customers, regulators, partners as required, with verified facts only.
8. Review blamelessly: how the attacker got in, how it was detected, what slowed response, what controls failed; track fixes.

## Judgment calls
- Attacker still active: coordinate containment so all footholds are closed at once.
- Mitigation would cause an outage: make the tradeoff explicit with leadership and record it.

## Deliverable
```
Timeline (UTC): <events>   Scope: <assets/data>   Containment: <actions>
Evidence preserved: <list>   Notifications: <who/when>   Fixes: <owner/date>
```

## Traps
- Cleaning up before collecting evidence.
- Using compromised channels for the response.
- Reusing credentials that may be exposed.

## Next
`incident-command`, `secure-reliable-tradeoffs`, `blameless-postmortems`

## Done when
- Evidence preserved before cleanup
- Containment is coordinated and deliberate
- Notification duties assigned

## Starter prompt
"We suspect a leaked deploy credential. Guide the response."

## Sources
- Building Secure and Reliable Systems (Google, free online edition)
- SRE Book (first edition), chapter "Managing Incidents"
