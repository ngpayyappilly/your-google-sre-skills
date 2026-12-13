# SRE organization structures

**Use when:** deciding how SRE should be organized relative to product and platform teams.

**Gather first**
- Number of services, teams, and criticality tiers.
- Skills available, geographic spread, culture of ownership.

## Steps
1. List options: a central SRE team supporting many services; SREs embedded in product teams; a hybrid with a central platform group plus embedded consultants; a consulting model that engages temporarily.
2. Compare on: consistency of practice, depth of service knowledge, scaling with service count, career paths, ability to say no, and operational cost.
3. Match to context: small organizations often start with a small central team; large organizations with many critical services benefit from embedded or hybrid models supported by a strong platform.
4. Define interfaces: ownership boundaries, escalation, shared tooling, standards, and who sets the reliability bar.
5. Decide the support tiers: full pager ownership for the most critical services, consulting for others, self-service for the rest.
6. Plan for evolution: team lifecycle stages from forming to mature; revisit structure as scale changes.
7. Establish governance: reviews, rotation between teams to spread knowledge, community of practice.

## Judgment calls
- SRE is a bottleneck: shift to enablement, self-service, and consulting for lower tiers.
- Embedded SRE isolated: add a community and rotation to avoid drift.

## Deliverable
```
Chosen model: <name>  Why: <reasons>  Service tiers: <table>
Interfaces: <list>   Revisit date: <date>
```

## Traps
- Copying another company's structure.
- SRE as a ticket-handling ops team.

## Next
`engagement-lifecycle`, `sre-primer`, `change-adoption`

## Done when
- Options compared on stated criteria
- Interfaces and tiers defined
- Revisit date set

## Starter prompt
"Should SRE be central, embedded, or hybrid for 60 services?"

## Sources
- SRE Workbook, chapter "SRE Team Lifecycles"
- SRE Workbook, chapter "How SRE Relates to DevOps"
