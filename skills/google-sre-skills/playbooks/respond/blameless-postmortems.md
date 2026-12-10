# Blameless postmortems

**Use when:** after an incident or near miss, you need a learning document and follow-up that actually gets done.

**Gather first**
- Incident timeline from logs, chat, and the state document.
- Impact data: duration, users, requests, budget consumed.
- Participants who can describe what they saw and why they acted.

## Steps
1. Decide that one is needed: user-visible impact above a threshold, data loss, manual intervention, or a notable near miss. Agree the threshold upfront.
2. Assign an owner and a due date (days, not weeks) and give them time to write.
3. Build the timeline in UTC: detection, escalation, key decisions, mitigation, resolution. Mark what responders knew at each point.
4. Quantify impact and the share of error budget consumed.
5. Analyze contributing factors, not a single root cause: triggers, latent conditions, gaps in detection, mitigation, communication, and process. Ask "how did this make sense at the time?" rather than "who did it?"
6. Note what went well and where luck helped.
7. Write action items: each with an owner, priority, due date, a verifiable outcome, and a tracker link. Favor changes that remove the failure class over reminders to be careful.
8. Review the draft in a meeting with participants; publish widely; revisit action completion on a schedule.
9. Feed tags and findings into `outage-trends`.

A finished sample is in `examples/postmortem-sample.md`; the live-incident counterpart is `examples/incident-state-sample.md`.

## Judgment calls
- Human error appears: ask what let a reasonable person make that action possible and what guardrail was missing.
- Too many actions: rank, keep the few that reduce recurrence or detection time most, and schedule the rest honestly.
- Sensitive incident: restrict distribution but keep the learning.

## Deliverable
Use `templates/postmortem.md`.

## Traps
- Naming individuals as the cause.
- Actions like "be more careful" or "add more monitoring" without specifics.
- Writing it, then never reading it again.

## Next
`outage-trends`, `error-budget-rules`, `systems-safety-analysis`

## Done when
- Timeline is in UTC and shows what responders knew
- Contributing factors are systemic, none name individuals as cause
- Every follow-up has owner, date, and verification

## Starter prompt
"Write a postmortem from this timeline and chat export."

## Sources
- https://sre.google/sre-book/postmortem-culture/
- https://sre.google/workbook/postmortem-culture/
- https://sre.google/workbook/postmortem-analysis/
