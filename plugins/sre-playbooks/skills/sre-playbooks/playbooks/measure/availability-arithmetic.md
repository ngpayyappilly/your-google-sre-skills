# Availability arithmetic

**Use when:** converting nines into downtime or bad-event allowances, checking if a design can hit a target, or explaining a target to non-engineers.

## Steps
1. Choose the model: time-based (uptime fraction) or request-based (good divided by valid). Prefer request-based for traffic that varies.
2. Time budget over a period: period length multiplied by (1 minus target).
   - 99.9% over 30 days is about 43 minutes
   - 99.95% about 21.6 minutes
   - 99.99% about 4.3 minutes
   - 99.999% about 26 seconds
3. Request budget: expected valid requests multiplied by (1 minus target). One million requests at 99.9% allows 1,000 bad.
4. Add detection and mitigation time: if detection takes 10 minutes and a 99.99% month allows about 4, then human-driven response alone cannot meet the target; automation or redundancy is needed.
5. Multiply for serial dependencies, combine failure probability for independent redundancy (see `slo-composition`).
6. State the window. A longer rolling window forgives short incidents; a calendar window resets and can reward gaming.
7. Report both the percentage and its plain-language equivalent.

## Judgment calls
- Partial outages: weight by affected fraction of traffic rather than full-minute counting.
- Planned maintenance: decide upfront whether it counts; users usually feel it.
- Very low traffic: use windows long enough that one failure does not blow the month.

## Deliverable
```
Target: <x%> / <window>   Time budget: <min>   Request budget: <n>
Response-time check: detect <t1> + mitigate <t2> vs budget
```

## Traps
- Quoting a target without its window.
- Ignoring that the monthly budget at four nines is smaller than typical human response time.

## Next
`slo-design`, `error-budget-rules`, `burn-rate-alerts`

## Done when
- Downtime and bad-request allowances are both stated
- Detection plus mitigation time is compared with the budget
- The window is explicit

## Starter prompt
"Translate 99.95% over 30 days into minutes and into requests for 50M/month."

## Sources
- SRE Book (first edition), chapter "Embracing Risk"
- SRE Workbook, chapter "Implementing SLOs"
