## Pseudocode: stellar-core/src/bucket/BucketInputIterator.cpp

Reads entries sequentially from a bucket file. Handles metadata
parsing, protocol legality checks, and seek operations.

### loadEntry

```
loadEntry():
  if mIn.readOne(out mEntry):
    mEntryPtr = &mEntry

    if BucketT is LiveBucket:
      isMeta = (mEntry.type == METAENTRY)
    else:
      isMeta = (mEntry.type == HOT_ARCHIVE_METAENTRY)

    if isMeta:
      "There should only be one METAENTRY and
       it should be the first record"
      GUARD mSeenMetadata
        → error "multiple META entries"
      GUARD mSeenOtherEntries
        → error "META after other entries"

      mMetadata = mEntry.metaEntry()

      if BucketT is HotArchiveBucket:
        if mMetadata.ext.v() != 1
           or mMetadata.ext.bucketListType != HOT_ARCHIVE:
          → error "META with incorrect bucket list type"

      mSeenMetadata = true
      loadEntry()   // recurse to read next entry
    else:
      mSeenOtherEntries = true
      if mSeenMetadata and BucketT is LiveBucket:
        LiveBucket::checkProtocolLegality(
          mEntry, mMetadata.ledgerVersion)
  else:
    mEntryPtr = null   // EOF
```

**Calls**: [LiveBucket::checkProtocolLegality](LiveBucket.cpp.pc.md#checkProtocolLegality)

### BucketInputIterator (constructor)

```
BucketInputIterator(bucket):
  mBucket = bucket
  mEntryPtr = null
  mSeenMetadata = false
  "In absence of metadata, treat every bucket as
   protocol 0 (genesis ledger). This is a lower bound
   for pre-protocol-11 buckets to avoid spurious
   attempted-downgrade errors."
  mMetadata.ledgerVersion = 0

  if bucket.getFilename() is not empty:
    mIn.open(bucket.getFilename())
    loadEntry()
```

### operator++

```
operator++():
  if mIn is valid:
    loadEntry()
  else:
    mEntryPtr = null
  → self
```

### seek

```
seek(offset):
  mIn.seek(offset)
  loadEntry()
```

### operator bool

```
→ mEntryPtr is not null
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~120   | ~55        |
| Functions     | 8      | 5          |
