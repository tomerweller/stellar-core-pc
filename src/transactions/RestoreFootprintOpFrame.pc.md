## Pseudocode: stellar-core/src/transactions/RestoreFootprintOpFrame.cpp

Soroban operation that restores archived persistent contract data/code entries. Iterates the read-write footprint, restoring entries from either the live bucket list (pre-v23) or the hot archive (v23+), updating TTLs to the minimum persistent TTL, and charging rent fees from the refundable fee pool.

### isOpSupported

```
→ protocolVersion >= SOROBAN_PROTOCOL_VERSION
```

### doCheckValidForSoroban

```
footprint = parentTx.sorobanResources().footprint

GUARD footprint.readOnly is not empty
  → RESTORE_FOOTPRINT_MALFORMED
  "read-only footprint must be empty"

for each lk in footprint.readWrite:
  GUARD !isPersistentEntry(lk)
    → RESTORE_FOOTPRINT_MALFORMED
    "only persistent Soroban entries can be restored"

→ true
```

### apply (RestoreFootprintApplyHelper)

```
apply():
  resources = parentTx.sorobanResources()
  footprint = resources.footprint
  ledgerSeq = getLedgerSeq()
  archivalSettings = sorobanConfig.stateArchivalSettings()

  "Extend the TTL on the restored entry to minimum
   TTL, including the current ledger."
  restoredLiveUntilLedger =
    ledgerSeq + archivalSettings.minPersistentTTL - 1

  entryRentChanges = []

  for each lk in footprint.readWrite:
    ttlKey = getTTLKey(lk)
    ttlEntryOpt = load(ttlKey)

    if !ttlEntryOpt:
      "This entry has already been restored then deleted"
      if entryWasRestored(lk):
        continue
      hotArchiveEntryOpt = getHotArchiveEntry(lk)
      if !hotArchiveEntryOpt:
        "Neither live nor hot entry exists, skip"
        NOTE: hot entry never exists in pre-23
        continue
    else if isLive(ttlEntryOpt, ledgerSeq):
      "Skip entry if it's already live"
      continue

    "We should either have an entry to restore
     from hot or live BL"
    ASSERT: hotArchiveEntryOpt OR ttlEntryOpt

    "We must load the ContractCode/ContractData entry
     for fee purposes, as restore is considered a write"
    if hotArchiveEntryOpt:
      entry = hotArchiveEntryOpt
      if protocol23CorruptionDataVerifier configured:
        verify restoration of corrupted entry
      entry.lastModifiedLedgerSeq = ledgerSeq
      entrySize = xdr_size(entry)
    else:
      entryLeOpt = load(lk)
      ASSERT: entryLeOpt exists
      entry = entryLeOpt
      entrySize = xdr_size(entry)

    ledgerReadByte += entrySize
    GUARD resources.diskReadBytes < ledgerReadByte
      → RESOURCE_LIMIT_EXCEEDED
      "operation byte-read resources exceeds amount"

    ledgerWriteByte += entrySize
    GUARD !validateContractLedgerEntry(lk, entrySize,
        sorobanConfig, ...)
      → RESOURCE_LIMIT_EXCEEDED

    GUARD resources.writeBytes < ledgerWriteByte
      → RESOURCE_LIMIT_EXCEEDED
      "operation byte-write resources exceeds amount"

    append rent change to entryRentChanges:
      (entry, entrySize,
       entryLiveUntilLedger = null,
       newLiveUntilLedger = restoredLiveUntilLedger)

    restoreEntry(lk, entry, ttlKey, ttlEntryOpt,
                 restoredLiveUntilLedger)

  rentFee = compute_rent_fee(entryRentChanges, ...)

  GUARD !refundableFeeTracker.consumeRefundable(
      0, rentFee, ...)
    → INSUFFICIENT_REFUNDABLE_FEE

  → RESTORE_FOOTPRINT_SUCCESS
```

**Calls**: [validateContractLedgerEntry](TransactionUtils.pc.md#validatecontractledgerentry), [restoreEntry](#restoreentry-prev23), [restoreEntry](#restoreentry-parallelv23)

### restoreEntry (PreV23)

```
restoreEntry(lk, entry, ttlKey, ttlEntryOpt,
             restoredLiveUntilLedger):
  "There is no hot archive pre-23"
  ltx.restoreFromLiveBucketList(entry,
    restoredLiveUntilLedger)
```

NOTE: Pre-v23, `getHotArchiveEntry` always returns null and `entryWasRestored` always returns false.

### restoreEntry (Parallel/V23+)

```
restoreEntry(lk, entry, ttlKey, ttlEntryOpt,
             restoredLiveUntilLedger):
  if !ttlEntryOpt:
    "hot archive restore"
    upsert(lk, entry)
    ttlEntry = makeTTLEntry(ttlKey,
      restoredLiveUntilLedger)
    upsert(ttlKey, ttlEntry)
    addHotArchiveRestore(lk, entry, ttlKey, ttlEntry)
  else:
    "live bucket list restore - just update TTL"
    ttlEntry = ttlEntryOpt
    MUTATE ttlEntry liveUntilLedgerSeq =
      restoredLiveUntilLedger
    upsert(ttlKey, ttlEntry)
    addLiveBucketlistRestore(lk, entry, ttlKey,
      ttlEntry)
```

### doParallelApply

```
doParallelApply(app, threadState, ...):
  ASSERT: protocolVersion >=
    PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION
  ASSERT: refundableFeeTracker exists

  helper = ParallelApplyHelper(...)
  success = helper.apply()
  → helper.takeResults(success)
```

**Calls**: [apply](#apply-restorefootprintapplyhelper)

### doApplyForSoroban

```
doApplyForSoroban(app, ltx, sorobanConfig, ...):
  ASSERT: protocolVersion <
    PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION
  ASSERT: refundableFeeTracker exists

  helper = PreV23ApplyHelper(...)
  → helper.apply()
```

**Calls**: [apply](#apply-restorefootprintapplyhelper)

### isSoroban

```
→ true
```

### getThresholdLevel

```
→ LOW
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~300 | ~120 |
| Functions | 10 | 8 |
