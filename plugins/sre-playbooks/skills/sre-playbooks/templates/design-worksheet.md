# Quantitative design worksheet: <system>

## Requirements (numbers)
Peak QPS / average QPS | payload size | read:write | storage per entity | retention | growth per year | latency target | availability target | regions

## Assumptions and uncertainty (low / expected / high)

## Initial design
Components, data flow.

## Resource arithmetic
Compute: QPS / per-node capacity = nodes (+ headroom)
Storage: entities x size x replication x retention
Network: payload x QPS per link
Connections / locks / quotas

## First bottleneck
Which resource, at what load, when it hits.

## Iterations
| Change | Bottleneck removed | New bottleneck | Cost / complexity added |
|---|---|---|---|

## Failure analysis
Loss of node / zone / region: capacity left, consistency behavior, recovery time, availability estimate.

## Operations
Deploy, rollback, schema change, backup/restore, observability, on-call load.

## Cost estimate and alternatives

## Risks, validation experiments, and what would change the design
