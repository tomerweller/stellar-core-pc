## Pseudocode: stellar-core/src/bucket/InMemoryIndex.cpp

In-memory index for small LiveBuckets. Stores all entries in a
sorted set for fast key lookup. Also tracks asset-to-pool-ID
mappings, entry type ranges, and entry counters.

### Helper: processEntry

```
processEntry(be, inMemoryState, assetPoolIDMap,
    counters, lastOffset, typeStartOffsets,
    typeEndOffsets, lastTypeSeen):
  counters.count(be)

  lk = getBucketLedgerKey(be)
  if be.type == INITENTRY:
    if lk.type == LIQUIDITY_POOL:
      params = be.liveEntry.data
        .liquidityPool.body.constantProduct.params
      assetPoolIDMap[params.assetA]
        .push(lk.liquidityPool.liquidityPoolID)
      assetPoolIDMap[params.assetB]
        .push(lk.liquidityPool.liquidityPoolID)

  inMemoryState.insert(be)
  updateTypeBoundaries(lk.type, lastOffset,
    typeStartOffsets, typeEndOffsets, lastTypeSeen)
```

**Calls**: [getBucketLedgerKey](BucketUtils.pc.md#getbucketledgerkey), [updateTypeBoundaries](BucketIndexUtils.pc.md#updatetypeboundaries)

### InMemoryBucketState::insert

```
insert(be):
  inserted = mEntries.insert(
    InternalInMemoryBucketEntry(be))
  ASSERT: inserted
```

### InMemoryBucketState::scan

```
scan(start, searchKey):
  it = mEntries.find(
    InternalInMemoryBucketEntry(searchKey))
  if it != end:
    → (it.entry, mEntries.begin())
  → (null, mEntries.begin())
```

### InMemoryIndex (constructor, from vector)

```
InMemoryIndex(bm, inMemoryState, metadata):
  CONST xdrOverheadBetweenEntries = 4
  CONST xdrOverheadForMetaEntry = 4

  lastOffset = xdrSize(metadata)
    + xdrOverheadForMetaEntry
    + xdrOverheadBetweenEntries

  for each be in inMemoryState:
    ASSERT: be.type != METAENTRY
    processEntry(be, mInMemoryState,
      mAssetPoolIDMap, mCounters, lastOffset,
      typeStartOffsets, typeEndOffsets,
      lastTypeSeen)
    lastOffset += xdrSize(be)
      + xdrOverheadBetweenEntries

  mTypeRanges = buildTypeRangesMap(
    typeStartOffsets, typeEndOffsets)
```

**Calls**: [processEntry](#helper-processentry), [buildTypeRangesMap](BucketIndexUtils.pc.md#buildtyperangesmap)

### InMemoryIndex (constructor, from file)

```
InMemoryIndex(bm, filename, hasher):
  in = open(filename)
  iter = 0
  lastOffset = 0

  while in.readOne(be, hasher):
    if ++iter >= 1000:
      iter = 0
      if bm.isShutdown():
        → error "Incomplete bucket index
          due to shutdown"

    if be.type == METAENTRY:
      lastOffset = in.pos()
      continue

    processEntry(be, mInMemoryState,
      mAssetPoolIDMap, mCounters, lastOffset,
      typeStartOffsets, typeEndOffsets,
      lastTypeSeen)
    lastOffset = in.pos()

  mTypeRanges = buildTypeRangesMap(
    typeStartOffsets, typeEndOffsets)
```

**Calls**: [processEntry](#helper-processentry), [buildTypeRangesMap](BucketIndexUtils.pc.md#buildtyperangesmap)

### getRangeForType

```
getRangeForType(type):
  it = mTypeRanges.find(type)
  if found:
    → (it.startOffset, it.endOffset)
  → null
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~130   | ~80        |
| Functions     | 6      | 6          |
