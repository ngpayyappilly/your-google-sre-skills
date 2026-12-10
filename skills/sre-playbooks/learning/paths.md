# SRE learning paths

Each path is a time-boxed plan. Every week produces an artifact. Use real systems from your own work.

## Aspiring (about 6 weeks): new to SRE
| Week | Theme | Playbooks | Exercise and artifact |
|---|---|---|---|
| 1 | What SRE is, risk | sre-primer, risk-appetite | Write a half-page charter for a service you know |
| 2 | Measuring reliability | slo-design, availability-arithmetic | Draft SLIs and an SLO with a budget calculation |
| 3 | Alerting and on-call | burn-rate-alerts, page-gating | Redesign three alerts as burn-rate or gated pages |
| 4 | Incidents | first-response, incident-command | Run a tabletop; produce a state document |
| 5 | Learning from failure | debugging-production, blameless-postmortems | Write a postmortem for a past incident |
| 6 | Toil and automation | toil-reduction, automation-levels | Measure toil for a week; propose one automation |

## Practitioner: working SREs (pick depth tracks)
- **Measurement:** slo-composition, telemetry-and-signals, alert-pruning, anomaly-baselines
- **Resilience:** resilience-design, overload-protection, cascade-breaking, traffic-balancing, capacity-planning
- **Delivery:** release-pipeline, canary-rollouts, config-safety, reliability-testing
- **Operations:** oncall-health, outage-trends, systems-safety-analysis, disaster-readiness
- **Design:** quantitative-design-review, data-durability, consensus-systems
Capstone per track: one shipped improvement with before/after numbers.

## Leader: managers, partners, transformation sponsors
- Week 1: reliability-business-case, risk-appetite
- Week 2: error-budget-rules, production-review-meetings
- Week 3: sre-team-shapes, engagement-lifecycle
- Week 4: sre-culture, change-adoption, sre-hiring-onboarding
- Week 5: ops-overload-rescue, oncall-health, stakeholder-communication
- Week 6: peak-season-readiness, disaster-readiness, org-crisis
Capstone: a one-page reliability strategy with targets, investments, and review cadence.
