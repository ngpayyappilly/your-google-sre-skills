# Data pipeline reliability

**Use when:** batch or streaming pipelines feed products, analytics, or ML, and you need SLOs and operational discipline for them.

**Gather first**
- Pipeline stages, schedules, sources, sinks, and consumers.
- What consumers need: how fresh, how complete, how correct.
- Failure history: late data, partial data, duplicates, schema drift.

## Steps
1. Define SLIs by consumer need:
   - freshness: age of the newest data available, or time from source event to availability
   - completeness: fraction of expected records or partitions delivered
   - correctness: fraction passing validation, reconciliation to source totals
   - throughput or lag for streams
2. Set targets per dataset tier; tier the pipelines so critical ones get more rigor.
3. Instrument every stage with record counts, lag, error counts, and schema checks; publish dataset-level health.
4. Make jobs idempotent and restartable, with checkpoints; allow reprocessing of a bounded window.
5. Handle bad data deliberately: quarantine, dead-letter queues, alerting on volume of rejects.
6. Manage dependencies and schedules: avoid thundering starts, add backpressure, and detect upstream lateness explicitly.
7. Alert on SLI burn (freshness slipping) rather than job failure alone; failures that self-retry successfully need no page.
8. Plan backfills and replays with capacity and consumer impact reviewed.
9. Version and test schemas; require compatibility checks before changes.

## Judgment calls
- Consumers differ in need: provide tiers or separate outputs rather than one compromise.
- A job "succeeded" with zero rows: treat as failure unless zero is legitimate.

## Deliverable
```
Dataset | consumer | freshness | completeness | correctness | owner
Alerts: <rules>   Backfill procedure: <link>
```

## Traps
- Measuring job exit codes instead of data quality.
- Silent partial output.
- Unbounded reprocessing swamping production.

## Next
`slo-design`, `data-durability`, `telemetry-and-signals`

## Done when
- Freshness, completeness, correctness SLIs exist where relevant
- Zero-row success is handled
- Backfill procedure exists

## Starter prompt
"Define SLOs for our nightly revenue pipeline."

## Sources
- SRE Book (first edition), chapter "Data Processing Pipelines"
- SRE Workbook, chapter "Data Processing Pipelines"
