# Example: burn rate arithmetic

SLO: 99.9% good requests over 30 days. Error budget fraction: 0.1% (0.001).

**Burn rate** is the error ratio observed divided by the budget fraction. At burn rate 1 the budget is spent exactly by the end of the window.

| Alert | Long window | Burn rate | Budget spent if sustained for the window | Error-ratio threshold (burn x 0.001) | Short window |
|---|---|---|---|---|---|
| Page, fast | 1 hour | 14.4 | 14.4 x 1 h / 720 h = 2% | 1.44% | 5 minutes |
| Page, slower | 6 hours | 6 | 6 x 6 / 720 = 5% | 0.6% | 30 minutes |
| Ticket | 3 days | 1 | 1 x 72 / 720 = 10% | 0.1% | 6 hours |

Each alert fires only when both the long and the short window exceed the threshold.

## Reading the results
- A total outage (100% errors, burn rate 1000) crosses the 1.44% hourly threshold after about 52 seconds of failures (0.0144 x 3,600 s), so the fast page fires within a minute or two once evaluation delay is added. That is also 2% of the budget, since the full 30-day budget is about 43 minutes of total outage.
- A steady 0.5% error rate is burn rate 5: no page from the 14.4 rule; the 6-hour rule needs 0.6% so it also stays quiet; the 3-day ticket fires after the slow window fills. That matches intent: slow leaks become tickets.
- Time until the whole budget is gone at burn rate b is 720 hours divided by b: at 14.4 about 50 hours; at 6 about 120 hours (5 days).

## Check with request counts
At 10 million requests per month, budget is 10,000 bad requests. A 20-minute incident at 5% errors during a period with 4,000 requests/minute adds 20 x 4,000 x 0.05 = 4,000 bad requests, which is 40% of the monthly budget. That one event should trigger the single-event postmortem rule in the error budget policy.
