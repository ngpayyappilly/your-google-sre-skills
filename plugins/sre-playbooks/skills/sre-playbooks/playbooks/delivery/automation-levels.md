# Automation with safe autonomy

**Use when:** replacing manual operations with automation, or deciding how much authority automated systems should have.

**Gather first**
- The operation, its frequency, risk, reversibility, and current manual procedure.
- Failure history of this operation.

## Steps
1. Document the manual procedure first; fix it before encoding it.
2. Define the autonomy ladder and pick a rung: 
   - L0 manual
   - L1 tool assists, human runs each step
   - L2 tool proposes, human approves
   - L3 tool acts within narrow limits, human monitors
   - L4 tool acts broadly with audit and automatic rollback
   Move up only with evidence.
3. Start in shadow mode: the automation decides but does not act; compare to human decisions and measure disagreements.
4. Add guardrails: rate limits, maximum scope per action, health checks before and after each step, automatic halt when error signals appear.
5. Provide a kill switch that is simple, tested, and available to on-call without special access.
6. Make operations idempotent and resumable; log every action with reason and actor.
7. Plan for failure of the automation itself: monitoring, alerts, manual fallback, and periodic manual practice so skills do not decay.
8. Review results regularly and re-justify the autonomy level.

## Judgment calls
- Destructive or irreversible actions: keep a human approval unless proven safe and tightly bounded.
- Automation that fights humans (for example reverting manual fixes): add a coordination signal and clear precedence.

## Deliverable
```
Operation: <name>  Level: <Lx>  Guardrails: <list>
Shadow results: <agreement %>   Kill switch: <how>   Review date: <date>
```

## Traps
- Automating before understanding.
- Unbounded blast radius.
- Losing the ability to operate manually.

## Next
`toil-reduction`, `ai-assisted-sre`, `platform-guardrails`

## Done when
- Autonomy level is chosen and justified
- Shadow-mode results exist before acting
- Kill switch and manual fallback documented

## Starter prompt
"We want auto-remediation for node failures. What level is safe?"

## Sources
- SRE Book (first edition), chapter "The Evolution of Automation at Google"
- SRE Book (first edition), chapter "Eliminating Toil"
