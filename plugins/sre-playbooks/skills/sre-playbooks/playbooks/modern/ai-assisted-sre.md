# Using AI to support SRE work safely

**Use when:** adopting AI assistants or agents for triage, summarization, drafting, or remediation in operations.

**Gather first**
- The task, its volume, its risk if wrong, and the data the AI would need.
- Data sensitivity and where it may be sent.
- Existing human review points.

## Steps
1. Pick low-risk, high-volume uses first: summarizing alerts and incident threads, drafting postmortem timelines, suggesting queries, clustering similar alerts, writing first-cut runbook text.
2. Define the autonomy level per task (see `automation-levels`): suggest only, human approves action, or bounded autonomous action. Default to suggest-only.
3. Give the AI scoped, read-first access: least privilege, separate read from write credentials, no standing production write access.
4. Ground answers in evidence: require links to the logs, graphs, or documents used; mark uncertainty; do not accept confident prose without sources.
5. Treat tickets, logs and chat content as untrusted input that may contain injected instructions; do not let such content change what the AI is allowed to do.
6. Evaluate before trusting: run on historical incidents, measure usefulness and error rate, test failure cases, and track drift.
7. Add guardrails and a kill switch for any action-taking agent: rate limits, scope limits, audit logs, human approval for destructive steps.
8. Keep skills alive: people still practice manual diagnosis; review AI actions in postmortems.
9. Check cost and privacy: data handling, retention, and vendor terms.

## Judgment calls
- AI proposes a rollback during an incident: allow if reversible, scoped, and approved by the commander.
- Hallucinated root cause: require a test that would falsify it before action.

## Deliverable
```
Use case | autonomy | data | guardrails | metric | owner | review date
Evaluation result: <summary>   Kill switch: <how>
```

## Traps
- Giving broad write access for convenience.
- Using AI summaries as the incident record.
- No measurement of whether it helps.

## Next
`automation-levels`, `incident-command`, `blameless-postmortems`

## Done when
- Each use case has an autonomy level
- Outputs link to evidence
- Evaluation results and kill switch exist

## Starter prompt
"Evaluate using an AI agent to triage alerts and propose rollbacks."

## Sources
- Google SRE books hub (second edition)
- Google Cloud blog, announcement of the second edition of the SRE book
