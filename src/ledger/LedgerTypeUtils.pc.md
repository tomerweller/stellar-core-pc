## Pseudocode: stellar-core/src/ledger/LedgerTypeUtils.cpp

Utility functions for working with ledger entry types,
particularly TTL (time-to-live) entries for Soroban contracts.

### isLive

```
isLive(entry, cutoffLedger):
  ASSERT: entry.type == TTL
  → entry.liveUntilLedgerSeq >= cutoffLedger
```

### getTTLKey (from entry)

```
getTTLKey(entry):
  → getTTLKey(LedgerEntryKey(entry))
```

**Calls**: [getTTLKey](#getTTLKey-from-key)

### getTTLKey (from key)

```
getTTLKey(key):
  ASSERT: key.type == CONTRACT_CODE
       OR key.type == CONTRACT_DATA
  ttlKey.type = TTL
  ttlKey.keyHash = sha256(xdr_serialize(key))
  → ttlKey
```

### getTTLEntryForTTLKey

```
getTTLEntryForTTLKey(ttlKey, ttl):
  ASSERT: ttlKey.type == TTL
  ttlEntry.type = TTL
  ttlEntry.keyHash = ttlKey.keyHash
  ttlEntry.liveUntilLedgerSeq = ttl
  → ttlEntry
```

### ledgerEntrySizeForRent

```
ledgerEntrySizeForRent(entry, entryXdrSize,
                       ledgerVersion, sorobanConfig):
  isCodeEntry = isContractCodeEntry(entry.data)
  entrySizeForRent = entryXdrSize

  @version(≥23):
    if isCodeEntry:
      memorySize =
        contract_code_memory_size_for_rent(
          CURRENT_PROTOCOL_VERSION,
          ledgerVersion,
          entry.contractCode,
          sorobanConfig.cpuCostParams,
          sorobanConfig.memCostParams)
      totalSize = entrySizeForRent + memorySize
      entrySizeForRent = min(totalSize, UINT32_MAX)

  → entrySizeForRent
```

**Calls**: [rust_bridge::contract_code_memory_size_for_rent](../../rust/RustBridge.pc.md#contract_code_memory_size_for_rent)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 55     | 30         |
| Functions     | 5      | 5          |
