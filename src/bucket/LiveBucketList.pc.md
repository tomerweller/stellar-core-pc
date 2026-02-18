## Pseudocode: stellar-core/src/bucket/LiveBucketList.cpp

LiveBucketList manages the live ledger bucket list. Extends
BucketListBase with cache initialization, eviction scanning,
and bucket entry counter aggregation.

### addBatch

```
addBatch(app, currLedger, currLedgerProtocol,
    initEntries, liveEntries, deadEntries):
  addBatchInternal(app, currLedger,
    currLedgerProtocol, initEntries,
    liveEntries, deadEntries)
  maybeInitializeCaches(app.config)
```

**Calls**: [addBatchInternal](BucketListBase.pc.md#addbatchinternal), [maybeInitializeCaches](#maybeInitializecaches)

### sumBucketEntryCounters

```
sumBucketEntryCounters():
  counters = BucketEntryCounters()
  for each level in mLevels:
    for each b in [level.curr, level.snap]:
      if not b.isEmpty():
        counters += b.getBucketEntryCounters()
  → counters
```

### maybeInitializeCaches

```
maybeInitializeCaches(cfg):
  blCounters = sumBucketEntryCounters()
  totalAccountsSize =
    blCounters.entryTypeSizes[ACCOUNT]

  for i = 0 to kNumLevels:
    curr = mLevels[i].getCurr()
    if not curr.isEmpty():
      curr.maybeInitializeCache(
        totalAccountsSize, cfg)

    snap = mLevels[i].getSnap()
    if not snap.isEmpty():
      snap.maybeInitializeCache(
        totalAccountsSize, cfg)
```

**Calls**: [sumBucketEntryCounters](#sumbucketentrycounters), [LiveBucket::maybeInitializeCache](LiveBucket.pc.md#maybeInitializeCache)

### updateStartingEvictionIterator

```
updateStartingEvictionIterator(iter,
    firstScanLevel, ledgerSeq):
  "Check if upgrade changed starting scan
   level to below current iterator level"
  if iter.bucketListLevel < firstScanLevel:
    iter.bucketFileOffset = 0
    iter.isCurrBucket = true
    iter.bucketListLevel = firstScanLevel

  "Bucket spills occur on ledger close after
   we've already written the iterator, so the
   iterator may be invalidated"
  if iter.isCurrBucket:
    "Check if bucket received incoming spill"
    ASSERT: iter.bucketListLevel != 0
    if levelShouldSpill(ledgerSeq - 1,
        iter.bucketListLevel - 1):
      iter.bucketFileOffset = 0
  else:
    if levelShouldSpill(ledgerSeq - 1,
        iter.bucketListLevel):
      iter.bucketFileOffset = 0
```

### updateEvictionIterAndRecordStats

```
updateEvictionIterAndRecordStats(iter,
    startIter, configFirstScanLevel,
    ledgerSeq, stats, counters):
  ASSERT: stats is not null

  if iter.isCurrBucket
      AND iter.bucketListLevel != kNumLevels - 1:
    "Reached eof in curr, start scanning snap"
    iter.isCurrBucket = false
    iter.bucketFileOffset = 0
  else:
    "Reached eof in snap, move to next level"
    iter.bucketListLevel += 1
    iter.isCurrBucket = true
    iter.bucketFileOffset = 0

    if iter.bucketListLevel == kNumLevels:
      "Cycle back to initial level"
      iter.bucketListLevel = configFirstScanLevel
      stats.submitMetricsAndRestartCycle(
        ledgerSeq, counters)

  "If back to the bucket we started at, break"
  if iter.bucketListLevel ==
      startIter.bucketListLevel
      AND iter.isCurrBucket ==
          startIter.isCurrBucket:
    → true

  → false
```

### checkIfEvictionScanIsStuck

```
checkIfEvictionScanIsStuck(evictionIter,
    scanSize, b, counters):
  period = bucketUpdatePeriod(
    evictionIter.bucketListLevel,
    evictionIter.isCurrBucket)
  if period * scanSize < b.getSize():
    counters.incompleteBucketScan.inc()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~130   | ~90        |
| Functions     | 6      | 6          |
