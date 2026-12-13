# Disaster planning and drills

**Use when:** preparing for loss of a datacenter, region, vendor, key people, or critical data; or reviewing recovery readiness.

**Gather first**
- Critical services and their recovery objectives.
- Dependencies for recovery itself: access, identity, secrets, tooling, networking, documentation.
- Previous drill results.

## Steps
1. Enumerate disaster scenarios by failure domain: site loss, region loss, provider outage, mass credential compromise, data corruption, key person unavailable, pandemic or travel disruption.
2. For each, define the target: what must be restored, in what order, within what time.
3. Prestage what recovery needs: access paths that do not depend on the failed system, offline copies of runbooks and contacts, break-glass credentials, spare capacity or fast provisioning, and a recovery sequence of dependencies.
4. Document the sequence as an executable runbook with checkpoints and verification steps.
5. Drill on a schedule: tabletop (talk through), simulation, then live failover where safe. Include a surprise element and the communication plan.
6. Time each drill; compare with targets; fix what was slower or failed; re-test.
7. Prepare the war room: roles, channel, equipment, decision authority, cadence.
8. After real events and drills, update the plan and track actions to closure.

## Judgment calls
- Cannot afford a full failover test: test components, rehearse the decision flow, and take smaller, well-bounded live steps.
- Recovery depends on the primary system's identity or secrets: create an independent path.

## Deliverable
```
Scenario | target time | runbook | last drill | result | gaps
Prestaged access: <list>   Next drill: <date>
```

## Traps
- A plan stored only on the failed system.
- Recovery order that deadlocks on circular dependencies.
- Plans never exercised.

## Next
`data-durability`, `org-crisis`, `peak-season-readiness`

## Done when
- Scenarios map to targets and runbooks
- Recovery does not depend on the failed system
- A drill is scheduled

## Starter prompt
"Create a disaster recovery plan for losing our primary region."

## Sources
- Building Secure and Reliable Systems (Google, free online edition)
- SRE Book (first edition), chapter "Data Integrity"
