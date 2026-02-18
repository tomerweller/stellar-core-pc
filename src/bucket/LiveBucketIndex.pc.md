## Pseudocode: stellar-core/src/bucket/LiveBucketIndex.cpp

Index for LiveBucket entries. Uses either a DiskIndex (for large
buckets) or an InMemoryIndex (for small buckets below the cutoff).
Provides an optional random-eviction cache for ACCOUNT entries
on disk-indexed buckets.

### typeNotSupported

```
typeNotSupported(t):
  → t == OFFER
```

### getPageSize

```
getPageSize(cfg, bucketSize):
  cutoff = cfg.BUCKETLIST_DB_INDEX_CUTOFF
    * 1024 * 1024
  if bucketSize < cutoff:
    → 0   // use in-memory index
  → getPageSizeFromConfig(cfg)
```

**Calls**: [getPageSizeFromConfig](BucketIndexUtils.pc.md#getpagesizefromconfig)

### LiveBucketIndex (constructor, from file)

```
LiveBucketIndex(bm, filename, hash, ctx, hasher):
  ASSERT: filename is not empty
  pageSize = getPageSize(bm.config,
    fileSize(filename))

  if pageSize == 0:
    mInMemoryIndex = InMemoryIndex(
      bm, filename, hasher)
  else:
    mDiskIndex = DiskIndex(bm, filename,
      pageSize, hash, ctx, hasher)
```

**Calls**: [InMemoryIndex](InMemoryIndex.pc.md#inmemoryindex-constructor-from-file), [DiskIndex](DiskIndex.pc.md)

### LiveBucketIndex (constructor, from archive)

```
LiveBucketIndex(bm, archive, pageSize):
  "Only disk indexes are serialized"
  ASSERT: pageSize != 0
  mDiskIndex = DiskIndex(archive, bm, pageSize)
```

### LiveBucketIndex (constructor, from vector)

```
LiveBucketIndex(bm, inMemoryState, metadata):
  mInMemoryIndex = InMemoryIndex(
    bm, inMemoryState, metadata)
```

### maybeInitializeCache

```
maybeInitializeCache(
    totalBucketListAccountsSizeBytes, cfg):
  "Everything already in memory, no cache needed"
  if mInMemoryIndex:
    return

  "Cache already initialized"
  if mCache exists:
    return

  ASSERT: mDiskIndex exists

  accountsInThisBucket =
    mDiskIndex.bucketEntryCounters
      .entryTypeCounts[ACCOUNT]

  maxBytesToCache =
    cfg.BUCKETLIST_DB_MEMORY_FOR_CACHING
    * 1024 * 1024

  if accountsInThisBucket == 0
      OR maxBytesToCache == 0:
    return

  if totalBucketListAccountsSizeBytes
      < maxBytesToCache:
    "Cache the entire bucket"
    mCache = Cache(accountsInThisBucket)
  else:
    "Allocate proportional to this bucket's
     fraction of total BucketList size"
    accountBytes = mDiskIndex.bucketEntryCounters
      .entryTypeSizes[ACCOUNT]
    fraction = accountBytes /
      totalBucketListAccountsSizeBytes
    bytesForCache = maxBytesToCache * fraction
    avgAccountSize = accountBytes /
      accountsInThisBucket
    accountsToCache = bytesForCache /
      avgAccountSize
    mCache = Cache(accountsToCache)
```

### begin / end

```
begin():
  if mDiskIndex: → mDiskIndex.begin()
  ASSERT: mInMemoryIndex exists
  → mInMemoryIndex.begin()

end():
  if mDiskIndex: → mDiskIndex.end()
  ASSERT: mInMemoryIndex exists
  → mInMemoryIndex.end()
```

### getCachedEntry

```
getCachedEntry(k):
  if shouldUseCache() AND isCachedType(k):
    cachePtr = mCache.maybeGet(k)
    if cachePtr:
      mCacheHitMeter.mark()
      → cachePtr
  → null
```

### lookup

```
lookup(k):
  if mDiskIndex:
    cached = getCachedEntry(k)
    if cached: → cached
    → mDiskIndex.scan(begin(), k).first

  ASSERT: mInMemoryIndex exists
  → mInMemoryIndex.scan(begin(), k).first
```

**Calls**: [getCachedEntry](#getcachedentry)

### scan

```
scan(start, k):
  if mDiskIndex:
    cached = getCachedEntry(k)
    if cached: → (cached, start)
    → mDiskIndex.scan(getDiskIter(start), k)

  ASSERT: mInMemoryIndex exists
  → mInMemoryIndex.scan(
      getInMemoryIter(start), k)
```

**Calls**: [getCachedEntry](#getcachedentry)

### getPoolIDsByAsset

```
getPoolIDsByAsset(asset):
  if mDiskIndex:
    iter = mDiskIndex.assetPoolIDMap.find(asset)
    if not found: → empty vector
    → iter.poolIDs

  ASSERT: mInMemoryIndex exists
  iter = mInMemoryIndex.assetPoolIDMap.find(asset)
  if not found: → empty vector
  → iter.poolIDs
```

### getRangeForType

```
getRangeForType(type):
  if mDiskIndex:
    → mDiskIndex.getRangeForType(type)
  ASSERT: mInMemoryIndex exists
  → mInMemoryIndex.getRangeForType(type)
```

### getBucketEntryCounters

```
getBucketEntryCounters():
  if mDiskIndex:
    → mDiskIndex.getBucketEntryCounters()
  ASSERT: mInMemoryIndex exists
  → mInMemoryIndex.getBucketEntryCounters()
```

### shouldUseCache

```
shouldUseCache():
  if mDiskIndex:
    → mCache is not null
  → false
```

### isCachedType

```
isCachedType(lk):
  → lk.type == ACCOUNT
```

### maybeAddToCache

```
maybeAddToCache(entry):
  if shouldUseCache():
    ASSERT: entry is not null
    k = getBucketLedgerKey(entry)
    if not isCachedType(k):
      return
    "Cache miss — record it"
    mCacheMissMeter.mark()
    mCache.put(k, entry)
```

### getPageSize (accessor)

```
getPageSize():
  if mDiskIndex:
    → mDiskIndex.getPageSize()
  ASSERT: mInMemoryIndex exists
  → 0
```

### getCurrentCacheSize

```
getCurrentCacheSize():
  if shouldUseCache():
    → mCache.size()
  → 0
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~330   | ~180       |
| Functions     | 17     | 17         |
