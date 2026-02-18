## Pseudocode: stellar-core/src/herder/TxQueueLimiter.cpp

Manages resource limits for the transaction queue, using surge
pricing priority queues to evict low-fee transactions when the
pool exceeds its capacity.

### Helper: computeBetterFee

```
computeBetterFee(evictedBid, tx):
  if evictedBid.numOps != 0
     and feeRate3WayCompare(
       evictedBid.fee, evictedBid.numOps,
       tx.inclusionFee, tx.numOperations) >= 0:
    → computeBetterFee(tx,
        evictedBid.fee, evictedBid.numOps)
        REF: SurgePricingUtils::computeBetterFee
  → 0
```

### TxQueueLimiter (constructor)

```
TxQueueLimiter(multiplier, app, isSoroban):
  mPoolLedgerMultiplier = multiplier
  mIsSoroban = isSoroban
  maxDexOps = app.config.MAX_DEX_TX_OPERATIONS
  if maxDexOps set and not isSoroban:
    mMaxDexOperations = maxDexOps * multiplier
```

### maxScaledLedgerResources

```
maxScaledLedgerResources(isSoroban):
  → saturatedMultiply(
      ledgerManager.maxLedgerResources(isSoroban),
      mPoolLedgerMultiplier)
```

### addTransaction

```
addTransaction(tx):
  ASSERT: tx.isSoroban == mIsSoroban
  version = lastClosedLedgerHeader.ledgerVersion
  mTxs.add(tx, version)
  mTxsToFlood.add(tx, version)
```

### removeTransaction

```
removeTransaction(tx):
  version = lastClosedLedgerHeader.ledgerVersion
  mTxs.erase(tx, version)
  mTxsToFlood.erase(tx, version)
```

### resetBestFeeTxs

```
resetBestFeeTxs(ledgerVersion, seed):
  if mIsSoroban:
    mTxsToFloodLaneConfig =
      SorobanGenericLaneConfig(
        maxScaledLedgerResources(isSoroban))
  else:
    mTxsToFloodLaneConfig =
      DexLimitingLaneConfig(
        maxScaledLedgerResources(isSoroban),
        mMaxDexOperations)
    ASSERT: lane limits size ==
      NUM_CLASSIC_TX_RESOURCES

  mTxsToFlood = SurgePricingPriorityQueue(
    isHighestPriority=true,
    mTxsToFloodLaneConfig, seed)
```

### canAddTx

```
canAddTx(newTx, oldTx, txsToEvict,
    ledgerVersion, broadcastSeed):
  ASSERT: newTx is not null
  ASSERT: newTx.isSoroban == mIsSoroban
  if oldTx:
    ASSERT: oldTx.isSoroban == newTx.isSoroban

  "Cannot normally initialize in constructor
   because maxQueueSizeOps may not be initialized"
  if mTxs == null:
    reset(ledgerVersion)
  if mTxsToFlood == null:
    resetBestFeeTxs(ledgerVersion, broadcastSeed)

  "If txs were evicted, new tx must be better"
  lane = surgePricingLaneConfig.getLane(newTx)
  minFee = max(
    computeBetterFee(
      laneEvictedFee[lane], newTx),
    computeBetterFee(
      laneEvictedFee[GENERIC_LANE], newTx))

  if minFee > 0:
    "return full minimum fee for reporting"
    → (false, minFee +
        (newTx.fullFee - newTx.inclusionFee))

  "Treat old tx resources as discount for
   replacement"
  oldTxDiscount = if oldTx:
    oldTx.getResources(false, ledgerVersion)
  else:
    null

  "Update op limit in case of upgrade"
  surgePricingLaneConfig.updateGenericLaneLimit(
    maxScaledLedgerResources(newTx.isSoroban))

  → mTxs.canFitWithEviction(
      newTx, oldTxDiscount, txsToEvict,
      ledgerVersion)
      REF: SurgePricingPriorityQueue::canFitWithEviction
```

**Calls**: [resetBestFeeTxs](#resetbestfeetxs), [reset](#reset), [Helper: computeBetterFee](#helper-computebetterfee)

### evictTransactions

```
evictTransactions(txsToEvict, txToFit, evictFn):
  version = lastClosedLedgerHeader.ledgerVersion
  resourcesToFit = txToFit.getResources(
    useByteLimitInClassic=false, version)
  txToFitLane = surgePricingLaneConfig.getLane(
    txToFit)
  maxLimits = maxScaledLedgerResources(
    txToFit.isSoroban)

  for each (tx, evictedDueToLaneLimit) in txsToEvict:
    if evictedDueToLaneLimit:
      "all following txs in lane must beat this"
      MUTATE laneEvictedFee[lane(tx)] =
        (tx.inclusionFee, tx.numOperations)
    else:
      "every new tx must beat this"
      MUTATE laneEvictedFee[GENERIC_LANE] =
        (tx.inclusionFee, tx.numOperations)

    evictFn(tx)

    "eviction may remove high-seqnum txs,
     making space sooner than expected"
    if mTxs.totalResources + resourcesToFit
        <= maxLimits:
      if txToFitLane == GENERIC_LANE
         or mTxs.laneResources(txToFitLane)
            + resourcesToFit
            <= laneConfig.laneLimits[txToFitLane]:
        break

  ASSERT: mTxs.totalResources + resourcesToFit
    <= maxLimits
```

### reset

```
reset(ledgerVersion):
  if mIsSoroban:
    @version(≥SOROBAN_PROTOCOL_VERSION):
      mSurgePricingLaneConfig =
        SorobanGenericLaneConfig(
          maxScaledLedgerResources(isSoroban))
    @version(<SOROBAN_PROTOCOL_VERSION):
      ASSERT: mSurgePricingLaneConfig is null
  else:
    mSurgePricingLaneConfig =
      DexLimitingLaneConfig(
        maxScaledLedgerResources(isSoroban),
        mMaxDexOperations)
    ASSERT: lane limits size ==
      NUM_CLASSIC_TX_RESOURCES

  if mSurgePricingLaneConfig is not null:
    mTxs = SurgePricingPriorityQueue(
      isHighestPriority=false,
      mSurgePricingLaneConfig,
      randomSeed)

  resetEvictionState()
```

**Calls**: [resetEvictionState](#resetevictionstate)

### resetEvictionState

```
resetEvictionState():
  if mSurgePricingLaneConfig is not null:
    mLaneEvictedInclusionFee =
      array of (0, 0) for each lane
  else:
    ASSERT: mLaneEvictedInclusionFee is empty
```

### visitTopTxs

```
visitTopTxs(visitor, laneResourcesLeft,
    ledgerVersion, customLimits):
  if mTxsToFlood exists:
    mTxsToFlood.visitTopTxs(visitor,
      laneResourcesLeft, ledgerVersion,
      customLimits)
      REF: SurgePricingPriorityQueue::visitTopTxs
```

### markTxForFlood

```
markTxForFlood(tx, ledgerVersion):
  mTxsToFlood.add(tx, ledgerVersion)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 260    | 160        |
| Functions     | 11     | 11         |
