## Pseudocode: stellar-core/src/bucket/BucketApplicator.cpp

Applies live bucket entries (offers only) to the ledger during catchup.
Uses a `BucketInputIterator` seeked to the offer range and tracks
already-seen keys to skip duplicates from newer levels.

### BucketApplicator (constructor)

```
BucketApplicator(app, maxProtocolVersion,
                 minProtocolVersionSeen,
                 level, bucket, seenKeys):
  mBucketIter = BucketInputIterator(bucket)
  protocolVersion = mBucketIter.getMetadata().ledgerVersion

  GUARD protocolVersion > maxProtocolVersion
    → error "bucket protocol version exceeds max"

  "Only apply offers"
  if not bucket.isEmpty():
    offsetOp = bucket.getRangeForType(OFFER)
    if offsetOp exists:
      [lowOffset, highOffset] = offsetOp
      mBucketIter.seek(lowOffset)
      mUpperBoundOffset = highOffset
    else:
      "No offers in Bucket"
      mOffersRemaining = false
```

**Calls**: [LiveBucket::getRangeForType](LiveBucket.cpp.pc.md#getRangeForType), [BucketInputIterator::seek](BucketInputIterator.cpp.pc.md#seek)

### operator bool

```
→ mBucketIter is valid AND mOffersRemaining
```

### Helper: shouldApplyEntry

```
shouldApplyEntry(entry):
  if entry.type is LIVEENTRY or INITENTRY:
    → LiveBucketIndex::typeNotSupported(
        entry.liveEntry.data.type)

  GUARD entry.type != DEADENTRY
    → error "unexpected non-INIT/LIVE/DEAD entry"

  → LiveBucketIndex::typeNotSupported(
      entry.deadEntry.type)
```

### advance

```
advance(counters):
  count = 0
  ltx = new LedgerTxn(root)
  ltx.prepareNewObjects(LEDGER_ENTRY_BATCH_COMMIT_SIZE)

  for each entry via mBucketIter:
    "mUpperBoundOffset is not inclusive, but
     mBucketIter.pos() returns offset at end
     of currently loaded entry"
    if mBucketIter.pos() > mUpperBoundOffset:
      mOffersRemaining = false
      break

    LiveBucket::checkProtocolLegality(
      entry, mMaxProtocolVersion)

    if not shouldApplyEntry(entry):
      continue

    if entry.type is LIVEENTRY or INITENTRY:
      wasInserted = mSeenKeys.insert(
        LedgerEntryKey(entry.liveEntry))
      if not wasInserted:
        continue    // skip already-seen key
    else:
      "Only apply INIT and LIVE entries"
      mSeenKeys.insert(entry.deadEntry)
      continue

    counters.mark(entry)

    ASSERT: entry.type is LIVEENTRY or INITENTRY

    "The last level can have live entries, but
     they are actually init entries because the
     earliest state of all entries is init"
    if level == NUM_LEVELS - 1
       and entry.type is LIVEENTRY:
      ltx.createWithoutLoading(entry.liveEntry)

    @version(<FIRST_PROTOCOL_INITENTRY):
      "Prior to protocol 11, INITENTRY didn't
       exist, so check ltx for update vs create"
      key = entry.liveEntry.toKey()
      if ltx.getNewestVersion(key) exists:
        ltx.updateWithoutLoading(entry.liveEntry)
      else:
        ltx.createWithoutLoading(entry.liveEntry)

    @version(≥FIRST_PROTOCOL_INITENTRY):
      if entry.type is LIVEENTRY:
        ltx.updateWithoutLoading(entry.liveEntry)
      else:
        ltx.createWithoutLoading(entry.liveEntry)

    count += 1
    if count > LEDGER_ENTRY_BATCH_COMMIT_SIZE:
      advance mBucketIter
      break

  ltx.commit()
  MUTATE mCount += count
  → count
```

**Calls**: [LiveBucket::checkProtocolLegality](LiveBucket.cpp.pc.md#checkProtocolLegality)

### Counters::mark

```
mark(entry):
  if entry.type is LIVEENTRY or INITENTRY:
    let = entry.liveEntry.data.type
    ASSERT: mCounters contains let
    MUTATE mCounters[let] numUpserted += 1
  else:
    let = entry.deadEntry.type
    ASSERT: let != CONFIG_SETTING
    ASSERT: mCounters contains let
    MUTATE mCounters[let] numDeleted += 1
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~230   | ~95        |
| Functions     | 9      | 5          |
