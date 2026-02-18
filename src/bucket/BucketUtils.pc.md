## Pseudocode: stellar-core/src/bucket/BucketUtils.cpp

Utility types and functions shared across the bucket subsystem:
merge counters, eviction tracking, entry type classification,
and type boundary tracking for bucket indexes.

### toString (LedgerEntryTypeAndDurability)

```
toString(type):
  switch type:
    case ACCOUNT → "ACCOUNT"
    case TRUSTLINE → "TRUSTLINE"
    case OFFER → "OFFER"
    case DATA → "DATA"
    case CLAIMABLE_BALANCE → "CLAIMABLE_BALANCE"
    case LIQUIDITY_POOL → "LIQUIDITY_POOL"
    case TEMPORARY_CONTRACT_DATA
      → "TEMPORARY_CONTRACT_DATA"
    case PERSISTENT_CONTRACT_DATA
      → "PERSISTENT_CONTRACT_DATA"
    case CONTRACT_CODE → "CONTRACT_CODE"
    case CONFIG_SETTING → "CONFIG_SETTING"
    case TTL → "TTL"
    default → error "unknown type"
```

### MergeCounters::operator+=

```
operator+=(delta):
  "Accumulate all merge counter fields"
  MUTATE self preInitEntryProtocolMerges
    += delta.preInitEntryProtocolMerges
  MUTATE self postInitEntryProtocolMerges
    += delta.postInitEntryProtocolMerges
  ... (all 24 counter fields accumulated)
  → self
```

### EvictionResultCandidates::isValid

"Check that eviction scan is based off current
 ledger snapshot and that archival settings have
 not changed"

```
isValid(currLedgerSeq, currLedgerVers, currSas):
  "If eviction scan started before a protocol
   upgrade that changes eviction behavior, we
   need to restart"
  if initialLedgerVers <
       FIRST_PROTOCOL_PERSISTENT_EVICTION
     and currLedgerVers >=
       FIRST_PROTOCOL_PERSISTENT_EVICTION:
    → false

  → initialLedgerSeq == currLedgerSeq
    and initialSas.maxEntriesToArchive
        == currSas.maxEntriesToArchive
    and initialSas.evictionScanSize
        == currSas.evictionScanSize
    and initialSas.startingEvictionScanLevel
        == currSas.startingEvictionScanLevel
```

### EvictionStatistics::recordEvictedEntry

```
recordEvictedEntry(age):
  acquire lock
  MUTATE mNumEntriesEvicted += 1
  MUTATE mEvictedEntriesAgeSum += age
```

### EvictionStatistics::submitMetricsAndRestartCycle

```
submitMetricsAndRestartCycle(currLedgerSeq,
    counters):
  acquire lock

  "Only record metrics if we've seen a complete
   cycle to avoid noise"
  if mCompleteCycle:
    counters.evictionCyclePeriod =
      currLedgerSeq - mEvictionCycleStartLedger
    averageAge = mNumEntriesEvicted == 0
      ? 0
      : mEvictedEntriesAgeSum / mNumEntriesEvicted
    counters.averageEvictedEntryAge = averageAge

  "Reset to start new cycle"
  mCompleteCycle = true
  mEvictedEntriesAgeSum = 0
  mNumEntriesEvicted = 0
  mEvictionCycleStartLedger = currLedgerSeq
```

### bucketEntryToLedgerEntryAndDurabilityType (LiveBucket)

```
bucketEntryToLedgerEntryAndDurabilityType(be):
  if be.type is INITENTRY or LIVEENTRY:
    key = LedgerEntryKey(be.liveEntry())
  else if be.type is DEADENTRY:
    key = be.deadEntry()
  else:
    → error "Unexpected Bucket Meta Entry"

  switch key.type:
    case ACCOUNT → ACCOUNT
    case TRUSTLINE → TRUSTLINE
    case OFFER → OFFER
    case DATA → DATA
    case CLAIMABLE_BALANCE → CLAIMABLE_BALANCE
    case LIQUIDITY_POOL → LIQUIDITY_POOL
    case CONTRACT_DATA:
      if isTemporaryEntry(key):
        → TEMPORARY_CONTRACT_DATA
      else:
        → PERSISTENT_CONTRACT_DATA
    case CONTRACT_CODE → CONTRACT_CODE
    case CONFIG_SETTING → CONFIG_SETTING
    case TTL → TTL
    default → error "Unknown LedgerEntryType"
```

### bucketEntryToLedgerEntryAndDurabilityType (HotArchiveBucket)

```
bucketEntryToLedgerEntryAndDurabilityType(be):
  if be.type is HOT_ARCHIVE_ARCHIVED:
    key = LedgerEntryKey(be.archivedEntry())
  else if be.type is HOT_ARCHIVE_LIVE:
    key = be.key()
  else:
    → error "Unexpected Hot Archive Meta Entry"

  GUARD key.type != CONTRACT_DATA
        and isTemporaryEntry(key)
    → error "HotArchiveBucketEntry is temporary"

  switch key.type:
    case CONTRACT_DATA → PERSISTENT_CONTRACT_DATA
    case CONTRACT_CODE → CONTRACT_CODE
    default → error "Unexpected type in HotArchive"
```

### BucketEntryCounters::count

```
count<BucketT>(be):
  if isBucketMetaEntry(be):
    return    // do not count meta entries
  ledt = bucketEntryToLedgerEntryAndDurabilityType(be)
  MUTATE entryTypeCounts[ledt] += 1
  MUTATE entryTypeSizes[ledt] += xdr_size(be)
```

### updateTypeBoundaries

```
updateTypeBoundaries(currentType, position,
    typeStartOffsets, typeEndOffsets,
    lastTypeSeen):

  "Record first entry in the Bucket"
  if lastTypeSeen is null:
    typeStartOffsets[currentType] = position

  "If we see a new type, we're at a boundary"
  else if currentType != lastTypeSeen:
    typeEndOffsets[lastTypeSeen] = position
    typeStartOffsets[currentType] = position

  lastTypeSeen = currentType
```

### buildTypeRangesMap

```
buildTypeRangesMap(typeStartOffsets,
    typeEndOffsets):
  typeRanges = {}
  for each [type, startOffset] in typeStartOffsets:
    endIt = typeEndOffsets.find(type)
    if endIt exists:
      endOffset = endIt.second
    else:
      "If no entries after this type, upper
       bound is EOF"
      endOffset = MAX_STREAMOFF

    typeRanges[type] = (startOffset, endOffset)

  → typeRanges
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~350   | ~140       |
| Functions     | 13     | 10         |
