# Composing SLOs across dependencies

**Use when:** a journey crosses several services, a vendor, or a shared platform, and you must know what is achievable.

**Gather first**
- The call path for the journey, hard versus soft dependencies at each hop.
- Each dependency's measured or published reliability.
- Retry, fallback, cache, and degrade behavior at each hop.

## Steps
1. Draw the request path and mark each dependency as hard (failure fails the request), soft (degrades), or optional.
2. For serial hard dependencies, multiply availabilities. Example: three hard hops at 99.9% give roughly 99.7%.
3. For redundant, independent paths, combine failure probabilities: failure is the product of each path's failure probability. Verify independence; shared control planes, regions, or configs break it.
4. Adjust for mitigations: caching, retries with budgets, static fallbacks, and async decoupling raise the effective number only if they are tested.
5. Compare the composed number with the journey target. If lower, choose: improve the dependency, remove it from the hard path, add a fallback, or lower the target.
6. Allocate sub-budgets to dependencies and write them into the dependency's SLO agreement.
7. Re-check when topology changes.

## Judgment calls
- Dependency has no SLO: measure it from the caller's side and treat that as its number.
- Many soft dependencies: model the probability that several fail together, not just each alone.
- Vendor SLA is a credit schedule, not engineering evidence; see `cloud-shared-responsibility`.

## Deliverable
```
Path: A -> B -> C (hard) ; D (soft, fallback X)
Composed estimate: <x%> (assumptions)
Gap to target: <delta>   Chosen fix: <option>
```

## Traps
- Assuming independence across regions that share one deployment pipeline.
- Counting retries as free reliability when they amplify load.
- Forgetting your own service's contribution.

## Next
`availability-arithmetic`, `resilience-design`, `cascade-breaking`

## Done when
- Hard, soft, and optional dependencies are marked
- Composed estimate shows the arithmetic and independence assumption
- A decision is stated: improve, decouple, add fallback, or lower target

## Starter prompt
"Our journey calls four services at 99.9% each. What can we promise?"

## Sources
- SRE Workbook, chapter "Implementing SLOs"
- SRE Book (first edition), chapter "Service Level Objectives"
