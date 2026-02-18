## Pseudocode: stellar-core/src/catchup/ApplyBucketsWork.cpp

Applies live bucket list entries to the database during catchup,
iterating buckets in level order and deduplicating by seen keys.

### Helper: TempLedgerVersionSetter

```
on construct(app, newVersion):
  save old ledger version from header
  MUTATE header ledgerVersion = newVersion

on destruct:
  MUTATE header ledgerVersion = oldVersion
```

### getBucket

```
getBucket(hash):
  entry = lookup hash in mBuckets map
  if not found:
    entry = bucketManager.getBucketByHash(hash)
  ASSERT: entry is not null
  -> entry
```

**Calls**: [BucketManager::getBucketByHash](../bucket/BucketManager.pc.md#getBucketByHash)

### doReset

```
doReset():
  reset all counters to zero:
    totalBuckets, appliedBuckets, appliedEntries,
    totalSize, appliedSize, lastAppliedSizeMb,
    lastPos, bucketToApplyIndex
  minProtocolVersionSeen = UINT32_MAX
  clear seenKeysBeforeApply, seenKeys,
        bucketsToApply, bucketApplicator

  GUARD isAborting -> return

  "current size of this set is 1.6 million during
   BucketApply"
  CONST ESTIMATED_OFFER_KEY_COUNT = 2_000_000
  reserve seenKeys(ESTIMATED_OFFER_KEY_COUNT)

  "iterate through live BucketList in order
   (L0 curr, L0 snap, L1 curr, etc)"
  for each historyStateBucket in applyState:
    for bucket in [curr, snap]:
      b = getBucket(bucket.hash)
      if b.size > 0:
        totalBuckets += 1
        totalSize += b.size
      append b to bucketsToApply

  estimate ledgerEntryCount = totalSize /
    serialSize(BucketEntry)
  app.ledgerTxnRoot.prepareNewObjects(
    ledgerEntryCount)
```

**Calls**: [getBucket](#getBucket)

### appliedAllBuckets

```
appliedAllBuckets():
  -> bucketToApplyIndex == bucketsToApply.size
```

### startBucket

```
startBucket():
  bucket = bucketsToApply[bucketToApplyIndex]
  minProtocolVersionSeen = min(
    minProtocolVersionSeen,
    bucket.bucketVersion)

  "take snapshot of seen keys before applying,
   only if invariants enabled (expensive)"
  if isApplyInvariantEnabled:
    seenKeysBeforeApply = copy of seenKeys

  create new BucketApplicator(
    app, maxProtocolVersion,
    minProtocolVersionSeen, level,
    bucket, seenKeys)
```

**Calls**: [BucketApplicator::new](../bucket/BucketApplicator.pc.md#BucketApplicator)

### prepareForNextBucket

```
prepareForNextBucket():
  reset bucketApplicator
  app.ledgerApplyManager.bucketsApplied()
  bucketToApplyIndex += 1
  "if index is even, progressing to next level"
  if bucketToApplyIndex % 2 == 0:
    level += 1
```

**Calls**: [LedgerApplyManager::bucketsApplied](LedgerApplyManagerImpl.pc.md#bucketsApplied)

### doWork

"We iterate through the live BucketList in order.
 We keep track of keys already seen, and only apply
 an entry to DB if not seen before. This allows a
 single write ensuring only the newest version."

```
doWork():
  "Step 1: index live buckets"
  if indexBucketsWork not spawned:
    app.ledgerManager.assertSetupPhase()
    indexBucketsWork = addWork<IndexBucketsWork>(
      bucketsToApply)
    -> WORK_RUNNING

  if indexBucketsWork.state != SUCCESS:
    -> indexBucketsWork.state

  "Step 2: apply buckets"
  if assumeStateWork not spawned:
    isCurr = (bucketToApplyIndex % 2 == 0)

    if bucketApplicator exists:
      set tempLedgerVersion(maxProtocolVersion)
      if applicator has more entries:
        advance(isCurr ? "curr" : "snap",
                applicator)
        -> WORK_RUNNING
      "application complete, check invariants"
      invariantManager.checkOnBucketApply(
        currentBucket, applyState.currentLedger,
        level, isCurr, seenKeysBeforeApply)
      prepareForNextBucket()

    if not appliedAllBuckets():
      startBucket()
      -> WORK_RUNNING

    "Step 3: assume state"
    assumeStateWork = addWork<AssumeStateWork>(
      applyState, maxProtocolVersion,
      restartMerges=true)

  -> checkChildrenStatus()
```

**Calls**: [IndexBucketsWork](IndexBucketsWork.pc.md#doWork), [advance](#advance), [prepareForNextBucket](#prepareForNextBucket), [startBucket](#startBucket), [AssumeStateWork](AssumeStateWork.pc.md#doWork), [InvariantManager::checkOnBucketApply](../invariant/InvariantManager.pc.md#checkOnBucketApply)

### advance

```
advance(bucketName, applicator):
  ASSERT: applicator has entries
  ASSERT: totalSize != 0

  sz = applicator.advance(counters)
  appliedEntries += sz

  if applicator has more entries:
    appliedSize += (applicator.pos - lastPos)
    lastPos = applicator.pos
  else:
    appliedSize += (applicator.size - lastPos)
    appliedBuckets += 1
    lastPos = 0
    reset counters

  appliedSizeMb = appliedSize / 1024 / 1024
  if appliedSizeMb > lastAppliedSizeMb:
    lastAppliedSizeMb = appliedSizeMb
```

**Calls**: [BucketApplicator::advance](../bucket/BucketApplicator.pc.md#advance)

### getStatus

```
getStatus():
  doneIndexing = indexBucketsWork exists and done
  if doneIndexing and not spawnedAssumeStateWork:
    pct = totalSize == 0
      ? 0 : (100 * appliedSize / totalSize)
    -> "Applying buckets {pct}%. Level {level}"
  -> Work.getStatus()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~230   | ~120       |
| Functions     | 9      | 9          |
