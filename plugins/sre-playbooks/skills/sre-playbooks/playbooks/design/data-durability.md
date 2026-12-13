# Data integrity and recovery objectives

**Use when:** defining how much data loss and downtime is acceptable, or validating that backups and replicas actually work.

**Gather first**
- Data stores, their owners, size, change rate, and criticality.
- Regulatory retention and deletion duties.
- Current backup, replication, and restore procedures and last test results.

## Steps
1. Classify data by importance and recoverability: source of truth, derived, cache, logs.
2. Set recovery objectives per class: recovery point (how much recent data can be lost), recovery time (how long to restore service), and where relevant time to restore a specific item.
3. Design layers of protection against different threats: replication for hardware loss; backups and point-in-time history for corruption and operator error; offline or immutable copies for malicious deletion; soft delete and delayed purge for mistakes.
4. Detect problems early: checksums, continuous validation, reconciliation jobs, anomaly checks on volumes and ratios.
5. Test restores on a schedule, end to end, to a clean environment, measuring real time and verifying data correctness. An untested backup is a hope.
6. Practice a realistic scenario: corrupted data discovered days later; decide how to identify the clean point and replay good changes.
7. Define the deletion path (privacy requests) and verify it covers copies and backups on a defined delay.
8. Record results and drive gaps to closure.

## Judgment calls
- Replication is not backup: it copies corruption quickly.
- Large data: restore time dominates; consider tiering, partial restore, and parallelism.

## Deliverable
```
Dataset | class | RPO | RTO | protection layers | last restore test | result
Gaps: <list>   Next drill: <date>
```

## Traps
- Backups never restored.
- Assuming the backup system's credentials are safe from the same attacker.
- Forgetting dependent metadata.

## Next
`disaster-readiness`, `data-pipeline-slos`, `reliability-testing`

## Done when
- Each dataset has recovery point and time objectives
- Restore tests are dated with results
- Deletion path covers copies

## Starter prompt
"Define RPO and RTO for our databases and check if our backups work."

## Sources
- SRE Book (first edition), chapter "Data Integrity"
- SRE Book (first edition), chapter "Managing Critical State: Distributed Consensus for Reliability"
