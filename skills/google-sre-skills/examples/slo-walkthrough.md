# Example: from interview to SLO (fictional "Parcel Track" web app)

## Interview notes (owner's words)
- "Customers open a tracking page from an email; if it doesn't load fast they call support."
- "Carriers push status updates; customers notice if the page is hours behind."
- Traffic: about 40 requests/second average, 3x spikes after morning email sends.

## Journeys and dimensions
| Journey | Dimension | Why |
|---|---|---|
| View tracking page | availability, latency | Support calls follow slow or failed loads |
| See current status | freshness | Stale status erodes trust |

## SLI specifications
| SLI | Valid events | Good event | Measured at |
|---|---|---|---|
| Page availability | HTTP GETs to /track/* from real clients, excluding health checks and bot-flagged traffic | Status below 500 | Load balancer logs |
| Page latency | Same valid events that returned success | Server time under 800 ms | Load balancer logs |
| Status freshness | Tracking records with at least one carrier update in the last hour | Time from carrier event to display under 15 minutes | Pipeline timestamps vs read replica |

## History (28 days)
Availability 99.93%, latency 99.1% under 800 ms, freshness 97.8% within 15 min.

## Targets (initial)
- Availability 99.9% over rolling 28 days
- Latency 99% under 800 ms over rolling 28 days
- Freshness 97% within 15 minutes over rolling 28 days (current attainment plus small margin; tighten after pipeline work)

## Budgets
Availability budget at about 40 requests/second: about 96.8 million requests over 28 days, so 0.1% is about 97,000 bad requests, or roughly 40 minutes of total outage-equivalent.

## Caveats written into the document
- Mobile-app calls are not yet separated; they hide behind the same path.
- Carriers with slow feeds are excluded from freshness and listed separately.

## Next actions
Burn-rate alerts for availability and latency; a ticket-level alert for freshness; review in 6 weeks.
