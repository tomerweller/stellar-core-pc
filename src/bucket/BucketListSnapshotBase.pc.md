## Pseudocode: stellar-core/src/bucket/BucketListSnapshotBase.cpp

Snapshot-based read access to the bucket list. Provides point lookups
and bulk key loading across all bucket levels, with support for
historical snapshots at specific ledger sequences.

### BucketListSnapshot (constructor)

```
BucketListSnapshot(bl, header):
  mHeader = header
  for i = 0 to kNumLevels:
    level = bl.getLevel(i)
    mLevels.push(BucketLevelSnapshot(level))
```

### BucketLevelSnapshot (constructor)

```
BucketLevelSnapshot(level):
  curr = level.getCurr()
  snap = level.getSnap()
```

### loopAllBuckets

```
loopAllBuckets(f, snapshot):
  for each level in snapshot.getLevels():
    processBucket = fn(b):
      if b.isEmpty():
        → INCOMPLETE
      → f(b)

    if processBucket(level.curr) == COMPLETE
       or processBucket(level.snap) == COMPLETE:
      return
```

### load

```
load(key):
  result = null
  startTime = now()

  loadKeyBucketLoop = fn(bucket):
    [entry, bloomMiss] = bucket.getBucketEntry(key)
    if bloomMiss:
      "Reset timer on bloom miss to avoid outlier
       metrics, only want to measure disk perf"
      startTime = now()
    if entry exists:
      result = BucketT::bucketEntryToLoadResult(entry)
      → COMPLETE
    else:
      → INCOMPLETE

  loopAllBuckets(loadKeyBucketLoop, mSnapshot)

  duration = elapsed(startTime)
  mPointAccumulators[key.type].inc(duration)
  mPointCounters[key.type].inc()
  → result
```

**Calls**: [loopAllBuckets](#loopallbuckets), [BucketSnapshot::getBucketEntry](BucketSnapshot.cpp.pc.md#getBucketEntry)

### loadKeysInternal

```
loadKeysInternal(inKeys, ledgerSeq):
  keys = copy(inKeys)    // destructive loop
  entries = []

  loadKeysLoop = fn(bucket):
    bucket.loadKeys(keys, entries)
    → keys.empty() ? COMPLETE : INCOMPLETE

  if no ledgerSeq or ledgerSeq == mSnapshot.ledgerSeq:
    loopAllBuckets(loadKeysLoop, mSnapshot)
  else:
    iter = mHistoricalSnapshots.find(ledgerSeq)
    if iter == end:
      → null
    ASSERT: iter.second is not null
    loopAllBuckets(loadKeysLoop, iter.second)

  → entries
```

**Calls**: [loopAllBuckets](#loopallbuckets), [BucketSnapshot::loadKeys](BucketSnapshot.cpp.pc.md#loadKeys)

### SearchableBucketListSnapshotBase (constructor)

```
SearchableBucketListSnapshotBase(
    snapshotManager, app,
    snapshot, historicalSnapshots):
  mSnapshotManager = snapshotManager
  mSnapshot = move(snapshot)
  mHistoricalSnapshots = move(historicalSnapshots)

  "Initialize point load timers for each
   LedgerEntry type"
  for each entryType in LedgerEntryType values:
    mPointAccumulators[entryType] = new Counter
    mPointCounters[entryType] = new Counter
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~180   | ~75        |
| Functions     | 10     | 6          |
