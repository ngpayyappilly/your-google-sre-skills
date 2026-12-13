# Anomaly detection and seasonal baselines

**Use when:** fixed thresholds fail because traffic varies by hour, day, season, or launch, or you want statistical detection beside SLO alerts.

**Gather first**
- Metric history covering at least several full cycles (several weeks, ideally a year for annual seasonality).
- Known events: launches, sales, holidays, incidents (to exclude or label).
- What action the alert should trigger.

## Steps
1. Decide whether the signal is predictable (traffic by time of day) or only comparable across peers (error rate across replicas).
2. Build a baseline: same hour last week, a rolling median per weekday, or a seasonal decomposition. Keep the method simple enough to explain.
3. Define deviation in robust terms: use median and percentile-based spread instead of mean and standard deviation when data is skewed.
4. Alert on sustained deviation relative to expected value, with minimum volume to avoid noisy ratios.
5. Compare against peers where possible: one replica or region versus the rest.
6. Backtest against labeled history: count caught incidents, false alarms, detection delay.
7. Review after traffic patterns change (new market, new client, new release).
8. Keep SLO burn alerts as the pager of record; use anomaly alerts for early warning and tickets.

## Judgment calls
- Trend with step change after launch: reset baseline with a recorded reason.
- Very spiky metric: alert on a smoothed aggregate and keep raw data for diagnosis.
- Models you cannot explain at 3 a.m. do not belong on the pager.

## Deliverable
```
Signal: <metric>  Baseline method: <desc>  Deviation rule: <rule>
Backtest: caught <n>/<m>, false alarms <k>/month, median delay <t>
Action on fire: <ticket|page> + runbook
```

## Traps
- Training on data containing outages.
- Silent baseline drift after growth.
- Alerting on every statistical blip.

## Next
`burn-rate-alerts`, `telemetry-and-signals`, `capacity-planning`

## Done when
- Baseline method is explainable in one sentence
- Backtest shows caught incidents and false alarms
- Pager of record remains SLO-based

## Starter prompt
"Traffic is highly seasonal and fixed thresholds misfire. Propose a baseline approach."

## Sources
- SRE Book (first edition), chapter "Monitoring Distributed Systems"
- SRE Workbook, chapter "Monitoring"
