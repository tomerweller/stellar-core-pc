## Pseudocode: stellar-core/src/bucket/HotArchiveBucketList.cpp

Thin wrapper over BucketListBase for the hot archive bucket list.
Validates protocol version before delegating to base addBatch.

### addBatch

```
addBatch(app, currLedger, currLedgerProtocol,
    archiveEntries, restoredEntries):
  ASSERT: currLedgerProtocol >=
    FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION
  addBatchInternal(app, currLedger,
    currLedgerProtocol, archiveEntries,
    restoredEntries)
```

**Calls**: [addBatchInternal](BucketListBase.pc.md#addbatchinternal)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~10    | ~8         |
| Functions     | 1      | 1          |
