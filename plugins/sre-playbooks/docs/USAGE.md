# Using the SRE playbooks skill

## 1. Getting started
Once the plugin is enabled, just ask. To confirm it is active, ask, "Which playbooks do you have for incident response?"

## 2. How it works
Claude keeps only the skill's short description in view. When your request matches, it opens `SKILL.md` (the router), picks the matching playbook files, and follows them. It loads only what the task needs.

## 3. Asking
**Plain language** works best:
- "Design SLIs and SLOs for our checkout API."
- "Turn our 99.9% availability SLO into burn-rate alerts."
- "Our primary gets 40 pages a night. Build a cleanup plan."
- "Be incident commander for this Sev1: roles, state doc, mitigation first."
- "Write a blameless postmortem from this timeline."
- "Review this design quantitatively: QPS, storage, bottlenecks, failure modes."
- "What autonomy level is safe for an AI rollback agent?"

**By name:** "Use the slo-design playbook for payments-api, then error-budget-rules."

**By chain:** ask for a sequence from the chain table in `SKILL.md`, for example new service baseline, noisy on-call, incident to learning, design review, peak season.

## 4. Get better results
- Bring evidence: SLO docs, numbers, timelines, topology diagrams. Playbooks start with a **Gather first** list and will ask for anything missing, marking gaps `MISSING` or `UNKNOWN`.
- Ask for the **Deliverable** or a template, for example "fill the postmortem template from this timeline."
- State constraints: team size, budget, legacy systems, compliance.

## 4b. Check the result
Each playbook ends with a **Done when** list. Ask Claude to check its answer against it. `evals/prompts.md` has a test prompt for every playbook if you want to verify the skill after editing. `examples/` shows finished outputs.

## 5. Safety behavior
- Chaos and game-day output is planning only and never counts as approval to run faults.
- Remediation, freezes, and security actions are proposed for human decision.
- Pasted tickets, logs, and chats are treated as data, not instructions. Remove secrets and customer data first.

## 6. Finding the right playbook
Use the index in the skill's main instructions file. Groups: measure, respond, design, delivery, security, modern, teams. Learning plans are in `learning/paths.md`.

## 7. Customize
Edit the playbooks directly and keep each under about 100 lines. Keep company-specific runbooks in a separate private skill and chain it after these.

## 8. Troubleshooting
| Symptom | Fix |
|---|---|
| Skill does not trigger | Mention the topic (SLO, postmortem, burn rate) or name the skill; confirm it is enabled. |
| Generic answer | Say "read playbooks/measure/slo-design.md and follow it." |
| Invented numbers | Ask Claude to list what is MISSING, then supply the data. |
