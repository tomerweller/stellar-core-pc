## Pseudocode: stellar-core/src/ledger/P23HotArchiveBug.cpp

Handles the protocol 23 hot archive corruption bug. Provides
three main capabilities: (1) applying fixes to corrupted hot
archive entries on p24 upgrade, (2) verifying corruption data
during catchup, and (3) reconciling SAC balance discrepancies.

### addHotArchiveBatchWithP23HotArchiveFix

```
addHotArchiveBatchWithP23HotArchiveFix(
    ltx, app, header, archivedEntries,
    restoredEntries):
  currentBatchKeys = set of keys from archivedEntries

  updatedArchivedEntries = copy of archivedEntries

  hotArchiveSnapshot = app.copySearchable
    HotArchiveBucketListSnapshot()

  for each i in 0..CORRUPTED_ENTRIES_COUNT:
    corruptedEntry = decode(CORRUPTED_ENTRIES[i])
    fixedEntry = decode(CORRECT_STATE[i])
    ASSERT: keys match

    hotArchiveEntry = hotArchiveSnapshot
      .load(corruptedEntryKey)
    if hotArchiveEntry not found:
      skip (warn)
      continue

    ASSERT: hotArchiveEntry == corruptedEntry
    ASSERT: entry not in live state (ltx)
    ASSERT: entry not in current batch
    append fixedEntry to updatedArchivedEntries

  if p23CorruptionVerifier exists:
    verifier.verifyEntryFixesOnP24Upgrade(
      updatedArchivedEntries)

  app.bucketManager.addHotArchiveBatch(
    app, header, updatedArchivedEntries,
    restoredEntries)
```

**Calls**: [BucketManager::addHotArchiveBatch](../../bucket/BucketManager.pc.md#addHotArchiveBatch)

### Protocol23CorruptionDataVerifier::loadFromFile

```
loadFromFile(path):
  open CSV file at path
  GUARD file not open → false
  skip header line
  for each line:
    if not parseLine(line) → false
  verifyHardcodedData()
  → true
```

### Protocol23CorruptionDataVerifier::parseLine

```
parseLine(line, lineNumber):
  fields = split line by ','
  GUARD fields.size != 5 → false
  strip trailing CR from last field

  ledgerKey = decode_base64(fields[0])
  correctEntry = decode_base64(fields[1])
  corruptedEntry = decode_base64(fields[2])
  evictedSeq = parse_uint(fields[3])
  isRestored = (fields[4] != "not-restored")
  restoredSeq = parse_uint(fields[4]) if restored

  store (ledgerKey → (correct, corrupted))
    in mKeyToEntries
  store (evictedSeq → keys) in mEvictedSeqToKeys
  if restored:
    store (key → restoredSeq) in mKeyToRestoredSeq
  else:
    add key to mNotRestoredKeys
  → true
```

### verifyHardcodedData

```
verifyHardcodedData():
  build corruptedMap and correctMap from
    hardcoded arrays
  ASSERT: sizes match
  ASSERT: all keys in corruptedMap exist in correctMap

  for each (key, (correct, corrupted)) in CSV data:
    ASSERT: key in corruptedMap
    ASSERT: CSV corrupted == hardcoded corrupted
    ASSERT: key in correctMap
    ASSERT: CSV correct == hardcoded correct
```

### verifyRestorationOfCorruptedEntry

```
verifyRestorationOfCorruptedEntry(
    restoredKey, restoredEntry, ledgerSeq,
    protocolVersion):
  GUARD protocolVersion != 23 → return

  acquire lock

  restoredIter = mKeyToRestoredSeq.find(restoredKey)
  if found:
    ASSERT: restoredIter.ledgerSeq == ledgerSeq
    ASSERT: restoredEntry == corruptedEntry from CSV
    ASSERT: key not already restored
    mark key as restored during catchup

  ASSERT: key NOT in mNotRestoredKeys
```

### verifyArchivalOfCorruptedEntry

```
verifyArchivalOfCorruptedEntry(
    evictedState, app, ledgerSeq, protocolVersion):
  GUARD protocolVersion != 23 → return

  acquire lock

  liveDatabase = copySearchableLiveBucketList()
  incorrectlyEvictedKeys =
    mEvictedSeqToKeys[ledgerSeq] or empty

  for each evictedEntry in evictedState.archivedEntries:
    databaseEntry = liveDatabase.load(entryKey)
    ASSERT: databaseEntry exists

    if databaseEntry != evictedEntry:
      ASSERT: key in incorrectlyEvictedKeys
      ASSERT: databaseEntry == CSV correct
      ASSERT: evictedEntry == CSV corrupted
      remove from incorrectlyEvictedKeys
      ASSERT: key not already evicted
      mark key as evicted during catchup

  ASSERT: incorrectlyEvictedKeys is empty
```

### verifyEntryFixesOnP24Upgrade

```
verifyEntryFixesOnP24Upgrade(entryBatch):
  ASSERT: batch.size == mNotRestoredKeys.size

  for each entry in entryBatch:
    ASSERT: key in mNotRestoredKeys
    ASSERT: entry == correctEntry from CSV
```

### Protocol23CorruptionEventReconciler (constructor)

```
Protocol23CorruptionEventReconciler(networkID):
  for each i in CORRUPTED_AFFECTED_ASSETS:
    asset = decode(AFFECTED_ASSETS[i])
    address = getAssetContractID(networkID, asset)
    mSACAssetMap[address] = asset

  for each i in CORRUPTED_ENTRIES:
    corruptedEntry = decode(CORRUPTED_ENTRIES[i])
    correctEntry = decode(CORRECT_STATE[i])
    mKeyToEntries[key] = (correct, corrupted)
```

### getSACBalance

```
getSACBalance(ledgerEntry):
  ASSERT: type == CONTRACT_DATA
  ASSERT: durability == PERSISTENT
  ASSERT: key is SCVec of size 2
  ASSERT: key[0] == "Balance" symbol
  ASSERT: key[1] is SC_ADDRESS
  ASSERT: val is SCMap of size 3
  ASSERT: val[0].key == "amount" symbol
  ASSERT: val[0].val is I128
  ASSERT: hi == 0 (fits in int64)
  → (lo as int64, balanceOwner address)
```

### getSACReconciliationEventAndTrackDiff

```
getSACReconciliationEventAndTrackDiff(
    restoredKey, restoredEntry,
    ledgerSeq, protocolVersion):
  GUARD protocolVersion != 23 → null
  acquire lock

  GUARD key not in mKeyToEntries → null
  GUARD entry type != CONTRACT_DATA → null
  GUARD contractId not in mSACAssetMap → null

  restoredBalance = getSACBalance(restoredEntry)
  ASSERT: restoredEntry == corruptedEntry
  correctBalance = getSACBalance(correctEntry)
  ASSERT: balance addresses match

  if amounts equal → null

  diff = restored.amount - correct.amount
  track diff in mReconciliationAmounts
  → SACReconciliationInfo(asset, address, diff)
```

### hasReconciliationAmount

```
hasReconciliationAmount(asset, address, amount):
  GUARD address not in mReconciliationAmounts → false
  GUARD asset not in address map → false
  for each tracked amount:
    if i128_equals(amount, tracked) → true
  → false
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 500    | 120        |
| Functions     | 12     | 12         |
