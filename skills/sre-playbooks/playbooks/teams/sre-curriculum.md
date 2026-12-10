# Building an SRE learning plan

**Use when:** someone needs a structured path to learn SRE, or a team wants to upskill.

**Gather first (ask)**
- Current role and experience: development, operations, security, management.
- Goal: first SRE job, deeper practice, or leading an SRE function.
- Time available per week and the systems they work on.

## Steps
1. Choose a track from `learning/paths.md`: aspiring, practitioner, or leader.
2. Set a time-boxed plan (for example six weeks) with weekly themes, a reading list, a hands-on exercise, and an artifact to produce.
3. Anchor each week in their real system: apply concepts to a service they know.
4. Include practice, not just reading: write an SLO, run a tabletop incident, draft a postmortem, review an alert set, do a capacity estimate.
5. Add review points: a mentor or peer checks the artifacts and gives feedback.
6. Track progress and adjust pace; replace topics already known with deeper ones.
7. Finish with a capstone: a small reliability improvement shipped or proposed with data.

## Judgment calls
- Little time: pick the two highest-value themes (SLOs and incident response) first.
- Strong coder, little ops: emphasize operations, failure thinking, and on-call practice.

## Deliverable
```
Learner: <role>  Track: <name>  Weeks: <n>
Week | theme | reading | exercise | artifact
Capstone: <description>
```

## Traps
- Reading without producing.
- Skipping incident practice.

## Next
`sre-primer`, `sre-hiring-onboarding`, `change-adoption`

## Done when
- Track matches the learner's goal
- Each week has an artifact
- Capstone ships or is proposed with data

## Starter prompt
"Build a six-week SRE curriculum for a backend developer."

## Sources
- https://sre.google/books/
- https://sre.google/sre-book/table-of-contents/
- https://sre.google/workbook/table-of-contents/
