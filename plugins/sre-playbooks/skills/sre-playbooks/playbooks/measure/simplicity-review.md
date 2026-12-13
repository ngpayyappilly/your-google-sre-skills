# Simplicity review

**Use when:** a system or proposal feels hard to reason about, or you need to cut accidental complexity before it hurts reliability.

**Gather first**
- The design or code area, its change history, and incident history.
- How many people can explain it end to end.

## Steps
1. Separate essential complexity (the problem requires it) from accidental complexity (our choices created it).
2. Inventory: features, config options, code paths, dependencies, special cases, operational modes.
3. For each item ask: who uses it, what breaks if it is removed, how often is it exercised, who understands it?
4. Rank removal candidates by risk reduction per effort. Dead code and unused flags are first.
5. Prefer small, composable APIs and fewer moving parts; avoid configuration that doubles the test matrix.
6. Plan removal safely: deprecate, measure usage, warn, then delete, with rollback ready.
7. Add a simplicity check to design review: what can be left out, and what is the operational cost of each addition?
8. Track a few measures: lines of code, flag count, deployment modes, time to onboard.

## Judgment calls
- Complexity buys a real reliability gain (redundancy): keep it, but document and test the failure mode.
- Rarely used feature with one loud customer: price it or move it to a separate service.

## Deliverable
```
Removed/simplified: <items>   Kept (why): <items>
Risk of removal: <rating>   Rollback: <plan>
```

## Traps
- Rewrite fantasies; prefer incremental removal.
- Adding a flag to avoid a decision.

## Next
`resilience-design`, `config-safety`, `quantitative-design-review`

## Done when
- Essential and accidental complexity are separated
- Removal plans include rollback
- Kept complexity has a stated reason and test

## Starter prompt
"Review this service for accidental complexity; we have 40 feature flags."

## Sources
- SRE Book (first edition), chapter "Simplicity"
- SRE Workbook, chapter "Simplicity"
