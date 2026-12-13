# Alert noise reduction

**Use when:** responders are overwhelmed, pages are often false or ignored, or alerts fire without action.

**Gather first**
- Page and ticket history for 4 or more weeks: alert name, time, duration, outcome, action taken.
- Rotation size and hours; interrupts per shift.
- Which alerts have runbooks and owners.

## Steps
1. Export the history and count by alert. Rank by volume and by time cost.
2. Classify each alert: actionable and urgent; actionable but not urgent; informational; duplicate; flapping; stale.
3. Apply the page test: does a human need to act now, can they act, is the user already affected or about to be? If any answer is no, it is not a page.
4. Per class, apply a fix:
   - not urgent: downgrade to ticket or digest
   - duplicate or cascading: group, inhibit children when a parent fires, or alert on the shared cause
   - flapping: add hold-down durations, hysteresis, or switch to a rate-based condition
   - always self-resolving: automate the fix or delete
   - stale: delete
5. Replace top cause alerts with SLO burn alerts where possible (`burn-rate-alerts`).
6. Set a target: for example at most two actionable incidents per 12-hour shift, with most pages leading to action.
7. Ship in small batches; compare weekly metrics before and after.
8. Create a standing rule: every new page must pass `page-gating`.

## Judgment calls
- Alert is noisy but caught a real outage once: keep it as a ticket and add context, unless a faster symptom alert exists.
- Pager fatigue is already causing attrition: freeze new alerts until a cleanup quota is met.

## Deliverable
```
Baseline: pages/shift <n>, actionable % <p>
Top 10 offenders: name | class | fix | owner | due
Target: <metric>  Result after 4 weeks: <metric>
```

## Traps
- Muting instead of fixing.
- Raising thresholds blindly until real failures slip through.
- Reducing volume without measuring actionability.

## Next
`burn-rate-alerts`, `page-gating`, `oncall-health`, `toil-reduction`

## Done when
- Baseline pages per shift and actionable share are recorded
- Top offenders are classified with a fix, owner, and date
- A target and re-measurement date exist

## Starter prompt
"Our primary gets 40 pages a night; here is the export. Build a cleanup plan."

## Sources
- SRE Book (first edition), chapter "Practical Alerting from Time-Series Data"
- SRE Book (first edition), chapter "Being On-Call"
