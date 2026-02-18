## Pseudocode: stellar-core/src/bucket/HotArchiveBucket.cpp

Bucket type for hot archive entries (evicted persistent state).
Supports ARCHIVED and LIVE (tombstone) entry types. Merge strategy
is simple: always take the newer entry on key collision.

### fresh

```
fresh(bucketManager, protocolVersion,
    archivedEntries, restoredEntries,
    countMergeEvents, ctx, doFsync):
  meta.ledgerVersion = protocolVersion
  meta.ext.v = 1
  meta.ext.bucketListType = HOT_ARCHIVE

  entries = convertToBucketEntry(
    archivedEntries, restoredEntries)

  mc = MergeCounters()
  out = HotArchiveBucketOutputIterator(
    tmpDir, keepTombstones=true, meta,
    mc, ctx, doFsync)
  for each e in entries:
    out.put(e)

  if countMergeEvents:
    bucketManager.incrMergeCounters(mc)

  → out.getBucket(bucketManager)
```

**Calls**: [convertToBucketEntry](#converttobucketentry), [BucketOutputIterator::getBucket](BucketOutputIterator.pc.md#getBucket)

### convertToBucketEntry

```
convertToBucketEntry(archivedEntries,
    restoredEntries):
  bucket = []
  for each e in archivedEntries:
    be.type = HOT_ARCHIVE_ARCHIVED
    be.archivedEntry = e
    ASSERT: isPersistentEntry(e.data)
    bucket.push(be)

  for each k in restoredEntries:
    be.type = HOT_ARCHIVE_LIVE
    be.key = k
    ASSERT: isPersistentEntry(k)
    bucket.push(be)

  sort bucket by BucketEntryIdCmp
  ASSERT: no duplicate keys in bucket
  → bucket
```

### maybePut

```
maybePut(putFunc, entry, mc):
  "HotArchive has no shadow logic"
  putFunc(entry)
```

### mergeCasesWithEqualKeys

```
mergeCasesWithEqualKeys(mc, inputSource,
    putFunc, protocolVersion):
  "Always take the newer entry"
  putFunc(inputSource.getNewEntry())
  inputSource.advanceNew()
  inputSource.advanceOld()
```

### getBucketVersion

```
getBucketVersion():
  it = HotArchiveBucketInputIterator(self)
  → it.metadata.ledgerVersion
```

### isTombstoneEntry

```
isTombstoneEntry(e):
  → e.type == HOT_ARCHIVE_LIVE
```

### bucketEntryToLoadResult

```
bucketEntryToLoadResult(be):
  if isTombstoneEntry(be):
    → null
  → be
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~100   | ~60        |
| Functions     | 7      | 7          |
