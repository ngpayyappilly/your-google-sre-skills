# Designing for security and reliability together

**Use when:** a decision pits security against availability, or you need controls that serve both.

**Gather first**
- Threat model: assets, adversaries, abuse cases.
- Reliability requirements and failure modes.
- Where controls sit in the critical path.

## Steps
1. Treat both as properties of the same design: security failures are availability failures (ransomware, DDoS) and reliability mistakes are security risks (exposed credentials during an outage).
2. Use least privilege with clear, tested emergency access, so responders are not blocked in a crisis.
3. Decide fail-open versus fail-closed per control, explicitly: authentication of admin actions fails closed; a non-critical authorization cache may fail to a safe degraded mode. Record the choice and the risk.
4. Remove secrets from code and config; rotate on a schedule and on demand; plan for rotation to be routine and safe.
5. Protect the control plane and the deployment pipeline as high-value targets: strong auth, review, provenance checks, separated duties.
6. Design for recovery from compromise: rebuildable infrastructure, known-good artifacts, immutable logs held separately, credentials revocable quickly.
7. Test security controls under failure and load: what happens when the identity provider is down; when certificates expire.
8. Include abuse resistance in capacity planning: rate limits, quotas, bot defenses.

## Judgment calls
- Control adds a hard dependency: add redundancy and a tested degrade mode, or move it off the critical path.
- Emergency bypass is needed: make it narrow, time-limited, audited, and rehearsed.

## Deliverable
```
Control | protects | failure mode (open/closed) | dependency | emergency path
Residual risks accepted: <list | owner>
```

## Traps
- Break-glass that nobody can use.
- Security systems as unmonitored single points of failure.

## Next
`security-incident-handling`, `disaster-readiness`, `config-safety`

## Done when
- Each control states fail-open or fail-closed with rationale
- Emergency access is tested
- Pipeline and control plane are protected

## Starter prompt
"Our WAF can take the site down. How do we balance security and uptime?"

## Sources
- Building Secure and Reliable Systems (Google, free online edition)
