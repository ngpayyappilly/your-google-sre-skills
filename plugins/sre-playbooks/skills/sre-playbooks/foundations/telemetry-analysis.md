# Reading telemetry correctly

Where the data is stored does not decide what it means. Check the signal's kind, units, population, and sampling before you aggregate or conclude.

## Signal cheat sheet
| Signal | Do | Common errors |
|---|---|---|
| Unstructured logs | Sample first; confirm timestamp format and multi-line handling; then count | Treating a keyword as an event type; stack traces counted many times; no logs read as no events |
| Structured logs | Use typed fields; distinguish null from missing; use request or trace IDs | Schema drift; numbers stored as strings; duplicates |
| Metrics | Know type (counter, gauge, histogram), unit, temporality, and label set | Averaging percentiles; summing gauges over time; ignoring counter resets; missing treated as zero |
| Traces | Check span kind, sampling, and links; compare like with like | Span count taken as request count; child durations summed; sampled data treated as unbiased |
| Events | Separate occurrence time from observation time; deduplicate | Event count taken as incident count; out-of-order delivery |
| Profiles | Note sample type and unit | Treating hotspots as exact request timing |
| Topology, config, inventory | Compare desired with observed; check freshness | Declared dependency treated as live traffic; absence of data treated as absence of the resource |

## Metric rules
1. Rate of a cumulative counter must be reset-aware. Do not differentiate data that is already a delta.
2. Error ratio = sum of errors divided by sum of valid requests, aggregated over the same population first. Zero denominator means no traffic, not 0 percent errors.
3. Quantiles: aggregate histogram buckets (same boundaries, same temporality) and then compute the quantile. Never average pre-computed p95 or p99 values across series.
4. Check unit and population match before dividing or joining. A join on labels that multiplies series silently inflates results.
5. Include the data resolution and any gaps, truncated responses, or warnings from the backend alongside the result.

## Trace rules
1. Know the sampling method (head, tail, adaptive) before saying anything about rates or populations.
2. End-to-end latency is measured at the boundary of interest, not by adding child spans.
3. Use critical-path claims only when timing and parent-child relations support them; distinguish inclusive from exclusive time.

## Query protocol
1. State the question, the user population, and the time window.
2. Pick the signal that can answer it.
3. Inspect schema and a few samples; note limits.
4. Define the query: units, filters, grouping, numerator, denominator.
5. Run a bounded read.
6. Validate: completeness, time alignment, sampling, gaps, duplicates.
7. Correlate using stable identifiers (service, trace, deploy, change ID) and aligned clocks.
8. Report findings, uncertainty, and competing explanations.

## Quick sanity checks
- Does the sum of parts equal the whole?
- Does the metric move when the known event happened?
- Is the denominator large enough for the percentage to mean anything?
- Would a different window or sampling change the answer?
