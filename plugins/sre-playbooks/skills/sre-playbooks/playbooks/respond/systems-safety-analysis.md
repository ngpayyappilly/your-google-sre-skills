# Systems-theoretic safety analysis (STPA and CAST)

**Use when:** failures come from interactions among components, automation, and people rather than a single broken part; or you want to analyze a control loop (autoscaler, deploy system, failover manager) for hazards.

**Gather first (do not proceed without these)**
- The system boundary and the losses that matter (data loss, outage, safety, security breach).
- Control structure diagram or the means to draw one: who or what controls what.
- For CAST: the incident timeline and decisions with the information available at the time.

## Preparation inputs
- A one-sentence description of the system and what counts as a loss
- Who or what issues control actions (people, schedulers, autoscalers, deploy tools, failover managers) and what each can change
- What feedback each controller receives, how fresh, and how it can be wrong
- Past incidents involving unexpected automation or operator actions

## Example row (fictional autoscaler)
| Control action | Not provided when needed | Provided when unsafe | Wrong timing or order | Stopped too soon or too long |
|---|---|---|---|---|
| Scale up | No scale-up during surge because metric feed is delayed | Scale-up while database is already at connection limit, worsening overload | Scale-up lags the spike by several minutes | Scale-down halts mid-way leaving a mixed-version fleet |

## Steps (STPA, proactive)
1. Define losses and system-level hazards (states that could lead to a loss).
2. Model the control structure: controllers, controlled processes, control actions, feedback, and each controller's process model (its beliefs).
3. For each control action, ask when it could be unsafe in four ways: not provided when needed; provided when unsafe; provided too early, too late, or out of order; stopped too soon or applied too long.
4. For each unsafe control action, identify causal scenarios: wrong or stale process model, missing or delayed feedback, conflicting controllers, flawed algorithm, degraded actuator.
5. Derive requirements and design changes: add feedback, add interlocks, limit authority, change defaults, add monitoring of the belief itself.
6. Prioritize by severity and likelihood of the scenario given evidence.

## Steps (CAST, reactive)
1. Describe the loss and the system at the time.
2. For each controller involved, reconstruct its beliefs and why its action seemed reasonable.
3. Find flaws in the control structure, feedback, and coordination.
4. Recommend structural changes, not individual blame.

## Judgment calls
- Little evidence for the control structure: draw it as hypotheses and mark UNKNOWN; do not invent loops.
- Simple single-cause bug: skip this method; use a normal postmortem.

## Deliverable
```
Losses / hazards: <list>   Control structure: <diagram or list>
UCA table: action | not given | unsafe | wrong timing | wrong duration
Scenarios and requirements: <list with owners>
```

## Traps
- Component-failure thinking only.
- Drawing the structure you wish you had.
- Producing a giant table nobody acts on.

## Next
`blameless-postmortems`, `chaos-planning`, `resilience-design`

## Done when
- Losses and hazards are defined first
- Control structure is drawn from evidence, unknowns marked
- Unsafe control actions are examined in all four ways

## Starter prompt
"Analyze our autoscaler and deploy controller for hazardous control actions."

## Sources
- Google SRE books hub (second edition)
- MIT STPA Handbook (Leveson and Thomas) for the method itself
