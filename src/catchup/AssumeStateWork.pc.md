## Pseudocode: stellar-core/src/catchup/AssumeStateWork.cpp

Indexes bucket files and then assumes the BucketList state
from a HistoryArchiveState, restarting merges if requested.

### constructor

```
AssumeStateWork(app, has, maxProtocolVersion,
                restartMerges):

  "maintain reference to all Buckets in HAS
   to avoid garbage collection, including future
   buckets that have already finished merging"

  processBuckets = fn(hasBuckets, expectedLevels,
                      outBuckets):
    ASSERT: hasBuckets.size == expectedLevels
    for i in 0..expectedLevels:
      curr = bucketManager.getBucketByHash(
        hasBuckets[i].curr)
      snap = bucketManager.getBucketByHash(
        hasBuckets[i].snap)
      GUARD curr is null OR snap is null
        -> error "Missing bucket files"
      append curr, snap to outBuckets

      if hasBuckets[i].next.hasOutputHash:
        nextBucket = bucketManager.getBucketByHash(
          hasBuckets[i].next.outputHash)
        GUARD nextBucket is null
          -> error "Missing future bucket files"
        append nextBucket to outBuckets

  processBuckets(has.currentBuckets,
    LiveBucketList.NUM_LEVELS, liveBuckets)

  if has.hasHotArchiveBuckets():
    processBuckets(has.hotArchiveBuckets,
      HotArchiveBucketList.NUM_LEVELS,
      hotArchiveBuckets)
```

### doWork

```
doWork():
  if not workSpawned:
    seq = []

    "index bucket files"
    append IndexBucketsWork<Live>(liveBuckets)
      to seq
    append IndexBucketsWork<HotArchive>(
      hotArchiveBuckets) to seq

    "add bucket files to BucketList and restart
     merges"
    assumeStateCB = fn(app):
      bucketManager.assumeState(
        app, has, maxProtocolVersion,
        restartMerges)
      "drop bucket references once assume state
       complete since buckets now referenced by
       BucketList"
      clear liveBuckets
      clear hotArchiveBuckets
      "check invariants after state assumed"
      invariantManager.checkAfterAssumeState(
        has.currentLedger)
      -> true

    append WorkWithCallback(assumeStateCB) to seq
    addWork<WorkSequence>(seq)
    workSpawned = true
    -> WORK_RUNNING

  -> checkChildrenStatus()
```

**Calls**: [IndexBucketsWork](IndexBucketsWork.pc.md#doWork), [BucketManager::assumeState](../bucket/BucketManager.pc.md#assumeState), [InvariantManager::checkAfterAssumeState](../invariant/InvariantManager.pc.md#checkAfterAssumeState)

### doReset

```
doReset():
  workSpawned = false
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~90    | ~55        |
| Functions     | 3      | 3          |
