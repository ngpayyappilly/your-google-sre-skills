# Rescuing a team from operational overload

**Use when:** a team is drowning in tickets, pages, and interrupts and cannot do engineering work.

**Gather first**
- Time allocation data for a recent period.
- Top sources of load: pages, tickets, requests, manual tasks.
- Leadership support for pausing or redirecting work.

## Steps
1. Stabilize: declare an overload state, agree on a time-limited recovery period, and tell stakeholders what will slow down.
2. Measure: categorize load; identify the few sources that produce most of it.
3. Stop the bleeding: freeze new commitments, push back or hand back low-value work, temporarily return the pager for the worst service to the owning team if needed.
4. Create focus: dedicate a rotating person to interrupts so others can work; set office hours for requests.
5. Fix top causes with the quickest payoffs: noisy alerts, repeated tickets, flaky releases, missing self-service.
6. Add capacity where justified: temporary loan of engineers, contractors, or redirected headcount.
7. Protect recovery: enforce load caps, vacations, and review progress weekly with leadership.
8. Exit criteria: load below the target for several weeks; then restore commitments gradually and keep a guard on intake.

## Judgment calls
- Leadership refuses to reduce scope: present data on risk, attrition, and delayed projects; ask for an explicit decision.
- A single expert absorbs everything: spread knowledge through pairing and runbooks.

## Deliverable
```
Baseline load: <numbers>   Top sources: <list>
Actions + owners: <list>   Exit criteria: <metrics>   Review cadence: <weekly>
```

## Traps
- Adding more process while people drown.
- Declaring victory early.

## Next
`toil-reduction`, `alert-pruning`, `oncall-health`

## Done when
- Load measured and top sources found
- Intake frozen or limited with sponsor agreement
- Exit criteria are numbers

## Starter prompt
"My team is drowning in tickets and pages. Make a recovery plan."

## Sources
- SRE Book (first edition), chapter "Dealing with Interrupts"
- SRE Book (first edition), chapter "Eliminating Toil"
