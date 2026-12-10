# Example: peak readiness scorecard (fictional holiday sale)

Window: Nov 24 to Dec 2. Journey: checkout. Success metrics: checkout success 99.5%, p95 under 1.2 s, order queue lag under 60 s.

Demand: today 1x; last proven peak 3.5x; stress case 4.5x.

| Dependency | Limit or config | Live peak (last test) | Headroom | Owner | Status |
|---|---|---|---|---|---|
| Orders DB (primary) | 8,000 TPS before CPU > 80% | 6,100 TPS at 3.5x | 31% at 3.5x; about 2% at 4.5x (too thin) | Data team | Red at stress |
| Payment provider | 600 requests/s contracted | 540 at 3.5x (about 694 needed at 4.5x) | 11% at 3.5x; short at 4.5x | Payments | Yellow, Red at stress |
| Message bus | 24 partitions; consumers max 24 | 22 busy | 8% | Platform | Red: cannot add consumers |
| Cache tier | 90 GB, 82% used at 3.5x | | 18% | Platform | Yellow |
| Search | Tested to 5x | 2.1x | large | Search | Green |

Collision notes: checkout, inventory, and email all write to the same orders DB; raising all autoscaling floors together adds roughly 25% more connections at once.

Sequence: fix message bus partition ceiling and DB read offload first, then freeze (Nov 20), then raise service floors in two staggered steps, then ramp new promotions after the first day.

Abort triggers: order queue lag above 5 minutes, DB CPU above 85% for 10 minutes, payment throttle errors above 2%.

Decision: **CONDITIONAL.** Go for volume up to the proven 3.5x. Beyond that, proceed only after the partition increase is live and a 4.5x test passes; otherwise throttle promotions. Open gaps: payment contract increase pending (owner: Payments, due Nov 15).
