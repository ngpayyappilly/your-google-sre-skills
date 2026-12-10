# Configuration design and safe config change

**Use when:** designing configuration, or reviewing how config changes reach production.

**Gather first**
- Where config lives and who edits it; how changes are deployed.
- Past config-caused incidents.

## Steps
1. Treat config as code that changes production behavior: version control, review, tests, staged rollout, audit trail, rollback.
2. Keep config small and meaningful: fewer knobs, safe defaults, explicit units, and names that describe intent. Remove unused options.
3. Separate concerns: static startup parameters, dynamic runtime settings, per-tenant data, and secrets with different handling.
4. Validate: schema checks, type and range checks, cross-field and cross-service consistency checks, and a dry run or diff preview in CI.
5. Roll out config changes progressively with the same canary discipline as code, including auto-rollback on metric regression.
6. Limit blast radius: scope by cell, tenant, or percentage; require stronger approval for global changes.
7. Plan for loss of the config system: services should keep the last-known-good config and start without a live fetch.
8. Provide tooling to explain the effective config of a running instance and to diff it from intended state.
9. Review emergency edits: allow break-glass but require follow-up commits.

## Judgment calls
- Highly dynamic needs: use a feature-flag system with safe defaults and kill switches, plus lifecycle management to remove old flags.
- Templating or code-generated config: version the generator and test its output.

## Deliverable
```
Config classes: <list>   Validation: <checks>   Rollout: <stages>
Last-known-good behavior: <desc>   Break-glass rule: <desc>
```

## Traps
- Config pushes that bypass canarying.
- Unvalidated free-form fields.
- Flags that live forever.

## Next
`canary-rollouts`, `release-pipeline`, `simplicity-review`

## Done when
- Config classes are separated and validated
- Changes roll out in stages
- Service survives config-system loss

## Starter prompt
"A bad config push caused our last outage. Redesign the process."

## Sources
- https://sre.google/workbook/configuration-design/
- https://sre.google/workbook/configuration-specifics/
