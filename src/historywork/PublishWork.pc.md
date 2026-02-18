## Pseudocode: stellar-core/src/historywork/PublishWork.cpp

Extends WorkSequence. Wraps a publish work sequence and notifies HistoryManager on success or failure.

### constructor

```
store snapshot, originalBuckets
WorkSequence(app, "publish-<ledger>", seq, RETRY_NEVER)
```

### onFailureRaise

```
"use mOriginalBuckets as mSnapshot->mLocalState.allBuckets() could change in meantime"
historyManager.historyPublished(
  snapshot.localState.currentLedger, originalBuckets, success=false)
```

### onSuccess

```
"use mOriginalBuckets as mSnapshot->mLocalState.allBuckets() could change in meantime"
historyManager.historyPublished(
  snapshot.localState.currentLedger, originalBuckets, success=true)
```

**Calls**: HistoryManager::historyPublished

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 25     | 12         |
| Functions     | 3      | 3          |
