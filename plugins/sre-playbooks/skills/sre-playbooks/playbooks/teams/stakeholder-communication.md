# Communication and collaboration for SRE

**Use when:** aligning with product, leadership, customers, or other engineering teams about reliability.

**Gather first**
- The audience, their goals and constraints, and the decision needed.
- Data that supports your point.

## Steps
1. Start with the decision and the stakes; state what you need from the reader and by when.
2. Translate technical risk into business terms: user impact, cost, time, and options with tradeoffs.
3. Use shared artifacts: SLOs and budgets give a neutral language for prioritization.
4. Keep status communication regular and predictable: a short, consistent format; highlight changes, risks, decisions needed.
5. In disagreements, separate facts, interpretations, and preferences; look for the shared goal and propose experiments to resolve uncertainty.
6. Collaborate across teams through clear interfaces: ownership docs, escalation paths, joint reviews, and reliable handoffs.
7. Write well: lead with the conclusion, use plain language, avoid unexplained jargon, link evidence.
8. Close loops: confirm decisions, record them, and follow up on actions.

## Judgment calls
- Bad news: deliver early, with facts, impact, mitigation, and next steps.
- Audience mixes experts and non-experts: put a summary at the top and details beneath.

## Deliverable
```
Audience: <who>   Decision needed: <what/when>
Message (3 lines): <text>   Options: <A/B with tradeoffs>   Evidence: <links>
```

## Traps
- Status updates that bury the ask.
- Using fear instead of data.

## Next
`reliability-business-case`, `production-review-meetings`, `sre-culture`

## Done when
- Ask and deadline are in the first lines
- Business impact stated in plain terms
- Options and tradeoffs shown

## Starter prompt
"Help me write a note asking product to pause launches until reliability recovers."

## Sources
- SRE Book (first edition), chapter "Communication and Collaboration in SRE"
