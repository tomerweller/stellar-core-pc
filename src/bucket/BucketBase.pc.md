## Pseudocode: stellar-core/src/bucket/BucketBase.cpp

Template base class for LiveBucket and HotArchiveBucket. Provides
index management, hash/filename accessors, random filename generation,
and the core merge algorithm that combines two buckets into a third.

### getIndex

```
getIndex():
  ASSERT: filename is not empty
  ASSERT: mIndex exists
  → mIndex
```

### isIndexed

```
isIndexed():
  → mIndex is not null
```

### setIndex

```
setIndex(index):
  ASSERT: mIndex does not already exist
  mIndex = move(index)
```

### BucketBase (constructor)

```
BucketBase(filename, hash, index):
  mFilename = filename
  mHash = hash
  mIndex = move(index)
  ASSERT: filename is empty OR file exists on disk
  if filename is not empty:
    mSize = filesize(filename)
```

### isEmpty

```
isEmpty():
  if mFilename is empty OR hash is zero:
    ASSERT: mFilename is empty AND hash is zero
    → true
  → false
```

### freeIndex

```
freeIndex():
  mIndex = null
```

### randomFileName

```
randomFileName(tmpDir, ext):
  loop forever:
    name = tmpDir + "/tmp-bucket-"
           + hexEncode(randomBytes(8)) + ext
    if file does not exist:
      → name
```

### Helper: calculateMergeProtocolVersion

"The protocol used in a merge is the maximum of any
 protocols used in its input buckets, including shadows.
 We need to be strict about this because once any newer
 bucket levels have cut-over to merging with the new
 INITENTRY-supporting merge algorithm, there may be
 INIT+DEAD mutual annihilations occurring, which can
 revive entry state on older levels."

```
calculateMergeProtocolVersion(mc, maxProtocolVersion,
    oldIter, newIter, shadowIterators,
    out protocolVersion,
    out keepShadowedLifecycleEntries):

  protocolVersion = max(
    oldIter.metadata.ledgerVersion,
    newIter.metadata.ledgerVersion)

  "Starting with FIRST_PROTOCOL_SHADOWS_REMOVED,
   protocol version is determined as max of curr,
   snap, and any shadow of version <
   FIRST_PROTOCOL_SHADOWS_REMOVED"
  for each si in shadowIterators:
    version = si.metadata.ledgerVersion
    if version < FIRST_PROTOCOL_SHADOWS_REMOVED:
      protocolVersion = max(version,
                            protocolVersion)

  GUARD protocolVersion > maxProtocolVersion
    → error "bucket protocol version exceeds max"

  "When merging after protocol version 10 we switch
   shadowing to a more conservative mode to support
   annihilation of INITENTRY and DEADENTRY pairs"
  if BucketT is LiveBucket:
    keepShadowedLifecycleEntries =
      LiveBucket::updateMergeCountersForProtocolVersion(
        mc, protocolVersion, shadowIterators)
```

**Calls**: [LiveBucket::updateMergeCountersForProtocolVersion](LiveBucket.cpp.pc.md#updateMergeCountersForProtocolVersion)

### Helper: mergeCasesWithDefaultAcceptance

"4 easy cases for merging: exhausted iterators on
 either side, or entries that compare non-equal.
 Take the lesser (or existing) entry and advance
 only one iterator."

```
mergeCasesWithDefaultAcceptance(cmp, mc,
    inputSource, putFunc,
    protocolVersion, shadowParams...):

  if inputSource.oldFirst():
    "Out of new entries, or old entry has smaller key"
    entry = inputSource.getOldEntry()
    mc.oldEntriesDefaultAccepted += 1
    BucketT::checkProtocolLegality(entry,
      protocolVersion)
    BucketT::countOldEntryType(mc, entry)
    BucketT::maybePut(putFunc, entry, mc,
      shadowParams...)
    inputSource.advanceOld()
    → true

  else if inputSource.newFirst():
    "Out of old entries, or new entry has smaller key"
    entry = inputSource.getNewEntry()
    mc.newEntriesDefaultAccepted += 1
    BucketT::checkProtocolLegality(entry,
      protocolVersion)
    BucketT::countNewEntryType(mc, entry)
    BucketT::maybePut(putFunc, entry, mc,
      shadowParams...)
    inputSource.advanceNew()
    → true

  → false
```

**Calls**: [BucketT::checkProtocolLegality], [BucketT::maybePut], [BucketT::countOldEntryType], [BucketT::countNewEntryType]

### mergeInternal

```
mergeInternal(bucketManager, inputSource,
    putFunc, protocolVersion, mc,
    shadowParams...):

  cmp = BucketEntryIdCmp
  iter = 0

  while not inputSource.isDone():
    iter += 1
    if iter >= 1000:
      iter = 0
      if bucketManager.isShutdown():
        → error "Incomplete merge due to shutdown"

    if not mergeCasesWithDefaultAcceptance(
        cmp, mc, inputSource, putFunc,
        protocolVersion, shadowParams...):
      BucketT::mergeCasesWithEqualKeys(
        mc, inputSource, putFunc,
        protocolVersion, shadowParams...)
```

**Calls**: [mergeCasesWithDefaultAcceptance](#helper-mergecaseswithdefaultacceptance), [BucketT::mergeCasesWithEqualKeys]

### merge

```
merge(bucketManager, maxProtocolVersion,
    oldBucket, newBucket, shadows,
    keepTombstoneEntries, countMergeEvents,
    ctx, doFsync):

  ASSERT: oldBucket is not null
  ASSERT: newBucket is not null

  mc = MergeCounters()
  oi = BucketInputIterator(oldBucket)
  ni = BucketInputIterator(newBucket)
  shadowIterators = [BucketInputIterator(s)
                     for s in shadows]

  calculateMergeProtocolVersion(
    mc, maxProtocolVersion, oi, ni,
    shadowIterators,
    out protocolVersion,
    out keepShadowedLifecycleEntries)

  meta.ledgerVersion = protocolVersion

  "If any inputs use new extension of BucketMeta,
   output should as well"
  if ni.metadata.ext.v() == 1:
    ASSERT: maxProtocolVersion >=
      FIRST_PROTOCOL_PERSISTENT_EVICTION
    meta.ext = ni.metadata.ext
  else if oi.metadata.ext.v() == 1:
    ASSERT: maxProtocolVersion >=
      FIRST_PROTOCOL_PERSISTENT_EVICTION
    meta.ext = oi.metadata.ext

  out = BucketOutputIterator(tmpDir,
    keepTombstoneEntries, meta, mc, ctx, doFsync)

  inputSource = FileMergeInput(oi, ni)

  if BucketT is LiveBucket:
    mergeInternal(bucketManager, inputSource,
      putFunc, protocolVersion, mc,
      shadowIterators,
      keepShadowedLifecycleEntries)
    shadowHashes = [s.getHash() for s in shadows]
  else:
    "HotArchive BucketList does not support shadows"
    mergeInternal(bucketManager, inputSource,
      putFunc, protocolVersion, mc)

  if countMergeEvents:
    bucketManager.incrMergeCounters(mc)

  mk = MergeKey(keepTombstoneEntries,
    oldBucket.hash, newBucket.hash, shadowHashes)
  → out.getBucket(bucketManager, mk)
```

**Calls**: [calculateMergeProtocolVersion](#helper-calculatemergeprotocolversion), [mergeInternal](#mergeinternal), [BucketOutputIterator::getBucket](BucketOutputIterator.cpp.pc.md#getBucket)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~360   | ~170       |
| Functions     | 12     | 9          |
