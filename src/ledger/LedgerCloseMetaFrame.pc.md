## Pseudocode: stellar-core/src/ledger/LedgerCloseMetaFrame.cpp

Version-aware wrapper around LedgerCloseMeta XDR that
dispatches to v0, v1, or v2 internal structure based on
protocol version at ledger close time.

### LedgerCloseMetaFrame (constructor)

```
LedgerCloseMetaFrame(protocolVersion):
  mVersion = 0

  if protocolVersion >= PARALLEL_SOROBAN_PHASE:
    mVersion = 2
  else if protocolVersion >= SOROBAN_PROTOCOL:
    mVersion = 1

  mLedgerCloseMeta.v(mVersion)
```

### ledgerHeader

```
ledgerHeader():
  switch mVersion:
    case 0: → meta.v0.ledgerHeader
    case 1: → meta.v1.ledgerHeader
    case 2: → meta.v2.ledgerHeader
    default: ASSERT: false
```

### reserveTxProcessing

```
reserveTxProcessing(n):
  switch mVersion:
    case 0: meta.v0.txProcessing.reserve(n)
    case 1: meta.v1.txProcessing.reserve(n)
    case 2: meta.v2.txProcessing.reserve(n)
    default: ASSERT: false
```

### pushTxFeeProcessing

```
pushTxFeeProcessing(feeProcessing):
  switch mVersion:
    case 0/1/2:
      append empty entry to txProcessing
      set last entry.feeProcessing = feeProcessing
    default: ASSERT: false
```

### setTxProcessingMetaAndResultPair

```
setTxProcessingMetaAndResultPair(
    txMeta, resultPair, index):
  switch mVersion:
    case 0/1/2:
      txp = txProcessing[index]
      txp.txApplyProcessing = txMeta
      txp.result = resultPair
    default: ASSERT: false
```

### setPostTxApplyFeeProcessing

```
setPostTxApplyFeeProcessing(changes, index):
  ASSERT: mVersion == 2
  meta.v2.txProcessing[index]
    .postTxApplyFeeProcessing = changes
```

### upgradesProcessing

```
upgradesProcessing():
  switch mVersion:
    case 0: → meta.v0.upgradesProcessing
    case 1: → meta.v1.upgradesProcessing
    case 2: → meta.v2.upgradesProcessing
    default: ASSERT: false
```

### populateTxSet

```
populateTxSet(txSet):
  switch mVersion:
    case 0: txSet.toXDR(meta.v0.txSet)
    case 1: txSet.toXDR(meta.v1.txSet)
    case 2: txSet.toXDR(meta.v2.txSet)
    default: ASSERT: false
```

**Calls**: [TxSetXDRFrame::toXDR](../../herder/TxSetFrame.pc.md#toXDR)

### populateEvictedEntries

```
populateEvictedEntries(evictedState):
  ASSERT: mVersion == 1 OR mVersion == 2
  evictedKeys = meta.v{mVersion}.evictedKeys

  for each key in evictedState.deletedKeys:
    ASSERT: isTemporaryEntry(key)
         OR key.type == TTL
    append key to evictedKeys

  for each entry in evictedState.archivedEntries:
    ASSERT: isPersistentEntry(entry.data)
    append LedgerEntryKey(entry) to evictedKeys
```

### setNetworkConfiguration

```
setNetworkConfiguration(networkConfig, emitExtV1):
  ASSERT: mVersion == 1 OR mVersion == 2

  totalByteSizeOfLiveSorobanState =
    networkConfig.getAverageSorobanStateSize()

  if emitExtV1:
    ext.v(1)
    ext.v1.sorobanFeeWrite1KB =
      networkConfig.feeRent1KB()
```

### getXDR

```
getXDR():
  → mLedgerCloseMeta
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 215    | 72         |
| Functions     | 10     | 10         |
