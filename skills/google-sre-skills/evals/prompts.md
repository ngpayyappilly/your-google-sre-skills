# Test prompts

Use these to check that the skill triggers and the right playbook is followed. Pass means the answer asks for missing inputs where needed, follows the playbook's steps, and satisfies its Done-when items.

| Playbook | Prompt | Pass criteria |
|---|---|---|
| automation-levels | We want auto-remediation for node failures. What level is safe? | Autonomy level is chosen and justified; Shadow-mode results exist before acting; Kill switch and manual fallback documented |
| canary-rollouts | Design a canary process for our API fleet. | Stages and bake times are justified; A concurrent control group and thresholds exist; Abort is automatic or has an owner |
| config-safety | A bad config push caused our last outage. Redesign the process. | Config classes are separated and validated; Changes roll out in stages; Service survives config-system loss |
| launch-readiness | We launch in two weeks. Run a launch readiness review. | Checklist complete with gaps owned; Ramp plan with hold points; Abort owner and criteria named |
| platform-guardrails | Design paved paths and guardrails for our internal platform. | Journeys have paved paths; Escape hatch has stated cost; Platform has its own SLOs |
| release-pipeline | Review our deploy pipeline for safety and speed. | Same artifact promoted across stages; Rollback time is known and rehearsed; Irreversible steps are phased |
| reliability-testing | Build a testing strategy for failover and recovery. | Tests map to risks and incidents; Emergency paths are tested; A drill calendar exists |
| sre-engineering-work | Pick the top three SRE engineering projects from this toil list. | Projects are scored by benefit and lifetime cost; Time is protected; Success metrics defined |
| capacity-planning | Plan capacity for the next 12 months given 8% monthly growth and a launch. | Demand is a range with sources; Binding resource and hidden limits are named; A decision date accounts for lead time |
| cascade-breaking | A retry storm took down three services. Explain and prevent. | Amplification loop is identified; A break point and safe re-entry plan are chosen; Design fixes have owners |
| chaos-planning | Plan a game day for our checkout dependency failure. | Rules of engagement are supplied or marked MISSING; Every hypothesis is falsifiable with abort metrics; Output states it is a plan, not authorization |
| consensus-systems | We want a leader-election store for our scheduler. How should we run it? | Consensus is justified for each use; Quorum-loss behavior is defined per client; Restore and membership-change procedures exist |
| data-durability | Define RPO and RTO for our databases and check if our backups work. | Each dataset has recovery point and time objectives; Restore tests are dated with results; Deletion path covers copies |
| data-pipeline-slos | Define SLOs for our nightly revenue pipeline. | Freshness, completeness, correctness SLIs exist where relevant; Zero-row success is handled; Backfill procedure exists |
| overload-protection | Design load shedding for our API during traffic spikes. | Saturation point is measured; Traffic is classified by criticality with a shed order; Overload behavior was tested |
| peak-season-readiness | We have a big sale in 6 weeks. Run a readiness review. | Demand compared with proven peak; Every critical dependency is scored with an owner; Decision is GO, CONDITIONAL, or NO-GO with open gaps |
| quantitative-design-review | Review this design with real numbers: 5k QPS, 2 TB/month growth. | Requirements are numeric; First bottleneck is computed; Failure of node, zone, region is analyzed with numbers |
| resilience-design | Review this architecture for failure behavior and blast radius. | Failure domains and shared fate are listed; Degradation tiers are ordered; Accepted gaps have an owner and date |
| traffic-balancing | Our load balancer keeps sending traffic to a slow node. Diagnose and fix. | Health definition separates alive, ready, healthy; Retry budget and deadlines are specified; Failover capacity was checked |
| alert-pruning | Our primary gets 40 pages a night; here is the export. Build a cleanup plan. | Baseline pages per shift and actionable share are recorded; Top offenders are classified with a fix, owner, and date; A target and re-measurement date exist |
| anomaly-baselines | Traffic is highly seasonal and fixed thresholds misfire. Propose a baseline approach. | Baseline method is explainable in one sentence; Backtest shows caught incidents and false alarms; Pager of record remains SLO-based |
| availability-arithmetic | Translate 99.95% over 30 days into minutes and into requests for 50M/month. | Downtime and bad-request allowances are both stated; Detection plus mitigation time is compared with the budget; The window is explicit |
| burn-rate-alerts | Our checkout SLO is 99.9% over 30 days. Build the paging and ticketing rules from it. | Each alert has long and short windows and a stated threshold; Rules were replayed on past incidents with results recorded; Every page links to a runbook |
| error-budget-rules | Draft an error budget policy for checkout at 99.9%. | Budget is computed for each SLO and window; Bands map to specific actions and an exception owner; Engineering and product sign-off is recorded or flagged as missing |
| reliability-business-case | Help me justify two engineers for reliability work to our CFO. | Every number shows its assumption and a low/expected/high range; The ask has a cost, a horizon, and a review date; Unknown values are listed with how to measure them |
| risk-appetite | Product wants 100% uptime for the dashboard. Help me pick a real target. | Target is stated with its window and rationale; The cost of the next step up is compared with its value; A budget-spending rule and review date exist |
| simplicity-review | Review this service for accidental complexity; we have 40 feature flags. | Essential and accidental complexity are separated; Removal plans include rollback; Kept complexity has a stated reason and test |
| slo-composition | Our journey calls four services at 99.9% each. What can we promise? | Hard, soft, and optional dependencies are marked; Composed estimate shows the arithmetic and independence assumption; A decision is stated: improve, decouple, add fallback, or lower target |
| slo-design | Design SLIs and SLOs for our upload API. Interview me first. | Journeys came from the owner, not from guesses; Every SLI has valid and good definitions and a measurement point; Targets are checked against at least 4 weeks of history or the gap is flagged |
| sre-primer | We want to start SRE for our payments and search services. Draft a charter and 90-day plan. | Charter names scope, target, load cap, and hand-back rule; 90-day goals are measurable and dated; Pilot services have a named owner who agreed |
| telemetry-and-signals | Review our monitoring for the order service and tell me what is missing. | Golden signals exist per service and an edge SLI exists per journey; Label cardinality and retention have owners; A failure test shows the telemetry catches it |
| toil-reduction | Our team spends most of the week on manual access requests and restarts. Prioritize what to fix. | Toil is measured in hours, not guessed; Remedies are ranked eliminate, simplify, self-service, automate; A ceiling rule and re-measurement date exist |
| ai-assisted-sre | Evaluate using an AI agent to triage alerts and propose rollbacks. | Each use case has an autonomy level; Outputs link to evidence; Evaluation results and kill switch exist |
| cloud-shared-responsibility | Is our cloud provider's SLA enough for our 99.95% target? | Responsibility boundary drawn per service; Provider SLA compared with your SLO; Shared-fate risks and quotas listed |
| sre-for-ml-systems | Define SLOs and rollout rules for our model-serving platform. | Quality SLIs exist beside availability; Model rollouts are staged with rollback; Capacity tiers and fallbacks defined |
| sre-in-constrained-orgs | I'm the only SRE at a 30-person startup. Where do I start? | Top risks limited to three; Minimal SLIs are practical to measure; Single points of failure have mitigations |
| blameless-postmortems | Write a postmortem from this timeline and chat export. | Timeline is in UTC and shows what responders knew; Contributing factors are systemic, none name individuals as cause; Every follow-up has owner, date, and verification |
| debugging-production | Latency doubled an hour ago and I cannot tell why. Guide me. | Symptom and scope are stated with numbers; Hypotheses were tested one at a time with discriminating checks; Cause is verified against the original symptom metric |
| first-response | I just got paged for checkout errors. What do I do in the first 15 minutes? | Impact is sized from user-facing signals; One reversible mitigation at a time with a time limit; Evidence preserved before cleanup |
| incident-command | Be my incident commander for a severity 1 login outage. | Roles are assigned by name; Update cadence is set and kept; A state document exists and handoffs are explicit |
| oncall-health | Set up a healthy on-call rotation for a team of six. | Rotation size and load target are justified; Escalation ladder and handoff template exist; Training gate precedes solo shifts |
| org-crisis | A regional outage plus suspected data exposure is unfolding. Structure the response. | Crisis lead, technical lead, and communications lead are named; Objectives are ordered and workstreams have owners; A decisions log and fatigue plan exist |
| outage-trends | Analyze last quarter's incidents for themes to fund. | Schema and tag vocabulary are consistent; Detection, mitigation, and resolution times are separate; Findings lead to proposed investments, not rankings |
| page-gating | Review this new disk-space alert: should it page? | All seven gate questions are answered for the alert; Runbook minimum is present; Downgrades are proposed for failed gates |
| systems-safety-analysis | Analyze our autoscaler and deploy controller for hazardous control actions. | Losses and hazards are defined first; Control structure is drawn from evidence, unknowns marked; Unsafe control actions are examined in all four ways |
| disaster-readiness | Create a disaster recovery plan for losing our primary region. | Scenarios map to targets and runbooks; Recovery does not depend on the failed system; A drill is scheduled |
| secure-reliable-tradeoffs | Our WAF can take the site down. How do we balance security and uptime? | Each control states fail-open or fail-closed with rationale; Emergency access is tested; Pipeline and control plane are protected |
| security-incident-handling | We suspect a leaked deploy credential. Guide the response. | Evidence preserved before cleanup; Containment is coordinated and deliberate; Notification duties assigned |
| change-adoption | Roll out SLOs across 20 teams over two quarters. | Pilot has success measures; Waves and support defined; Leadership sponsor named |
| engagement-lifecycle | Should SRE take on this service? Run an engagement assessment. | Entry criteria checked; Mode and goals agreed; Exit conditions stated |
| ops-overload-rescue | My team is drowning in tickets and pages. Make a recovery plan. | Load measured and top sources found; Intake frozen or limited with sponsor agreement; Exit criteria are numbers |
| production-review-meetings | Set up a weekly production review for our service group. | Agenda is data first; Actions have owners and dates; Overdue actions reviewed first |
| sre-culture | Our engineers hide incidents. How do we change the culture? | Symptoms described as behaviors; Leadership stance is written; Signals tracked over time |
| sre-curriculum | Build a six-week SRE curriculum for a backend developer. | Track matches the learner's goal; Each week has an artifact; Capstone ships or is proposed with data |
| sre-hiring-onboarding | Design the interview loop and ramp plan for a new SRE. | Loop tests the traits named; Rubric with examples; 30-60-90 plan with readiness gate |
| sre-team-shapes | Should SRE be central, embedded, or hybrid for 60 services? | Options compared on stated criteria; Interfaces and tiers defined; Revisit date set |
| stakeholder-communication | Help me write a note asking product to pause launches until reliability recovers. | Ask and deadline are in the first lines; Business impact stated in plain terms; Options and tradeoffs shown |
