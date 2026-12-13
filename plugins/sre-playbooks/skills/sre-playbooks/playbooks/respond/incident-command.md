# Incident management with clear roles

**Use when:** an incident needs coordination across people or teams.

**Gather first**
- Severity and user impact; start time.
- Who is already involved; available responders.
- The communication channel and the incident document (see `templates/incident-state.md`).

## Steps
1. Declare: name the incident, severity, and a single channel. Declaring early is cheap; late is expensive.
2. Assign roles explicitly and out loud:
   - incident commander: owns the response, delegates, keeps the big picture, does not debug
   - operations lead: the only people changing production
   - communications lead: updates stakeholders and users on a fixed cadence
   - planning/scribe: keeps the timeline, tracks tasks and handoffs
   Small incidents may combine roles, but separate commander from hands-on work as soon as there is doubt.
3. Set an update cadence (for example every 30 minutes for major incidents) and keep it even with no news.
4. Prioritize: stop the bleeding, then preserve evidence, then find cause. Keep options reversible.
5. Maintain a live state document: current status, impact, hypotheses, actions with owners, next update time.
6. Hand off formally: state the handoff aloud, brief the new commander, confirm acceptance.
7. Escalate on triggers: severity grows, time exceeds a threshold, needed expertise missing.
8. Close: verify recovery with the user-facing metric, announce resolution, schedule the postmortem, assign an owner.

### Severity guide (adapt to your organization)
| Level | Typical meaning | Response |
|---|---|---|
| 1 | Major outage or data loss; many users or core revenue | Full roles, executive and customer comms, updates every 30 minutes or sooner |
| 2 | Serious degradation for a meaningful share of users | Commander and operations lead, updates hourly |
| 3 | Limited impact or workaround exists | Single owner, ticket-level follow-up |
Raise the level when impact grows or the cause is unclear after a set time; lowering needs the commander's call.

## Judgment calls
- Commander is also the expert: hand command to someone else and let them work as operations lead.
- Customer-facing silence is hurting trust: publish a holding statement with what is known and when the next update arrives.

## Deliverable
Use `templates/incident-state.md`.

## Traps
- Everyone debugging, nobody coordinating.
- Duplicate changes to production without a log.
- Dropping updates once a mitigation is "probably working".

## Next
`first-response`, `blameless-postmortems`, `org-crisis`

## Done when
- Roles are assigned by name
- Update cadence is set and kept
- A state document exists and handoffs are explicit

## Starter prompt
"Be my incident commander for a severity 1 login outage."

## Sources
- SRE Book (first edition), chapter "Managing Incidents"
- SRE Workbook, chapter "Incident Response"
