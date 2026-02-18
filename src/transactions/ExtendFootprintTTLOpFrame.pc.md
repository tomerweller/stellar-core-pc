## Pseudocode: stellar-core/src/transactions/ExtendFootprintTTLOpFrame.cpp

Soroban operation that extends the time-to-live (TTL) of contract data and code entries. Iterates read-only footprint entries, skipping archived/already-extended entries, updates TTL ledger entries, and charges rent fees from the refundable fee pool.

### isOpSupported

```
isOpSupported(header):
  -> protocolVersion >= SOROBAN_PROTOCOL_VERSION
```

### doCheckValidForSoroban

```
doCheckValidForSoroban(networkConfig, appConfig,
                       ledgerVersion, res,
                       diagnosticEvents):
  footprint = parentTx.sorobanResources().footprint

  GUARD footprint.readWrite is not empty
    -> EXTEND_FOOTPRINT_TTL_MALFORMED
    "read-write footprint must be empty"

  for each lk in footprint.readOnly:
    GUARD !isSorobanEntry(lk)
      -> EXTEND_FOOTPRINT_TTL_MALFORMED
      "only entries with TTL can have it extended"

  GUARD extendTo > maxEntryTTL - 1
    -> EXTEND_FOOTPRINT_TTL_MALFORMED
    "TTL extension is too large"

  -> true
```

### apply (ExtendFootprintTTLApplyHelper)

```
apply():
  ASSERT: refundableFeeTracker exists

  "Extend for extendTo more ledgers since current.
   Current ledger has to be paid for."
  newLiveUntilLedgerSeq =
    ledgerSeq + op.extendTo

  entryRentChanges = []
  for each lk in footprint.readOnly:
    ttlKey = getTTLKey(lk)
    ttlEntry = load(ttlKey)

    "Skip archived entries and missing entries;
     more beneficial to extend as many as possible"
    if !ttlEntry or !isLive(ttlEntry, ledgerSeq):
      continue

    currLiveUntil = ttlEntry.liveUntilLedgerSeq
    if currLiveUntil >= newLiveUntilLedgerSeq:
      continue

    entry = load(lk)
    ASSERT: entry exists

    entrySize = xdr_size(entry)

    if !validateContractLedgerEntry(lk, entrySize,
         sorobanConfig, ...):
      -> EXTEND_FOOTPRINT_TTL_RESOURCE_LIMIT_EXCEEDED

    if !checkReadBytesResourceLimit(entrySize):
      -> false

    append rent change to entryRentChanges:
      (entry, entrySize,
       currLiveUntil, newLiveUntilLedgerSeq)

    MUTATE ttlEntry liveUntilLedgerSeq =
      newLiveUntilLedgerSeq
    upsert(ttlKey, ttlEntry)

  rentFee = compute_rent_fee(entryRentChanges, ...)

  if !refundableFeeTracker.consumeRefundable(
       0, rentFee, ...):
    -> EXTEND_FOOTPRINT_TTL_INSUFFICIENT_REFUNDABLE_FEE

  -> EXTEND_FOOTPRINT_TTL_SUCCESS
```

**Calls**: [validateContractLedgerEntry](TransactionUtils.pc.md#validatecontractledgerentry), [checkReadBytesResourceLimit](#checkreadbytesresourcelimit-prev23)

### checkReadBytesResourceLimit (PreV23)

```
checkReadBytesResourceLimit(entrySize):
  mLedgerReadByte += entrySize
  if resources.diskReadBytes < mLedgerReadByte:
    -> EXTEND_FOOTPRINT_TTL_RESOURCE_LIMIT_EXCEEDED
  -> true
```

### checkReadBytesResourceLimit (Parallel/V23+)

```
checkReadBytesResourceLimit(entrySize):
  -> true
  NOTE: Byte limits not checked in parallel mode
```

### doParallelApply

```
doParallelApply(app, threadState, ...):
  ASSERT: protocolVersion >=
    PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION

  helper = ParallelApplyHelper(...)
  if helper.apply():
    -> {true, helper.takeOpEntryMap()}
  else:
    -> {false, {}}
```

**Calls**: [apply](#apply-extendfootprintttlapplyhelper)

### doApplyForSoroban

```
doApplyForSoroban(app, ltx, sorobanConfig,
                  prngSeed, res, refundableFee,
                  opMeta):
  ASSERT: protocolVersion <
    PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION

  helper = PreV23ApplyHelper(...)
  -> helper.apply()
```

**Calls**: [apply](#apply-extendfootprintttlapplyhelper)

### isSoroban

```
isSoroban():
  -> true
```

### getThresholdLevel

```
getThresholdLevel():
  -> LOW
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~250   | ~100       |
| Functions     | 10     | 10         |
