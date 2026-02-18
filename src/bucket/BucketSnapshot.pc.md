## Pseudocode: stellar-core/src/bucket/BucketSnapshot.cpp

Read-only snapshot of a single bucket. Provides entry lookups via index,
entry loading from disk with bloom filter checks, eviction scanning,
and type-based entry iteration.

### BucketSnapshotBase (constructor)

```
BucketSnapshotBase(bucket):
  ASSERT: bucket is not null
  mBucket = bucket
```

### getEntryAtOffset

```
getEntryAtOffset(key, pos, pageSize):
  ASSERT: pageSize > 0
  if isEmpty():
    → (null, false)

  stream = getStream()
  stream.seek(pos)

  if stream.readPage(out entry, key, pageSize):
    entryPtr = share(entry)
    mBucket.getIndex().maybeAddToCache(entryPtr)
    → (entryPtr, false)

  mBucket.getIndex().markBloomMiss()
  → (null, true)     // bloom miss
```

### getBucketEntry

```
getBucketEntry(key):
  if isEmpty():
    → (null, false)

  indexRes = mBucket.getIndex().lookup(key)
  switch indexRes.state:
    case CACHE_HIT:
      if BucketT is LiveBucket:
        → (indexRes.cacheHit(), false)
      else:
        → error "Hot Archive reported cache hit"
    case FILE_OFFSET:
      → getEntryAtOffset(key,
          indexRes.fileOffset(),
          mBucket.getIndex().getPageSize())
    case NOT_FOUND:
      → (null, false)
```

**Calls**: [getEntryAtOffset](#getentryatoffset), [Index::lookup]

### loadKeys

"Since input is sorted, do a binary search for
 the first key. Remove found keys from the set
 so later buckets don't load shadowed entries."

```
loadKeys(keys, result):
  if isEmpty():
    return

  currKeyIt = keys.begin()
  index = mBucket.getIndex()
  indexIter = index.begin()

  while currKeyIt != keys.end()
      and indexIter != index.end():

    [indexRes, newIter] = index.scan(
      indexIter, currKeyIt)
    indexIter = newIter

    switch indexRes.state:
      case CACHE_HIT:
        if BucketT is LiveBucket:
          entryOp = indexRes.cacheHit()
        else:
          → error "Hot Archive reported cache hit"
      case FILE_OFFSET:
        [entryOp, _] = getEntryAtOffset(
          currKeyIt, indexRes.fileOffset(),
          mBucket.getIndex().getPageSize())
      case NOT_FOUND:
        advance currKeyIt
        continue

    if entryOp exists:
      "Don't return tombstone entries"
      if not BucketT::isTombstoneEntry(entryOp):
        if BucketT is LiveBucket:
          result.push(entryOp.liveEntry())
        else:
          result.push(entryOp)

      keys.erase(currKeyIt)
      continue

    advance currKeyIt
```

**Calls**: [getEntryAtOffset](#getentryatoffset), [DiskIndex::scan](DiskIndex.cpp.pc.md#scan)

### LiveBucketSnapshot::getPoolIDsByAsset

```
getPoolIDsByAsset(asset):
  if isEmpty():
    → empty list
  → mBucket.getIndex().getPoolIDsByAsset(asset)
```

### LiveBucketSnapshot::scanForEviction

```
scanForEviction(iter, bytesToScan, ledgerSeq,
    evictableEntries, bl, ledgerVers,
    keysInEvictableEntries):

  if isEmpty() or bucketVersion < SOROBAN_PROTOCOL:
    → INCOMPLETE   // EOF, skip to next bucket

  if bytesToScan == 0:
    → COMPLETE      // reached end of scan region

  maybeEvictQueue = []
  keysToSearch = {}

  processQueue = fn():
    loadResult = populateLoadedEntries(
      keysToSearch,
      bl.loadKeys(keysToSearch, "eviction"))
    for each entry in maybeEvictQueue:
      ttl = loadResult[getTTLKey(entry)]
      if ttl is not null:
        if not isLive(ttl, ledgerSeq):
          "Note: bug in protocol 23 where we
           would not check if entry was newest
           version and would evict whatever was
           scanned"
          @version(≥24):
            if isPersistentEntry(entry.data):
              "Make sure we only evict most
               recent version of persistent
               entries"
              newestVersion = loadResult[
                LedgerEntryKey(entry)]
              ASSERT: newestVersion exists
              entry = newestVersion

          entry.liveUntilLedger =
            ttl.data.ttl.liveUntilLedgerSeq
          evictableEntries.push(entry)
          keysInEvictableEntries.insert(
            LedgerEntryKey(entry))
          ASSERT: evictableEntries.size ==
            keysInEvictableEntries.size

  "Start evicting persistent entries in p23"
  isEvictableType = fn(le):
    @version(<FIRST_PROTOCOL_PERSISTENT_EVICTION):
      → isTemporaryEntry(le)
    @version(≥FIRST_PROTOCOL_PERSISTENT_EVICTION):
      → isSorobanEntry(le)

  stream = new XDRInputFileStream()
  stream.open(mBucket.getFilename())
  stream.seek(iter.bucketFileOffset)

  "Scan bucket region, record evictable entry
   keys, then bulk load TTL keys to determine
   if expired or already deleted"
  while stream.readOne(out be):
    newPos = stream.pos()
    bytesRead = newPos - iter.bucketFileOffset
    iter.bucketFileOffset = newPos

    if be.type is INITENTRY or LIVEENTRY:
      le = be.liveEntry()
      if isEvictableType(le.data)
         and le not in keysInEvictableEntries:
        keysToSearch.insert(getTTLKey(le))

        "For persistent entries, also load
         newest version for eviction"
        @version(≥24):
          if isPersistentEntry(le.data):
            keysToSearch.insert(LedgerEntryKey(le))

        maybeEvictQueue.push(
          EvictionResultEntry(le, iter, 0))

    if bytesRead >= bytesToScan:
      bytesToScan = 0
      processQueue()
      → COMPLETE

    bytesToScan -= bytesRead

  "Hit EOF"
  processQueue()
  → INCOMPLETE
```

**Calls**: [SearchableLiveBucketListSnapshot::loadKeys](SearchableBucketList.cpp.pc.md#loadKeys)

### LiveBucketSnapshot::scanForEntriesOfType

```
scanForEntriesOfType(type, callback):
  if isEmpty():
    → INCOMPLETE

  range = mBucket.getRangeForType(type)
  if no range:
    → INCOMPLETE

  stream = getStream()
  stream.seek(range.first)

  while stream.readOne(out be):
    if not isBucketMetaEntry(be):
      key = getBucketLedgerKey(be)
      if key.type > type:
        break

    matchesType = false
    if be.type is LIVEENTRY or INITENTRY:
      matchesType = (be.liveEntry.data.type == type)
    else if be.type is DEADENTRY:
      matchesType = (be.deadEntry.type == type)

    if matchesType:
      if callback(be) == COMPLETE:
        → COMPLETE

  → INCOMPLETE
```

### getStream

```
getStream():
  ASSERT: not isEmpty()
  if mStream is null:
    mStream = new XDRInputFileStream()
    mStream.open(mBucket.getFilename())
  → mStream
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~360   | ~165       |
| Functions     | 10     | 8          |
