# Monitoring and observability design

**Use when:** designing dashboards and telemetry, choosing signals, or controlling telemetry cost and quality.

**Gather first**
- The SLOs and top journeys.
- Current tooling and data volumes; budget for telemetry.
- Who debugs with it and during what kinds of incidents.

## Steps
1. Start from questions: is it broken, what is broken, why. Monitoring answers the first two for known failure modes; observability helps the third for unknown ones.
2. Instrument the four golden signals per service: latency (separating successes from errors), traffic, errors, saturation.
3. Add SLI-grade metrics measured at the user-facing edge, plus per-dependency client-side views.
4. Use the three signal types for different jobs: metrics for trends and alerts, logs for detail of events, traces for cross-service paths. Link them with shared identifiers.
5. Standardize names, labels, units, and units of time. Control label cardinality; unbounded labels blow up cost.
6. Build layered dashboards: journey overview, service detail, dependency view, and a diagnostic page per known failure mode.
7. Sample and retain deliberately: keep errors and slow traces, downsample the rest; set retention by use.
8. Test the telemetry: kill a dependency in staging and check it shows up where expected.
9. Review cost: top series, top log producers; drop what no one reads.

Before drawing conclusions from any signal, follow `foundations/telemetry-analysis.md` (counter resets, percentile aggregation, sampling bias, missing versus zero).

## Judgment calls
- Whitebox versus blackbox: use both; probes catch what internals cannot see, internals explain.
- Debug logs at scale: keep short-lived and sampled.
- Pick a vendor-neutral instrumentation standard so backends can change.

## Deliverable
```
Journey signals: <list>   Service signals: <list>
Correlation keys: <ids>   Retention: <by class>   Cost owner: <name>
```

## Traps
- Averages hiding tail latency.
- Dashboards nobody opens during incidents.
- Alerts built on whatever metric happens to exist.

## Next
`burn-rate-alerts`, `alert-pruning`, `anomaly-baselines`

## Done when
- Golden signals exist per service and an edge SLI exists per journey
- Label cardinality and retention have owners
- A failure test shows the telemetry catches it

## Starter prompt
"Review our monitoring for the order service and tell me what is missing."

## Sources
- SRE Book (first edition), chapter "Monitoring Distributed Systems"
- SRE Workbook, chapter "Monitoring"
