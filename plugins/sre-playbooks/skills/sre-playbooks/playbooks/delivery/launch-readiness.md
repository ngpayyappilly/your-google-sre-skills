# Reliable product launches

**Use when:** a new service, feature, or major change is going live and needs a readiness check with an abort plan.

**Gather first**
- Launch date, audience size, ramp plan.
- Architecture, dependencies, owners, SLOs.
- Capacity estimates and load test results.

## Steps
1. Classify the launch risk: new users, new traffic, new dependencies, data migration, regulatory exposure.
2. Run the checklist (`templates/launch-checklist.md`): architecture and dependencies, capacity and load test, failure handling and degrade modes, monitoring and alerts with runbooks, rollout and rollback, data protection and security review, support and communication, legal and compliance items.
3. Plan the ramp: internal, small percent, larger cohorts, with entry and exit criteria and hold points. Keep a switch to stop growth.
4. Verify capacity against the optimistic demand case; check quotas and downstream limits.
5. Name the launch commander, the abort decision owner, and the abort criteria in advance (metrics and thresholds).
6. Rehearse the rollback and the support path.
7. Hold the go or no-go review; record open risks with owners and acceptance.
8. During launch: staffed watch, regular status updates, ramp only while metrics hold.
9. After launch: review outcomes, update the checklist.

## Judgment calls
- Marketing date fixed and risk high: reduce scope, limit audience, or stage regions rather than waive checks.
- Dependency owners not engaged: block the launch on their capacity confirmation.

## Deliverable
Use `templates/launch-checklist.md`.

## Traps
- Launch without an abort owner.
- Testing at expected, not at surge, demand.
- Skipping the post-launch review.

## Next
`peak-season-readiness`, `canary-rollouts`, `capacity-planning`

## Done when
- Checklist complete with gaps owned
- Ramp plan with hold points
- Abort owner and criteria named

## Starter prompt
"We launch in two weeks. Run a launch readiness review."

## Sources
- SRE Book (first edition), chapter "Reliable Product Launches"
