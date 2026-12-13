# Quantitative design review (non-abstract large system design)

**Use when:** reviewing or creating a design where numbers matter: traffic, storage, bandwidth, latency, availability, cost.

**Gather first**
- Requirements: journeys, SLOs, data model, read/write mix, growth, geography.
- Constraints: budget, team size, existing platform, compliance.

## Steps
1. Restate requirements as numbers: peak and average QPS, payload sizes, storage per entity, retention, latency target, availability target.
2. Start with the simplest design that could work; compute resource needs by hand: requests per second divided by per-node capacity, storage times replication, network per link.
3. Find the first bottleneck and compute when it hits; note the dimension (CPU, disk, network, connections, a single hot key).
4. Evolve the design to remove that bottleneck: shard, cache, queue, replicate, add regions. Recompute each time.
5. Check failure: lose a node, a zone, a region; verify remaining capacity and consistency behavior; compute availability from component numbers.
6. Check operations: deployment, rollback, schema change, backup, on-call burden, observability.
7. Estimate cost and compare options; include the cost of complexity.
8. Record assumptions, risks, and what would invalidate the design; list experiments to validate cheaply.

## Judgment calls
- Numbers uncertain: compute low and high, design for the high, and plan measurement.
- Consistency versus availability: decide per operation, not per system.

## Deliverable
Use `templates/design-worksheet.md`.

## Traps
- Designing for the "web scale" you do not have.
- Forgetting write amplification and replication traffic.
- Ignoring the operational cost of the design.

## Next
`slo-composition`, `resilience-design`, `capacity-planning`, `simplicity-review`

## Done when
- Requirements are numeric
- First bottleneck is computed
- Failure of node, zone, region is analyzed with numbers

## Starter prompt
"Review this design with real numbers: 5k QPS, 2 TB/month growth."

## Sources
- SRE Workbook, chapter "Non-Abstract Large System Design"
- SRE Book (first edition), chapter "The Production Environment at Google"
