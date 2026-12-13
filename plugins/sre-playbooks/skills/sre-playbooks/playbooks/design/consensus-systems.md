# Reliable use of distributed consensus

**Use when:** a design needs leader election, locks, configuration stores, or replicated state machines.

**Gather first**
- What state needs agreement and how strongly.
- Failure domains available for placing replicas; latency between them.
- Operations plan for the consensus cluster itself.

## Steps
1. Ask whether consensus is required: for leader election, strong coordination, or critical metadata, yes. For bulk data, usually not; keep the consensus store small.
2. Choose cluster size: three replicas tolerate one failure, five tolerate two; larger clusters add latency without much benefit. Use an odd number.
3. Place replicas across independent failure domains but within acceptable round-trip latency; understand what cross-region placement does to write latency.
4. Decide behavior on loss of quorum: the minority side must stop making progress; clients need clear, bounded behavior (retry, degrade, fail closed or open) designed per use.
5. Operate it as critical infrastructure: monitor leader changes, commit latency, disk fsync latency, log growth, member health; rate limit clients; back up and test restore.
6. Make changes carefully: rolling membership changes one at a time, version upgrades with compatibility tests, no simultaneous restarts.
7. Protect it from clients: quotas, request size caps, backoff, no hot loops polling the store.
8. Rehearse failure: leader loss, partition, slow disk, quorum loss and recovery.

## Judgment calls
- Clock-based leases: consider clock skew in correctness arguments.
- Two-site setups cannot tolerate a site loss with majority voting; add a third site or witness.

## Deliverable
```
State stored: <list>   Replicas: <n, placement>   Quorum-loss behavior: <per client>
Monitoring: <signals>   Restore test: <date>
```

## Traps
- Using the consensus store as a general database.
- Even-sized clusters.
- Clients that stampede on leader change.

## Next
`resilience-design`, `data-durability`, `overload-protection`

## Done when
- Consensus is justified for each use
- Quorum-loss behavior is defined per client
- Restore and membership-change procedures exist

## Starter prompt
"We want a leader-election store for our scheduler. How should we run it?"

## Sources
- SRE Book (first edition), chapter "Managing Critical State: Distributed Consensus for Reliability"
- SRE Book (first edition), chapter "The Production Environment at Google"
