# Software engineering within SRE

**Use when:** deciding which engineering projects an SRE team should build and protecting time for them.

**Gather first**
- Team time breakdown: toil, interrupts, projects.
- Pain points ranked by cost and frequency.
- Customers of the tooling and their needs.

## Steps
1. List candidate projects from toil data, incident themes, and capacity or delivery bottlenecks.
2. Score each by reliability gain, hours returned, adoption likelihood, and cost; include maintenance burden over its lifetime.
3. Prefer investments that scale with the service count: self-service tools, automation of common operations, shared libraries, better defaults.
4. Start small and learn: prototype with one friendly customer, instrument adoption, and iterate before broad rollout.
5. Staff projects: dedicated owners, protected time, clear milestones, design reviews like product code.
6. Operate the tools as products: documentation, support path, deprecation policy, versioning.
7. Stop or hand off projects that stagnate; sunk cost is not a reason to continue.
8. Report outcomes: hours saved, incidents avoided, adoption.

## Judgment calls
- Build versus buy: buy commodity capability, build where your context creates unique leverage, and count integration and maintenance.
- Team lacks engineering time: use `ops-overload-rescue` first.

## Deliverable
```
Project | problem | benefit | cost | owner | milestone | adoption metric
Protected engineering time: <rule>
```

## Traps
- Building tools nobody asked for.
- Neglecting upkeep of tools already shipped.

## Next
`toil-reduction`, `automation-levels`, `platform-guardrails`

## Done when
- Projects are scored by benefit and lifetime cost
- Time is protected
- Success metrics defined

## Starter prompt
"Pick the top three SRE engineering projects from this toil list."

## Sources
- SRE Book (first edition), chapter "Software Engineering in SRE"
- SRE Book (first edition), chapter "The Evolution of Automation at Google"
