## Pseudocode: stellar-core/src/historywork/ResolveSnapshotWork.cpp

Extends BasicWork. Waits for a StateSnapshot's bucket futures to resolve before publishing. Delays by 1 ledger when not standalone to avoid publishing after a divergence.

### constructor

```
GUARD !snapshot → error "invalid snapshot"
store snapshot
retry = NEVER
```

### onRun

```
snapshot.localState.prepareForPublish(app)
snapshot.localState.resolveAnyReadyFutures()

"We delay resolving snapshots by 1 ledger when not running standalone,
 in case the node diverged, to avoid publishing bad data to an archive."
pastDelay = app.config.RUN_STANDALONE OR
  ledgerManager.lastClosedLedgerNum > snapshot.localState.currentLedger

if pastDelay and snapshot.localState.futuresAllResolved():
  ASSERT: snapshot.localState.containsValidBuckets(app)
  → SUCCESS
else:
  wait 1 second
  → WAITING
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 30     | 15         |
| Functions     | 2      | 2          |
