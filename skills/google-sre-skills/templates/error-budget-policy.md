# Error budget policy: <service>

Approved by: <engineering lead>, <product lead>   Date:   Review: quarterly

## Scope
SLOs covered and the windows used.

## Consumption bands
| Band | Budget consumed (window) | Required actions |
|---|---|---|
| Healthy | below warning level | normal change cadence |
| Warning | <x>% | extra review for risky changes; reliability work prioritized |
| Exhausted | 100% | freeze non-essential releases; fixes, security patches and reliability work only |

## Single-event rule
An event consuming more than <y>% of budget requires a postmortem with tracked actions.

## Exceptions
Who may approve, how recorded, compensating controls.

## Outside-control events
How dependency or provider incidents are counted.

## Recovery
Exit criteria from freeze, with dated reliability goals if exhaustion repeats.

## Escalation
Who decides when engineering and product disagree.
