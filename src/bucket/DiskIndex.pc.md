## Pseudocode: stellar-core/src/bucket/DiskIndex.cpp

On-disk bucket index implementation. Builds a range-based page index
with binary fuse bloom filters from bucket file contents, supports
key lookups via scan, and can serialize/deserialize to disk.

### Helper: keyNotInIndexEntry

```
keyNotInIndexEntry(key, indexEntry):
  → key < indexEntry.lowerBound
    OR indexEntry.upperBound < key
```

### Helper: lower_bound_pred

"Returns true if index comes 'before' key and does
 not contain it"

```
lower_bound_pred(indexEntry, key):
  → indexEntry.first.upperBound < key
```

### Helper: upper_bound_pred

"Returns true if key comes 'before' and is not
 contained within the indexEntry"

```
upper_bound_pred(key, indexEntry):
  → key < indexEntry.first.lowerBound
```

### scan

```
scan(start, key):
  "Search index before checking bloom filter so
   we return correct iterator to caller"
  keyIter = lower_bound(start,
    keysToOffset.end, key, lower_bound_pred)

  "If key not in bloom filter or not in the
   lower-bounded index entry, return nullopt"
  mBloomLookupMeter.mark()
  if (filter exists and not filter.contains(key))
     or keyIter == end
     or keyNotInIndexEntry(key, keyIter.first):
    → (empty, keyIter)
  else:
    → (keyIter.second, keyIter)    // file offset
```

### getOffsetBounds

```
getOffsetBounds(lowerBound, upperBound):
  startIter = lower_bound(keysToOffset.begin,
    keysToOffset.end, lowerBound, lower_bound_pred)
  if startIter == end:
    → null

  endIter = upper_bound(next(startIter),
    keysToOffset.end, upperBound, upper_bound_pred)

  startOff = startIter.second
  endOff = MAX_STREAMOFF

  "If we hit end of index, upper bound is EOF"
  if endIter != end:
    endOff = endIter.second

  → (startOff, endOff)
```

### getRangeForType

```
getRangeForType(type):
  it = mData.typeRanges.find(type)
  if found:
    → (it.second)
  → null
```

### DiskIndex (constructor from file)

```
DiskIndex(bm, filename, pageSize, hash,
          ctx, hasher):

  mData.pageSize = pageSize

  if BucketT is LiveBucket:
    mData.assetToPoolID = new map

  fileSize = fs::size(filename)
  estimatedEntries = fileSize / pageSize
  mData.keysToOffset.reserve(estimatedEntries)

  in = open(filename)
  pos = 0
  pageUpperBound = 0
  keyHashes = []
  seed = shortHash::getShortHashInitKey()

  typeStartOffsets = {}
  typeEndOffsets = {}
  lastTypeSeen = null

  while in.readOne(out entry, hasher):
    if ++iter >= 1000:
      iter = 0
      if bm.isShutdown():
        → error "Incomplete index due to shutdown"

    if not isBucketMetaEntry(entry):
      count += 1
      key = getBucketLedgerKey(entry)
      currentType = key.type
      updateTypeBoundaries(currentType, pos,
        typeStartOffsets, typeEndOffsets,
        lastTypeSeen)

      if BucketT is LiveBucket:
        "Index INITENTRY liquidity pools for
         asset-to-poolID mapping"
        if entry.type == INITENTRY
           and key.type == LIQUIDITY_POOL:
          params = entry.liveEntry
            .data.liquidityPool
            .body.constantProduct.params
          assetToPoolID[params.assetA]
            .push(key.liquidityPool.poolID)
          assetToPoolID[params.assetB]
            .push(key.liquidityPool.poolID)

      keyBuf = xdr_to_opaque(key)
      hash = SipHash24(seed, keyBuf)
      keyHashes.push(hash)

      if pos >= pageUpperBound:
        pageUpperBound = roundDown(pos, pageSize)
                       + pageSize
        keysToOffset.push(
          RangeEntry(key, key), pos)
      else:
        rangeEntry = keysToOffset.back.first
        ASSERT: rangeEntry.upperBound < key
        rangeEntry.upperBound = key

      mData.counters.count(entry)

    pos = in.pos()

  "Build final type ranges map"
  mData.typeRanges = buildTypeRangesMap(
    typeStartOffsets, typeEndOffsets)

  "Binary Fuse filter requires at least 2 elements"
  if keyHashes.size > 1:
    "Retry up to 10 times on rare seed collision"
    for i = 0 to 10:
      try:
        mData.filter = new BinaryFuseFilter16(
          keyHashes, seed)
        break
      catch out_of_range:
        seed[0] += 1

    ASSERT: mData.filter is not null

  if bm.config.BUCKETLIST_DB_PERSIST_INDEX:
    saveToDisk(bm, hash, ctx)
```

**Calls**: [updateTypeBoundaries](BucketUtils.cpp.pc.md#updateTypeBoundaries), [buildTypeRangesMap](BucketUtils.cpp.pc.md#buildTypeRangesMap), [saveToDisk](#savetodisk)

### DiskIndex (constructor from archive)

```
DiskIndex(archive, bm, pageSize):
  ASSERT: pageSize != 0
  mData.pageSize = pageSize
  archive.deserialize(mData)

  if BucketT is LiveBucket:
    ASSERT: mData.assetToPoolID exists
  else:
    ASSERT: mData.assetToPoolID is null
```

### saveToDisk

```
saveToDisk(bm, hash, ctx):
  ASSERT: BUCKETLIST_DB_PERSIST_INDEX is enabled

  if BucketT is LiveBucket:
    ASSERT: mData.assetToPoolID exists
  else:
    ASSERT: mData.assetToPoolID is null

  tmpFilename = BucketT::randomBucketIndexName(
    bm.getTmpDir())

  out = open(tmpFilename)
  archive = BufferedAsioOutputArchive(out)
  archive.serialize(mData)
  close(out)

  canonicalName = bm.bucketIndexFilename(hash)
  if not bm.renameBucketDirFile(
      tmpFilename, canonicalName):
    "Race condition with external systems;
     retry after sleeping for a second"
    sleep(1 second)
    if not bm.renameBucketDirFile(
        tmpFilename, canonicalName):
      → error "Failed to rename bucket index"
```

### markBloomMiss

```
markBloomMiss():
  mBloomMissMeter.mark()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~350   | ~140       |
| Functions     | 8      | 8          |
