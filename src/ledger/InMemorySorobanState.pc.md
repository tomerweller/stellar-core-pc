## Pseudocode: stellar-core/src/ledger/InMemorySorobanState.cpp

In-memory cache of all Soroban contract state (ContractData,
ContractCode, and TTL entries). Entries are loaded from the
bucket list snapshot at startup, then incrementally updated
as ledgers close. TTLs are co-located with their parent entry.

### Helper: contractCodeSizeForRent

```
contractCodeSizeForRent(entry, sorobanConfig, ledgerVer):
  ASSERT: entry.type == CONTRACT_CODE
  "in-memory state size accounting is only used
   starting from protocol 23, but cache may be
   populated earlier"
  ledgerVersionForSize = max(ledgerVer, 23)
  → ledgerEntrySizeForRent(entry,
      xdr_size(entry), ledgerVersionForSize,
      sorobanConfig)
```

### TTLData::isDefault

```
isDefault():
  if liveUntilLedgerSeq == 0:
    ASSERT: lastModifiedLedgerSeq == 0
    → true
  else:
    ASSERT: lastModifiedLedgerSeq != 0
    → false
```

### isInMemoryType

```
isInMemoryType(key):
  → key.type in {CONTRACT_DATA, CONTRACT_CODE, TTL}
```

### get

```
get(ledgerKey):
  switch ledgerKey.type:
    CONTRACT_DATA:
      find in mContractDataEntries
      → entry.ledgerEntry or null
    CONTRACT_CODE:
      keyHash = getTTLKey(ledgerKey).keyHash
      find in mContractCodeEntries
      → entry.ledgerEntry or null
    TTL:
      → getTTL(ledgerKey)
    default: error "invalid key type"
```

### createContractDataEntry

```
createContractDataEntry(entry):
  ASSERT: entry.type == CONTRACT_DATA
  ASSERT: entry not already in map

  ttlKey = getTTLKey(entry.key)
  ttlData = default

  if ttlKey in mPendingTTLs:
    "Found orphaned TTL — adopt it"
    ttlData = TTLData from pending
    remove from mPendingTTLs

  updateStateSizeOnEntryUpdate(
    0, xdr_size(entry), isCode=false)
  insert into mContractDataEntries
```

### updateContractData

```
updateContractData(entry):
  ASSERT: entry.type == CONTRACT_DATA
  find existing in mContractDataEntries
  ASSERT: found AND has ledgerEntry

  oldSize = xdr_size(existing)
  newSize = xdr_size(entry)
  updateStateSizeOnEntryUpdate(
    oldSize, newSize, isCode=false)

  preservedTTL = existing.ttlData
  erase old, insert with new data + preservedTTL
```

### deleteContractData

```
deleteContractData(key):
  ASSERT: key.type == CONTRACT_DATA
  find in mContractDataEntries
  ASSERT: found AND has ledgerEntry
  updateStateSizeOnEntryUpdate(
    xdr_size(entry), 0, isCode=false)
  erase from map
```

### createContractCodeEntry

```
createContractCodeEntry(entry, sorobanConfig,
    ledgerVersion):
  ASSERT: entry.type == CONTRACT_CODE
  keyHash = getTTLKey(entry).keyHash
  ASSERT: not already in mContractCodeEntries

  ttlData = default
  if ttlKey in mPendingTTLs:
    adopt TTL, remove from pending

  entrySize = contractCodeSizeForRent(
    entry, sorobanConfig, ledgerVersion)
  updateStateSizeOnEntryUpdate(
    0, entrySize, isCode=true)
  insert into mContractCodeEntries
```

### updateContractCode

```
updateContractCode(entry, sorobanConfig,
    ledgerVersion):
  ASSERT: entry.type == CONTRACT_CODE
  find existing by keyHash
  ASSERT: found

  newEntrySize = contractCodeSizeForRent(
    entry, sorobanConfig, ledgerVersion)
  updateStateSizeOnEntryUpdate(
    existing.sizeBytes, newEntrySize, isCode=true)

  preserveTTL = existing.ttlData
  ASSERT: TTL is not default
  replace entry with new data + preservedTTL
```

### deleteContractCode

```
deleteContractCode(key):
  ASSERT: key.type == CONTRACT_CODE
  find by keyHash
  ASSERT: found
  updateStateSizeOnEntryUpdate(
    existing.sizeBytes, 0, isCode=true)
  erase from map
```

### createTTL

```
createTTL(ttlEntry):
  ASSERT: ttlEntry.type == TTL
  newTtlData = TTLData from ttlEntry

  dataIt = find in mContractDataEntries
  if found:
    ASSERT: existing TTL is default
    update data entry with new TTL
  else:
    codeIt = find in mContractCodeEntries
    if found:
      ASSERT: existing TTL is default
      update code entry with new TTL
    else:
      "No data or code yet — store for later"
      insert into mPendingTTLs
```

### updateTTL

```
updateTTL(ttlEntry):
  ASSERT: ttlEntry.type == TTL
  newTtlData = TTLData from ttlEntry

  dataIt = find in mContractDataEntries
  if found:
    updateContractDataTTL(dataIt, newTtlData)
  else:
    codeIt = find in mContractCodeEntries
    ASSERT: found
    codeIt.ttlData = newTtlData
```

### getTTL

```
getTTL(ledgerKey):
  ASSERT: ledgerKey.type == TTL
  ASSERT: mPendingTTLs is empty

  check mContractDataEntries by key
  if found: → construct TTL entry from ttlData

  check mContractCodeEntries by keyHash
  if found: → construct TTL entry from ttlData

  → null
```

### initializeStateFromSnapshot

```
initializeStateFromSnapshot(snap, ledgerVersion):
  ASSERT: all maps empty

  if ledgerVersion >= SOROBAN_PROTOCOL:
    sorobanConfig = loadFromLedger(snap)
    deletedKeys = empty set

    shouldAddToMap(bucketEntry, expectedType):
      if DEADENTRY: add to deletedKeys → false
      ASSERT: LIVEENTRY or INITENTRY
      → key not in deletedKeys

    scan CONTRACT_DATA entries:
      if shouldAdd AND not already in state:
        createContractDataEntry(entry)

    scan TTL entries:
      if shouldAdd AND not already has TTL:
        createTTL(entry)

    scan CONTRACT_CODE entries:
      if shouldAdd AND not already in state:
        createContractCodeEntry(entry,
          sorobanConfig, ledgerVersion)

  mLastClosedLedgerSeq = snap.ledgerSeq
  checkUpdateInvariants()
```

**Calls**: [SorobanNetworkConfig::loadFromLedger](NetworkConfig.pc.md#loadFromLedger), [SearchableSnapshot::scanForEntriesOfType](../../bucket/SearchableBucketList.pc.md#scanForEntriesOfType)

### updateState

```
updateState(initEntries, liveEntries, deadEntries,
    header, sorobanConfig, metrics):
  ASSERT: lastClosedLedgerSeq + 1 == header.seq
  mLastClosedLedgerSeq = header.seq

  if header.version >= SOROBAN_PROTOCOL:
    ASSERT: sorobanConfig present

    for each entry in initEntries:
      if CONTRACT_DATA: createContractDataEntry
      if CONTRACT_CODE: createContractCodeEntry
      if TTL: createTTL

    for each entry in liveEntries:
      if CONTRACT_DATA: updateContractData
      if CONTRACT_CODE: updateContractCode
      if TTL: updateTTL

    for each key in deadEntries:
      if CONTRACT_DATA: deleteContractData
      if CONTRACT_CODE: deleteContractCode
      NOTE: TTLs not evicted separately

  checkUpdateInvariants()
  reportMetrics(metrics)
```

### recomputeContractCodeSize

```
recomputeContractCodeSize(sorobanConfig, ledgerVer):
  for each (_, entry) in mContractCodeEntries:
    newSize = contractCodeSizeForRent(
      entry, sorobanConfig, ledgerVer)
    updateStateSizeOnEntryUpdate(
      entry.sizeBytes, newSize, isCode=true)
    entry.sizeBytes = newSize
```

### updateStateSizeOnEntryUpdate

```
updateStateSizeOnEntryUpdate(oldSize, newSize,
    isContractCode):
  delta = newSize - oldSize
  if isContractCode:
    ASSERT: mContractCodeStateSize + delta >= 0
    ASSERT: no overflow
    MUTATE mContractCodeStateSize += delta
  else:
    ASSERT: mContractDataStateSize + delta >= 0
    ASSERT: no overflow
    MUTATE mContractDataStateSize += delta
```

### checkUpdateInvariants

```
checkUpdateInvariants():
  "No TTLs should be orphaned after an update"
  ASSERT: mPendingTTLs is empty
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 530    | 165        |
| Functions     | 22     | 20         |
