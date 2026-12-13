# First response: stop the bleeding

**Use when:** you are paged or alerted and users are impacted, and you need the first 15 minutes to be disciplined.

## Steps
1. Acknowledge the page; say you have it. Open the channel and note the time.
2. Size the impact from user-facing signals: which journey, what share of traffic, which regions or tenants.
3. Check the usual fast suspects in order: recent deploy or config change, feature flag, dependency status, traffic spike, capacity or quota exhaustion, certificate or credential expiry.
4. Choose the safest mitigation that reduces user impact even if the cause is unknown:
   - roll back the last change
   - disable a flag
   - drain or fail over a bad zone or backend
   - shed or throttle load
   - scale out if saturation is the cause
5. Apply one mitigation at a time, announce it, and watch the user-facing metric for improvement.
6. If no improvement in a short, pre-agreed interval, revert the mitigation and try the next, or escalate.
7. Escalate early when impact is large, scope is unclear, or you are the only responder; escalation is not failure.
8. Once stable, preserve evidence (logs, graphs, config versions) before cleanup and hand off to deeper debugging (`debugging-production`).

## Judgment calls
- Rollback is risky because of schema changes: prefer flag-off or failover, and plan a forward fix.
- Everything looks healthy but users complain: test the real journey from outside; suspect measurement gaps.

## Deliverable
```
T0 <time>  Impact: <n>  Mitigation tried: <list with outcome>
Current status: <text>  Escalated to: <names>  Next update: <time>
```

## Traps
- Debugging while the outage continues when a rollback is available.
- Making a mitigation you cannot undo.
- Leaving no record of what you changed.

## Next
`incident-command`, `debugging-production`, `blameless-postmortems`

## Done when
- Impact is sized from user-facing signals
- One reversible mitigation at a time with a time limit
- Evidence preserved before cleanup

## Starter prompt
"I just got paged for checkout errors. What do I do in the first 15 minutes?"

## Sources
- SRE Book (first edition), chapter "Emergency Response"
- SRE Book (first edition), chapter "Managing Incidents"
