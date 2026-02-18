## Pseudocode: stellar-core/src/bucket/BucketOutputIterator.cpp

Writes bucket entries to a temp file, hashing them in a single pass.
Buffers one entry to coalesce same-key updates. Produces a finalized
Bucket with an index when complete.

### BucketOutputIterator (constructor)

```
BucketOutputIterator(tmpDir, keepTombstoneEntries,
    meta, mc, ctx, doFsync):
  mFilename = BucketT::randomBucketName(tmpDir)
  mOut.open(mFilename)

  @version(≥FIRST_PROTOCOL_INITENTRY_AND_METAENTRY):
    if BucketT is LiveBucket:
      bme.type = METAENTRY
      bme.metaEntry = mMeta
      put(bme)
    else:
      "HotArchiveBucket"
      ASSERT: version >=
        FIRST_PROTOCOL_PERSISTENT_EVICTION
      bme.type = HOT_ARCHIVE_METAENTRY
      bme.metaEntry = mMeta
      ASSERT: bme.metaEntry.ext.v() == 1
      put(bme)

    mPutMeta = true
```

### put

```
put(entry):
  if BucketT is LiveBucket:
    LiveBucket::checkProtocolLegality(
      entry, mMeta.ledgerVersion)
    if entry.type == METAENTRY and mPutMeta:
      → error "META entry after initial entry"

    if not mKeepTombstoneEntries
       and BucketT::isTombstoneEntry(entry):
      MUTATE mMergeCounters
        tombstoneElisions += 1
      return

  else:  // HotArchiveBucket
    if entry.type == HOT_ARCHIVE_METAENTRY
       and mPutMeta:
      → error "META entry after initial entry"
    else:
      if entry.type == HOT_ARCHIVE_ARCHIVED:
        GUARD not isSorobanEntry(entry.archivedEntry.data)
          → error "non-soroban in hot archive"
      else:
        GUARD not isSorobanEntry(entry.key())
          → error "non-soroban in hot archive"

    "HOT_ARCHIVE_LIVE entries dropped in last
     level, similar to DEADENTRY on live lists"
    if not mKeepTombstoneEntries
       and BucketT::isTombstoneEntry(entry):
      MUTATE mMergeCounters
        tombstoneElisions += 1
      return

  if mBuf exists:
    "mCmp(e, *mBuf) means e < *mBuf; should
     never be true (out of order)"
    ASSERT: not mCmp(entry, mBuf)

    "Flush if greater identity, replace if same"
    if mCmp(mBuf, entry):
      MUTATE mMergeCounters actualWrites += 1
      mOut.writeOne(mBuf, hasher, bytesPut)
      mObjectsPut += 1
  else:
    mBuf = new entry buffer

  MUTATE mMergeCounters bufferUpdates += 1
  mBuf = entry
```

**Calls**: [LiveBucket::checkProtocolLegality](LiveBucket.cpp.pc.md#checkProtocolLegality)

### getBucket

```
getBucket(bucketManager, mergeKey, inMemoryState):
  if mBuf exists:
    mOut.writeOne(mBuf, hasher, bytesPut)
    mObjectsPut += 1
    mBuf = null

  mOut.close()

  if mObjectsPut == 0 or mBytesPut == 0:
    ASSERT: mObjectsPut == 0
    ASSERT: mBytesPut == 0
    delete mFilename
    if mergeKey:
      bucketManager.noteEmptyMergeOutput(mergeKey)
    → empty Bucket

  hash = mHasher.finish()
  index = null

  "Ensure we have an index"
  b = bucketManager.getBucketIfExists(hash)
  if not b or not b.isIndexed():
    if BucketT is LiveBucket and inMemoryState:
      index = new LiveBucketIndex(
        bucketManager, inMemoryState, mMeta)

    if not index:
      index = createIndex(bucketManager,
        mFilename, hash, mCtx, null)

  b = bucketManager.adoptFileAsBucket(
    mFilename, hash, mergeKey, move(index))

  if BucketT is LiveBucket and inMemoryState:
    b.setInMemoryEntries(move(inMemoryState))

  → b
```

**Calls**: [createIndex](BucketIndexUtils.cpp.pc.md#createIndex), [BucketManager::adoptFileAsBucket](BucketManager.cpp.pc.md#adoptFileAsBucket)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~180   | ~95        |
| Functions     | 3      | 3          |
