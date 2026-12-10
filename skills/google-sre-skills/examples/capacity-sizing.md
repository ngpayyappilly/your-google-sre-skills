# Example: sizing with failure headroom (fictional API tier)

Inputs
- Forecast peak (high case): 24,000 requests/second
- Load-tested safe capacity: 800 requests/second per node (the point just before latency degrades)
- Three zones; the service must survive the loss of one zone at peak
- Lead time to add nodes: 2 weeks

Arithmetic
1. Needed nodes with no failure: 24,000 / 800 = 30.
2. Survive loss of a zone: remaining two zones must carry 24,000, so each needs 15 nodes. Total deployed = 3 x 15 = 45 nodes.
3. Add rollout and maintenance margin of 10%: 45 x 1.1 = 49.5, so 51 nodes (17 per zone).
4. Compare with today: 36 nodes deployed. Gap = 15 nodes, decision date = peak date minus 2 weeks minus review time.

Cross-checks
- Database connection limit: 51 nodes x 20 connections = 1,020; the database allows 1,000. This is the real limit, so raise the pool ceiling or add a proxy before ordering nodes.
- Quota: confirm the instance quota in each zone is at least 17 more.

Outcome statement
"We need 51 nodes by the peak date. The binding constraint is database connections, not compute. Decision needed by <date>."
