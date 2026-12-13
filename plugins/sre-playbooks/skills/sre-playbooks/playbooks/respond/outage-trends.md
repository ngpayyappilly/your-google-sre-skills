# Outage tracking and trend analysis

**Use when:** you want data across incidents to guide planning, not to rank teams.

**Gather first**
- A consistent incident record source (tickets, postmortems, alert history).
- Agreed definitions: what counts as an outage, how duration and impact are measured.

## Steps
1. Define a minimal schema for every incident: start, detection, mitigation, resolution times; impact; trigger class; detection method; affected service; contributing factors; action items.
2. Use a controlled tag vocabulary: bad release, config, capacity, dependency, hardware, data, security, human process, unknown.
3. Capture time-to-detect, time-to-mitigate, and time-to-resolve separately; mitigation matters most to users.
4. Aggregate quarterly: counts and total impact by class; top recurring causes; share found by alerts versus users or support.
5. Look for systemic themes that justify projects: for example, config changes cause a third of impact, so invest in `config-safety`.
6. Connect to budget consumption per service and to the open action backlog.
7. Present trends with context and uncertainty; small counts are noisy.
8. Review with leadership as an input to roadmap choices.

## Judgment calls
- Teams hide incidents to look good: never use counts as performance scores; reward reporting.
- Duplicated incident entries: define a parent-child rule.

## Deliverable
```
Quarter: <q>  Incidents: <n>  Impact: <sum>
Top classes: <list>  Detection source split: <alerts/users/other>
Proposed investments: <list with expected effect>
```

## Traps
- Leaderboards.
- Overfitting to the last big outage.
- Inconsistent tagging.

## Next
`blameless-postmortems`, `error-budget-rules`, `production-review-meetings`

## Done when
- Schema and tag vocabulary are consistent
- Detection, mitigation, and resolution times are separate
- Findings lead to proposed investments, not rankings

## Starter prompt
"Analyze last quarter's incidents for themes to fund."

## Sources
- SRE Book (first edition), chapter "Tracking Outages"
- SRE Book (first edition), chapter "Postmortem Culture"
