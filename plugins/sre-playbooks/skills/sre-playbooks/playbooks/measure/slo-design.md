# SLI and SLO design from user journeys

**Format:** worked example in `examples/slo-walkthrough.md`; telemetry pitfalls in `foundations/telemetry-analysis.md`.

**Use when:** creating or revising SLIs and SLOs, writing an SLO document, or deciding what to measure.

**Gather first (ask; do not guess)**
- The top user journeys, in the owner's words (login, search, checkout, upload, report).
- Where each journey can be observed: edge, client, service, pipeline output.
- Existing data: request logs, load balancer metrics, synthetic probes, support tickets.
- Who consumes the SLO and what decision it should drive.
If journeys are missing, stop and interview the owner. Never derive SLIs from service names alone.

## Steps
1. For each journey, pick the quality dimension that matters: availability, latency, freshness, correctness, completeness, durability.
2. Express every SLI as a ratio: good events divided by valid events, giving 0 to 100 percent.
3. Define "valid": which events count at all. Exclude health checks, known-bad client requests, and synthetic noise explicitly.
4. Define "good": a request that succeeded and was fast enough, or data fresh enough. Use a threshold from user expectation, not from current p50.
5. Choose the measurement point closest to the user that you can trust. Note blind spots (client-side failures, requests that never reached you).
6. Pull 4 weeks or more of history; compute current attainment per SLI.
7. Set an initial target near what the system already achieves and users tolerate; tighten later with evidence. Choose a window (rolling 28 or 30 days is a common default).
8. Write the SLO document: journey, SLI spec, measurement, target, window, exclusions, owners, review cadence, known caveats.
9. Hand off to `error-budget-rules` and `burn-rate-alerts`.

## Judgment calls
- Latency: use a percentile threshold pair (for example most requests under a fast bound, nearly all under a slow bound), not an average.
- Low traffic: ratios are noisy; lengthen the window or add synthetic probes and say so.
- Batch or pipeline: measure freshness and completeness, see `data-pipeline-slos`.
- Per-customer experience differs sharply: add per-tenant or per-segment views so large customers cannot hide failures.

## SLI menu by system type
| System | Start with | Add when relevant |
|---|---|---|
| Request-driven (API, web) | Availability and latency of valid requests at the edge | Correctness checks, per-tenant views |
| Pipeline or batch | Freshness, completeness | Correctness by reconciliation, throughput |
| Storage | Availability, durability (probability data is readable), latency | Restore time, integrity scan results |
| Streaming | End-to-end lag, delivery success | Ordering, duplicate rate |
| Client or mobile | Crash-free sessions, successful actions measured on the client | Startup time |
| ML serving | Availability, latency, error rate | Quality proxy, model freshness |

Interview questions for each journey: What does a user do? What does failure look like to them? How would you know it happened without a complaint? How bad can it get before they leave? Who else depends on it?

See `examples/slo-walkthrough.md` for a finished example.

## Deliverable
Use `templates/slo-document.md`.

## Traps
- SLIs that are resource metrics (CPU, queue depth) rather than user outcomes.
- Counting retries of one user action as separate failures, or hiding them entirely.
- A target nobody has ever checked against history.
- Too many SLOs; two to four per journey is plenty.

## Next
`error-budget-rules`, `burn-rate-alerts`, `slo-composition`, `availability-arithmetic`

## Done when
- Journeys came from the owner, not from guesses
- Every SLI has valid and good definitions and a measurement point
- Targets are checked against at least 4 weeks of history or the gap is flagged

## Starter prompt
"Design SLIs and SLOs for our upload API. Interview me first."

## Sources
- SRE Book (first edition), chapter "Service Level Objectives"
- SRE Workbook, chapter "Implementing SLOs"
- SRE Workbook, chapter "Example SLO Document"
