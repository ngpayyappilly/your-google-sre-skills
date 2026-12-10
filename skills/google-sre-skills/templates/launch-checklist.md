# Launch readiness: <launch name>   Date: <d>   Commander: <name>   Abort owner: <name>

Mark each: OK / Gap (owner, date) / N/A

## Architecture and dependencies
- [ ] Diagram reviewed; hard dependencies listed with owners
- [ ] Dependency capacity and quotas confirmed for launch demand

## Capacity and performance
- [ ] Load test at optimistic demand; saturation point known
- [ ] Overload behavior: shed, throttle, degrade tested

## Reliability
- [ ] SLOs defined; alerts with runbooks; dashboards ready
- [ ] Failure handling and fallbacks exercised

## Rollout
- [ ] Ramp plan with hold points; stop-growth switch
- [ ] Rollback rehearsed; data/schema changes compatible both ways

## Data and security
- [ ] Backups and restore verified; privacy and security review done

## Operations
- [ ] On-call briefed; support and communications ready
- [ ] Abort criteria (metrics + thresholds) written and agreed

## Decision
GO / GO with conditions / NO-GO   Date/time   Open risks accepted by:
