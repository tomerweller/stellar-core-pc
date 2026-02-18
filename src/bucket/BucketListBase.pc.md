## Pseudocode: stellar-core/src/bucket/BucketListBase.cpp

Template base for the bucket list data structure. Implements the
hierarchical spill/merge algorithm across multiple levels, each
containing curr and snap buckets that merge on geometric boundaries.

### BucketLevel (constructor)

```
BucketLevel(i):
  mLevel = i
  mNextCurr = FutureBucket()
  mCurr = empty Bucket
  mSnap = empty Bucket
```

### BucketLevel::getHash

```
getHash():
  hsh = SHA256()
  hsh.add(mCurr.getHash())
  hsh.add(mSnap.getHash())
  → hsh.finish()
```

### BucketLevel::getNext

```
getNext():
  ASSERT: not hasInMemoryMerge()
  → mNextCurr as FutureBucket
```

### BucketLevel::setNext

```
setNext(fb):
  ASSERT: not hasInMemoryMerge()
  mNextCurr = fb
```

### BucketLevel::setNextInMemory

```
setNextInMemory(bucket):
  ASSERT: not hasInProgressMerge()
  mNextCurr = move(bucket)
```

### BucketLevel::hasInProgressMerge

```
hasInProgressMerge():
  → hasInMemoryMerge() OR getNext().isMerging()
```

### BucketLevel::commit

```
commit():
  visit mNextCurr:
    case InMemoryBucket:
      "In-memory merge, only valid for top level"
      ASSERT: mLevel == 0
      setCurr(bucket)
    case FutureBucket:
      if fb.isLive():
        setCurr(fb.resolve())
      ASSERT: not fb.isMerging()
```

**Calls**: [FutureBucket::resolve](FutureBucket.cpp.pc.md#resolve)

### BucketLevel::prepareFirstLevel (LiveBucket)

```
prepareFirstLevel(app, currLedger,
    currLedgerProtocol, countMergeEvents,
    doFsync, inputVectors...):

  ASSERT: mLevel == 0
  ASSERT: not hasInProgressMerge()

  curr = shouldMergeWithEmptyCurr(currLedger, 0)
    ? empty Bucket : mCurr

  "On startup, current bucket may not be
   initialized in memory, fallback to normal"
  if not curr.hasInMemoryEntries():
    snap = LiveBucket::fresh(bm,
      currLedgerProtocol, inputVectors...,
      countMergeEvents, ioContext, doFsync)
    prepare(app, currLedger, currLedgerProtocol,
      snap, shadows=[], countMergeEvents)
    return

  "level -1 snap bucket: created and immediately
   merged with level 0 curr in-memory"
  snap = LiveBucket::freshInMemoryOnly(bm,
    currLedgerProtocol, inputVectors...,
    countMergeEvents)

  setNextInMemory(LiveBucket::mergeInMemory(
    bm, currLedgerProtocol, curr, snap,
    countMergeEvents, ctx, doFsync))
```

**Calls**: [LiveBucket::fresh](LiveBucket.cpp.pc.md#fresh), [LiveBucket::mergeInMemory](LiveBucket.cpp.pc.md#mergeInMemory)

### BucketLevel::prepareFirstLevel (HotArchiveBucket)

```
prepareFirstLevel(app, currLedger,
    currLedgerProtocol, countMergeEvents,
    doFsync, inputVectors...):

  "Hot Archive does not support in-memory merge"
  snap = HotArchiveBucket::fresh(bm,
    currLedgerProtocol, inputVectors...,
    countMergeEvents, ioContext, doFsync)
  prepare(app, currLedger, currLedgerProtocol,
    snap, shadows=[], countMergeEvents)
```

### BucketLevel::prepare

"Builds a FutureBucket for the next state of this
 level, kicking off a merge that will finish later.
 Depending on ledger number, this is either a merge
 between this level's curr and previous level's snap,
 or a plain compaction of the previous level's snap."

```
prepare(app, currLedger, currLedgerProtocol,
    snap, shadows, countMergeEvents):

  ASSERT: not hasInProgressMerge()

  curr = shouldMergeWithEmptyCurr(currLedger, mLevel)
    ? empty Bucket : mCurr

  shadowsBasedOnProtocol =
    if snap.bucketVersion >=
       FIRST_PROTOCOL_SHADOWS_REMOVED:
      []   // empty shadows
    else:
      shadows

  setNext(FutureBucket(app, curr, snap,
    shadowsBasedOnProtocol,
    currLedgerProtocol, countMergeEvents, mLevel))
  ASSERT: getNext().isMerging()
```

**Calls**: [FutureBucket constructor](FutureBucket.cpp.pc.md#FutureBucket)

### BucketLevel::snap

```
snap():
  mSnap = mCurr
  mCurr = empty Bucket
  → mSnap
```

### shouldMergeWithEmptyCurr

```
shouldMergeWithEmptyCurr(ledger, level):
  if level != 0:
    mergeStartLedger = roundDown(ledger,
      levelHalf(level - 1))

    "We're preparing the next state of this
     level's curr, which is either curr merged
     with snap, or just snap if curr is going
     to be snapshotted itself in the next spill"
    nextChangeLedger = mergeStartLedger
                     + levelHalf(level - 1)
    if levelShouldSpill(nextChangeLedger, level):
      → true

  → false
```

### levelSize

```
levelSize(level):
  ASSERT: level < kNumLevels
  → 1 << (2 * (level + 1))
```

### levelHalf

```
levelHalf(level):
  → levelSize(level) >> 1
```

### levelShouldSpill

```
levelShouldSpill(ledger, level):
  if level == kNumLevels - 1:
    "There's a max level, that never spills"
    → false

  → (ledger == roundDown(ledger, levelHalf(level))
     OR ledger == roundDown(ledger, levelSize(level)))
```

### bucketUpdatePeriod

```
bucketUpdatePeriod(level, isCurr):
  if not isCurr:
    "Snap bucket changeRate = curr bucket
     changeRate of level below"
    → bucketUpdatePeriod(level + 1, true)

  if level == 0:
    → 1

  → 1 << (2 * level - 1)
```

### keepTombstoneEntries

```
keepTombstoneEntries(level):
  → level < kNumLevels - 1
```

### addBatchInternal

```
addBatchInternal(app, currLedger,
    currLedgerProtocol, inputVectors...):

  ASSERT: currLedger > 0

  shadows = []
  for each level in mLevels:
    shadows.push(level.getCurr())
    shadows.push(level.getSnap())

  "Pop first two shadows (level 0 curr/snap)
   to avoid level 0 shadowing itself"
  ASSERT: shadows.size >= 2
  shadows.pop_back() x 2

  for i = (numLevels - 1) down to 1:
    "Pop two more shadows per level"
    ASSERT: shadows.size >= 2
    shadows.pop_back() x 2

    if levelShouldSpill(currLedger, i - 1):
      snap = mLevels[i-1].snap()
      mLevels[i].commit()
      mLevels[i].prepare(app, currLedger,
        currLedgerProtocol, snap,
        shadows, countMergeEvents=true)

  ASSERT: shadows.size == 0
  mLevels[0].prepareFirstLevel(app, currLedger,
    currLedgerProtocol, countMergeEvents,
    doFsync, inputVectors...)
  mLevels[0].commit()

  if not PESSIMIZE_MERGES_FOR_TESTING:
    resolveAnyReadyFutures()
```

**Calls**: [BucketLevel::snap](#bucketlevelsnap), [BucketLevel::commit](#bucketlevelcommit), [BucketLevel::prepare](#bucketlevelprepare), [BucketLevel::prepareFirstLevel](#bucketlevelprearefirstlevel-livebucket)

### restartMerges

```
restartMerges(app, maxProtocolVersion, ledger):
  for each level i in mLevels:
    next = level.getNext()

    if next.hasHashes() and not next.isLive():
      next.makeLive(app, maxProtocolVersion, i)

    "Re-start FIRST_PROTOCOL_SHADOWS_REMOVED or
     later merge which has no shadows and no
     stored inputs/outputs"
    else if next.isClear() and i > 0:
      snap = mLevels[i-1].getSnap()

      "Exit early if level not yet initialized"
      if snap.isEmpty():
        return

      version = snap.getBucketVersion()
      GUARD version < FIRST_PROTOCOL_SHADOWS_REMOVED
        → error "clear future bucket but old snap"

      mergeStartLedger = roundDown(ledger,
        levelHalf(i - 1))
      level.prepare(app, mergeStartLedger,
        version, snap, shadows=[], countMergeEvents)
```

**Calls**: [FutureBucket::makeLive](FutureBucket.cpp.pc.md#makeLive), [BucketLevel::prepare](#bucketlevelprepare)

### getHash

```
getHash():
  hsh = SHA256()
  for each level in mLevels:
    hsh.add(level.getHash())
  → hsh.finish()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~700   | ~200       |
| Functions     | 25     | 19         |
