# Production review meetings

**Use when:** running a regular service review so reliability stays visible and decisions get made.

**Gather first**
- The service list, owners, and attendees.
- Data sources for SLOs, incidents, capacity, and changes.

## Steps
1. Set cadence and ownership: weekly or biweekly, a rotating presenter, a prepared document, a timekeeper.
2. Standard agenda, data first:
   - SLO status and budget consumption since the last review
   - incidents and near misses with action status
   - paging and ticket load, top noisy alerts
   - upcoming changes and risks (launches, migrations, freezes)
   - capacity and cost signals
   - decisions and follow-ups
3. Share the document beforehand; spend meeting time on discussion and decisions, not reading.
4. Record decisions and action items with owners and dates; review overdue ones first.
5. Escalate cross-team blockers to the right level during the meeting.
6. Rotate attendees to spread knowledge; invite dependencies when relevant.
7. Review the meeting itself periodically: is it still useful, are the right people present?

## Judgment calls
- Nothing happened: shorten; skipping occasionally is better than ritual.
- Same issues recur without progress: ask what is blocking and who can unblock.

## Deliverable
```
Date: <d>  Attendees: <list>
SLO table: <service | target | actual | budget left>
Decisions: <list>   Actions: <owner | due>
```

## Traps
- Status theater.
- No follow-through on actions.

## Next
`outage-trends`, `error-budget-rules`, `stakeholder-communication`

## Done when
- Agenda is data first
- Actions have owners and dates
- Overdue actions reviewed first

## Starter prompt
"Set up a weekly production review for our service group."

## Sources
- SRE Book (first edition), chapter "Lessons Learned from Other Industries"
- SRE Workbook, chapter "SLO Engineering Case Studies"
