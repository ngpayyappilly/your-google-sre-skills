# Burn-rate alerting on SLOs

**Use when:** turning an SLO into pages and tickets, or replacing threshold alerts that are noisy or late.

**Gather first**
- The SLO target and window.
- The SLI time series with enough resolution.
- Who is paged for what, and the acceptable detection time.

## Steps
1. Define burn rate: how fast the budget is consumed relative to a steady spend that would exactly exhaust it over the window. Burn rate 1 uses the whole budget by the window end.
2. Choose how much budget you accept losing before someone acts. Typical starting points for a 30-day window:
   - page when about 2% of budget burns in 1 hour (burn rate about 14.4)
   - page when about 5% burns in 6 hours (burn rate about 6)
   - ticket when about 10% burns in 3 days (burn rate about 1)
3. Use two windows per alert: a long one for significance and a short one (about one twelfth of the long window) so the alert clears quickly after recovery.
4. Write each as: error ratio over long window above (burn rate multiplied by (1 minus target)) AND error ratio over short window above the same value.
5. Route fast burns to the pager with a runbook; slow burns to a ticket queue.
6. Add a low-traffic guard: for sparse services, use longer windows or probe-based traffic.
7. Replay the alert rules against past incidents and quiet periods; record detection time and false alarms. Tune.
8. Keep cause-oriented alerts only where they are fast, actionable and not covered by symptoms.

Worked numbers and a request-count cross-check are in `examples/burn-rate-math.md`. Check counters and histograms with `foundations/telemetry-analysis.md` before wiring rules.

## Judgment calls
- Burst failures that self-heal: the short window helps; do not page on tiny blips.
- Very high targets (four nines and above): budgets burn within minutes; expect automated mitigation.
- Multiple SLOs: alert per SLO, group notifications per service.

## Deliverable
```
SLO: <target/window>
Alert  | long | short | burn rate | action
page-1 | 1h   | 5m    | 14.4      | page
page-2 | 6h   | 30m   | 6         | page
ticket | 3d   | 6h    | 1         | ticket
Runbook links: <urls>   Replay result: <summary>
```

## Traps
- Single-window alerts that either miss slow leaks or flap.
- Pages without a runbook or owner.
- Never testing rules against history.

## Next
`page-gating`, `alert-pruning`, `error-budget-rules`

## Done when
- Each alert has long and short windows and a stated threshold
- Rules were replayed on past incidents with results recorded
- Every page links to a runbook

## Starter prompt
"Our checkout SLO is 99.9% over 30 days. Build the paging and ticketing rules from it."

## Sources
- SRE Workbook, chapter "Alerting on SLOs"
- SRE Book (first edition), chapter "Practical Alerting from Time-Series Data"
