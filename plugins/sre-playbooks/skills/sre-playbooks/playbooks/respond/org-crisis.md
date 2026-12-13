# Organization-wide crisis management

**Use when:** an event spans many teams or the business: major multi-service outage, data exposure, loss of a region or vendor, or simultaneous security and availability impact.

**Gather first**
- Scope, affected customers, legal or regulatory duties, current response structure.
- Decision makers and their availability.

## Steps
1. Activate a crisis structure above individual incident teams: a crisis lead, a technical lead, a communications lead, and a legal or compliance contact when needed.
2. Establish a command channel and a decisions log; limit access to people with a role to keep noise low.
3. Define objectives in order: protect people and data, restore critical services, preserve evidence, communicate truthfully.
4. Run parallel workstreams with named owners and a shared state page. The crisis lead resolves conflicts and priorities.
5. Prepare communications early: internal updates, customer notices, regulator or partner notices with approved wording. Verify facts before sending; correct promptly if wrong.
6. Plan for fatigue: shift rotation, relief for leads, food and rest, handoff briefings.
7. Expect out-of-band needs: alternative communication tools if the usual ones depend on the failing system.
8. Stand down in stages; keep a watch period; hold a debrief within days and a full review after.

## Judgment calls
- Competing priorities between security containment and availability: the lead decides explicitly and records the tradeoff.
- Unsure whether to disclose: involve legal early; default to timely, accurate, minimal-speculation notices.

## Deliverable
```
Crisis lead / tech lead / comms lead: <names>
Objectives (ordered): <list>   Workstreams: owner + status
Decisions log: time | decision | by whom | rationale
```

## Traps
- Debating at length while the system is down.
- Relying on tools that share the failure domain.
- Over-promising timelines.

## Next
`incident-command`, `security-incident-handling`, `disaster-readiness`

## Done when
- Crisis lead, technical lead, and communications lead are named
- Objectives are ordered and workstreams have owners
- A decisions log and fatigue plan exist

## Starter prompt
"A regional outage plus suspected data exposure is unfolding. Structure the response."

## Sources
- SRE Book (first edition), chapter "Managing Incidents"
- Building Secure and Reliable Systems (Google, free online edition)
