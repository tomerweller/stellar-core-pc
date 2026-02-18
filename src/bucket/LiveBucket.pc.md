## Pseudocode: stellar-core/src/bucket/LiveBucket.cpp

Bucket type for live ledger entries. Supports INIT, LIVE, and DEAD
entry types with lifecycle merge semantics (INIT+DEAD annihilation,
DEAD+INIT→LIVE promotion). Includes shadow-based elision and
in-memory merge for level 0.

### Helper: countShadowedEntryType

```
countShadowedEntryType(mc, e):
  case e.type:
    METAENTRY: mc.metaEntryShadowElisions += 1
    INITENTRY: mc.initEntryShadowElisions += 1
    LIVEENTRY: mc.liveEntryShadowElisions += 1
    DEADENTRY: mc.deadEntryShadowElisions += 1
```

### countNewEntryType

```
countNewEntryType(mc, e):
  case e.type:
    METAENTRY: mc.newMetaEntries += 1
    INITENTRY: mc.newInitEntries += 1
    LIVEENTRY: mc.newLiveEntries += 1
    DEADENTRY: mc.newDeadEntries += 1
```

### countOldEntryType

```
countOldEntryType(mc, e):
  case e.type:
    METAENTRY: mc.oldMetaEntries += 1
    INITENTRY: mc.oldInitEntries += 1
    LIVEENTRY: mc.oldLiveEntries += 1
    DEADENTRY: mc.oldDeadEntries += 1
```

### updateMergeCountersForProtocolVersion

```
updateMergeCountersForProtocolVersion(mc,
    protocolVersion, shadowIterators):
  keepShadowedLifecycleEntries = true

  @version(<FIRST_PROTOCOL_INITENTRY_AND_METAENTRY):
    mc.preInitEntryProtocolMerges += 1
    keepShadowedLifecycleEntries = false
  @version(≥FIRST_PROTOCOL_INITENTRY_AND_METAENTRY):
    mc.postInitEntryProtocolMerges += 1

  @version(<FIRST_PROTOCOL_SHADOWS_REMOVED):
    mc.preShadowRemovalProtocolMerges += 1
  @version(≥FIRST_PROTOCOL_SHADOWS_REMOVED):
    if shadowIterators is not empty:
      → error "Shadows are not supported"
    mc.postShadowRemovalProtocolMerges += 1

  → keepShadowedLifecycleEntries
```

### maybePut

"In ledgers before protocol 11,
 keepShadowedLifecycleEntries will be false and
 we drop all shadowed entries. At-or-after
 protocol 11, we only elide LIVEENTRY; we keep
 DEADENTRY and INITENTRY to prevent accidental
 revival and redundant tombstone accumulation."

```
maybePut(putFunc, entry, mc,
    shadowIterators,
    keepShadowedLifecycleEntries):

  if keepShadowedLifecycleEntries
      AND (entry.type == INITENTRY
           OR entry.type == DEADENTRY):
    "Never shadow-out lifecycle entries"
    putFunc(entry)
    return

  cmp = BucketEntryIdCmp
  for each si in shadowIterators:
    while si is valid AND cmp(si, entry):
      mc.shadowScanSteps += 1
      advance si

    if si is valid AND not cmp(entry, si):
      "Entry is shadowed in at least one level"
      countShadowedEntryType(mc, entry)
      return

  "Nothing shadowed"
  putFunc(entry)
```

**Calls**: [countShadowedEntryType](#helper-countshadowedentrytype)

### mergeCasesWithEqualKeys

"Merge table for same-key entries:
   old    | new   | result
   INIT   | INIT  | error
   LIVE   | INIT  | error
   DEAD   | INIT=x| LIVE=x
   INIT=x | LIVE=y| INIT=y
   INIT   | DEAD  | empty (annihilation)
   other  | other | take new"

```
mergeCasesWithEqualKeys(mc, inputSource,
    putFunc, protocolVersion,
    shadowIterators,
    keepShadowedLifecycleEntries):
  oldEntry = inputSource.getOldEntry()
  newEntry = inputSource.getNewEntry()
  checkProtocolLegality(oldEntry, protocolVersion)
  checkProtocolLegality(newEntry, protocolVersion)
  countOldEntryType(mc, oldEntry)
  countNewEntryType(mc, newEntry)

  if newEntry.type == INITENTRY:
    if oldEntry.type != DEADENTRY:
      → error "old non-DEAD + new INIT"
    "Merge delete+create → update (LIVE)"
    newLive.type = LIVEENTRY
    newLive.liveEntry = newEntry.liveEntry
    mc.newInitEntriesMergedWithOldDead += 1
    maybePut(putFunc, newLive, mc,
      shadowIterators,
      keepShadowedLifecycleEntries)

  else if oldEntry.type == INITENTRY:
    if newEntry.type == LIVEENTRY:
      "Merge create+update → fresher create"
      newInit.type = INITENTRY
      newInit.liveEntry = newEntry.liveEntry
      mc.oldInitEntriesMergedWithNewLive += 1
      maybePut(putFunc, newInit, mc,
        shadowIterators,
        keepShadowedLifecycleEntries)
    else:
      "Merge create+delete → nothingness"
      mc.oldInitEntriesMergedWithNewDead += 1

  else:
    "Neither is INIT, take the newer one"
    mc.newEntriesMergedWithOldNeitherInit += 1
    maybePut(putFunc, newEntry, mc,
      shadowIterators,
      keepShadowedLifecycleEntries)

  inputSource.advanceOld()
  inputSource.advanceNew()
```

**Calls**: [checkProtocolLegality](#checkprotocollegality), [maybePut](#maybeput)

### containsBucketIdentity

```
containsBucketIdentity(id):
  cmp = BucketEntryIdCmp
  iter = LiveBucketInputIterator(self)
  while iter:
    if not cmp(iter, id) AND not cmp(id, iter):
      → true
    advance iter
  → false
```

### convertToBucketEntry

```
convertToBucketEntry(useInit,
    initEntries, liveEntries, deadEntries):
  bucket = []
  for each e in initEntries:
    be.type = useInit ? INITENTRY : LIVEENTRY
    be.liveEntry = e
    bucket.push(be)
  for each e in liveEntries:
    be.type = LIVEENTRY
    be.liveEntry = e
    bucket.push(be)
  for each e in deadEntries:
    be.type = DEADENTRY
    be.deadEntry = e
    bucket.push(be)

  sort bucket by BucketEntryIdCmp
  ASSERT: no duplicate keys in bucket
  → bucket
```

### fresh

```
fresh(bucketManager, protocolVersion,
    initEntries, liveEntries, deadEntries,
    countMergeEvents, ctx, doFsync):

  @version(≥FIRST_PROTOCOL_INITENTRY_AND_METAENTRY):
    useInit = true
  @version(<FIRST_PROTOCOL_INITENTRY_AND_METAENTRY):
    useInit = false

  meta.ledgerVersion = protocolVersion

  @version(≥FIRST_PROTOCOL_PERSISTENT_EVICTION):
    meta.ext.v = 1
    meta.ext.bucketListType = LIVE

  entries = convertToBucketEntry(useInit,
    initEntries, liveEntries, deadEntries)

  mc = MergeCounters()
  out = LiveBucketOutputIterator(tmpDir,
    keepTombstones=true, meta, mc, ctx, doFsync)
  for each e in entries:
    out.put(e)

  if countMergeEvents:
    bucketManager.incrMergeCounters(mc)

  → out.getBucket(bucketManager)
```

**Calls**: [convertToBucketEntry](#converttobucketentry), [BucketOutputIterator::getBucket](BucketOutputIterator.pc.md#getBucket)

### freshInMemoryOnly

```
freshInMemoryOnly(bucketManager, protocolVersion,
    initEntries, liveEntries, deadEntries,
    countMergeEvents):

  @version(≥FIRST_PROTOCOL_INITENTRY_AND_METAENTRY):
    useInit = true
  @version(<FIRST_PROTOCOL_INITENTRY_AND_METAENTRY):
    useInit = false

  entries = convertToBucketEntry(useInit,
    initEntries, liveEntries, deadEntries)

  if countMergeEvents:
    mc = MergeCounters()
    for each e in entries:
      countNewEntryType(mc, e)
    bucketManager.incrMergeCounters(mc)

  "Shell bucket for in-memory merges; skip
   expensive BucketOutputIterator and directly
   populate in-memory state"
  b = new LiveBucket()
  b.setInMemoryEntries(entries)
  → b
```

### checkProtocolLegality

```
checkProtocolLegality(entry, protocolVersion):
  @version(<FIRST_PROTOCOL_INITENTRY_AND_METAENTRY):
    if entry.type == INITENTRY
        OR entry.type == METAENTRY:
      → error "unsupported entry type in
        protocol bucket"
```

### getBucketVersion

```
getBucketVersion():
  it = LiveBucketInputIterator(self)
  → it.metadata.ledgerVersion
```

### mergeInMemory

```
mergeInMemory(bucketManager, maxProtocolVersion,
    oldBucket, newBucket, countMergeEvents,
    ctx, doFsync):
  ASSERT: oldBucket.hasInMemoryEntries()
  ASSERT: newBucket.hasInMemoryEntries()

  oldEntries = oldBucket.getInMemoryEntries()
  newEntries = newBucket.getInMemoryEntries()
  mergedEntries = []

  meta.ledgerVersion = maxProtocolVersion
  @version(≥FIRST_PROTOCOL_PERSISTENT_EVICTION):
    meta.ext.v = 1
    meta.ext.bucketListType = LIVE

  "First level never has shadows"
  shadowIterators = []
  mc = MergeCounters()
  keepShadowed =
    updateMergeCountersForProtocolVersion(
      mc, maxProtocolVersion, shadowIterators)

  inputSource = MemoryMergeInput(
    oldEntries, newEntries)
  putFunc = append to mergedEntries

  mergeInternal(bucketManager, inputSource,
    putFunc, maxProtocolVersion, mc,
    shadowIterators, keepShadowed)

  if countMergeEvents:
    bucketManager.incrMergeCounters(mc)

  out = LiveBucketOutputIterator(tmpDir,
    keepTombstones=true, meta, mc, ctx, doFsync)
  for each e in mergedEntries:
    out.put(e)

  "Store merged entries in memory in case this
   bucket sees another incoming merge as
   level 0 curr"
  → out.getBucket(bucketManager, null,
      mergedEntries)
```

**Calls**: [updateMergeCountersForProtocolVersion](#updatemergecountersforprotocolversion), [mergeInternal](BucketBase.pc.md#mergeinternal)

### isTombstoneEntry

```
isTombstoneEntry(e):
  → e.type == DEADENTRY
```

### bucketEntryToLoadResult

```
bucketEntryToLoadResult(be):
  if isTombstoneEntry(be):
    → null
  → be.liveEntry
```

### getRangeForType

```
getRangeForType(type):
  → getIndex().getRangeForType(type)
```

### getBucketEntryCounters

```
getBucketEntryCounters():
  ASSERT: mIndex exists
  → mIndex.getBucketEntryCounters()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~500   | ~250       |
| Functions     | 17     | 17         |
