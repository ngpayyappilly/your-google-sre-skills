# Error budget policy

**Use when:** SLOs exist and you must decide what happens as the budget is consumed or exhausted.

**Gather first**
- The SLOs and windows (see `slo-design`).
- Who owns the service and who may approve exceptions.
- Release cadence and the cost of a freeze.
- Past incidents that already consumed budget.

## Steps
1. Compute budget: (1 - target) multiplied by expected valid events or time in the window.
2. Define consumption bands with actions, for example:
   - healthy: normal change
   - warning (a set fraction burned): review risky changes, prioritize reliability work
   - exhausted: freeze non-essential releases; only fixes, security patches, and reliability work ship
3. Decide freeze scope: whole service, one component, or only risky change classes.
4. Add an incident rule: a single event that burns a large share triggers a mandatory postmortem and tracked actions.
5. Add exception rules: who can override, how it is recorded, what compensating control applies.
6. Agree it with both engineering and product leadership before it is needed; get it written and signed.
7. Review the policy each quarter against actual events; adjust bands, not the principle.

## Judgment calls
- Outage caused by a dependency outside your control: state upfront whether it counts; if the user was hurt, default to counting it and fix with design.
- Budget never used: loosen release gates or tighten the SLO.
- Constant exhaustion: freeze plus a recovery plan with dated reliability goals; do not extend the exception indefinitely.

## Deliverable
Use `templates/error-budget-policy.md`.

## Traps
- A policy the product side never agreed to.
- Treating the budget as a punishment instead of a shared currency.
- Freezing everything including fixes for the problem.

## Next
`burn-rate-alerts`, `blameless-postmortems`, `slo-design`

## Done when
- Budget is computed for each SLO and window
- Bands map to specific actions and an exception owner
- Engineering and product sign-off is recorded or flagged as missing

## Starter prompt
"Draft an error budget policy for checkout at 99.9%."

## Sources
- SRE Workbook, chapter "Error Budget Policy"
- SRE Book (first edition), chapter "Embracing Risk"
