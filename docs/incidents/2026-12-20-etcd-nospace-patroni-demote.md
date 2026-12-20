# 2026-12-20: etcd NOSPACE, Patroni lost its leader, expired AppRoles

Found on return from six weeks unsupervised. The Hrist infra-health check reported four critical findings.

## Findings

| # | Finding | State |
|---|---------|-------|
| 1 | Vault AppRoles `ansible-awx`, `ansible-local`, `ansible-frigg` had zero live SecretIDs (90-day TTL, minted ~2026-09) | `ansible-awx` re-minted and propagated to Semaphore; the other two are operator-run (`rotate-approle`, 1P paste) |
| 2 | etcd on Hlin/Eir/Snotra at the 2 GiB quota, `ALARM NOSPACE`, all writes rejected | compacted, defragged, alarm disarmed |
| 3 | `claude-remote-control.service` on Frigg failed (invalidated login) | operator: `claude auth login`, restart |
| 4 | `aiops-rebuild-runner` SecretID expires 2027-01-01; the expiry check does not know the role | open |

## Root cause (etcd)

The etcd role set no `auto-compaction-*`. Patroni's leader-key refreshes create a revision each; ~6.6M revisions filled the quota. The health check said "quorum lost" but the members were up, only unwritable.

## What went wrong in the fix

Compaction left "in use" at 1.8 GB on the leader because the compaction had not finished applying. Defrag with etcdctl's default 5 s timeout returned an error on all three members while the servers kept defragging; the nearly-simultaneous server-side defrags blocked the cluster and Patroni demoted the primary (fulla restarted 11:40:37 as replica). PG had no leader for several minutes: Authentik, NetBox, Outline and TeamSpeak crash-looped. Once the alarm was disarmed, vor won the election (TL17) and replicas streamed with 0 lag.

## Second pitfall: Vault user lockout

Retrying clients with the expired SecretIDs locked the `ansible-frigg` alias (default lockout), so valid, freshly rotated credentials still got `403 permission denied`. Two rotations were spent before `kubectl logs vault-1 | grep locked` showed it. Unlocking the role ID (`sys/locked-users/.../unlock/<role_id>`) fixed it immediately. See `known-issues/vault.md`.

## Lessons

- A NOSPACE etcd is already half-dead for Patroni, so recover in this order: compact, wait for "in use" to drop on every member, defrag one member at a time with a long timeout, check Patroni between members, then disarm.
- Disarm as soon as one member is small enough: disarming does not need all members defragged.
- The PG primary moved fulla → vor; anything pinned to fulla's address must follow the HAProxy VIP.
- Check `vault read sys/locked-users` before re-rotating when an AppRole login 403s.
- Follow-ups: etcd role auto-compaction (this PR), AppRole expiry check for `aiops-rebuild-runner`, alert on etcd DB size well before quota.
