## Pseudocode: stellar-core/src/herder/SurgePricingUtils.cpp

Implements surge pricing priority queues for transaction selection,
with multi-lane resource accounting and eviction logic for both
classic (DEX-limited) and Soroban transaction sets.

### feeRate3WayCompare (free function)

"Let f1, f2 be fee bids and n1, n2 be op counts.
 Compare f1/n1 vs f2/n2 without truncating division
 by cross-multiplying: f1*n2 vs f2*n1"

```
feeRate3WayCompare(lFeeBid, lNbOps,
    rFeeBid, rNbOps):
  v1 = bigMultiply(lFeeBid, rNbOps)
  v2 = bigMultiply(rFeeBid, lNbOps)
  if v1 < v2: → -1
  if v1 > v2: → 1
  → 0
```

### computeBetterFee

```
computeBetterFee(tx, refFeeBid, refNbOps):
  minFee = INT64_MAX
  v = bigDivide(refFeeBid, tx.numOps,
    refNbOps, ROUND_DOWN)
  if v succeeded and v < INT64_MAX:
    minFee = v + 1
  → minFee
```

### TxComparator (constructor)

```
TxComparator(isGreater, seed):
  mIsGreater = isGreater
  mSeed = seed  // non-test builds only
```

### TxComparator::operator()

```
operator()(tx1, tx2):
  → txLessThan(tx1, tx2) XOR mIsGreater
```

### TxComparator::compareFeeOnly

```
compareFeeOnly(tx1, tx2):
  isLess = feeRate3WayCompare(
    tx1.inclusionFee, tx1.numOps,
    tx2.inclusionFee, tx2.numOps) < 0
  → isLess XOR mIsGreater
```

### TxComparator::txLessThan

```
txLessThan(tx1, tx2):
  cmp = feeRate3WayCompare(tx1, tx2)
  if cmp != 0:
    → cmp < 0
  "break tie with randomized pointer XOR (prod)
   or deterministic hash comparison (test)"
  → tiebreaker(tx1) < tiebreaker(tx2)
```

### SurgePricingPriorityQueue (constructor)

```
SurgePricingPriorityQueue(isHighestPriority,
    settings, comparisonSeed):
  mComparator = TxComparator(isHighestPriority,
    comparisonSeed)
  mLaneConfig = settings
  mLaneLimits = settings.getLaneLimits()
  mTxSortedSets = one sorted set per lane
  ASSERT: mLaneLimits not empty
  mLaneCurrentCount = zero resources per lane
```

### getMostTopTxsWithinLimits

```
getMostTopTxsWithinLimits(txs, laneConfig,
    hadTxNotFittingLane, ledgerVersion):
  queue = new SurgePricingPriorityQueue(
    isHighestPriority=true, laneConfig, randomSeed)

  --- Quick check: do all txs fit? ---
  res = queue.countTxsResources(txs, ledgerVersion)
  totalResources = empty resource
  allFit = true
  for each lane i:
    if res[i] > lane limit[i]:
      allFit = false; break
    totalResources += res[i]
    if totalResources > genericLaneLimit:
      allFit = false; break

  if allFit:
    hadTxNotFittingLane = all false
    → txs (everything fits)

  --- Surge pricing path ---
  add all txs to queue
  visitor = lambda(tx): collect tx → PROCESSED
  queue.popTopTxs(allowGaps=true, visitor,
    laneLeftUnused, hadTxNotFittingLane,
    ledgerVersion)
  → collected txs
```

### visitTopTxs

```
visitTopTxs(visitor, laneLeftUntilLimit,
    ledgerVersion, customLimits):
  popTopTxs(allowGaps=false, visitor,
    laneLeftUntilLimit, hadTxNotFittingLane,
    ledgerVersion, customLimits)
```

### add

```
add(tx, ledgerVersion):
  ASSERT: tx is not null
  lane = laneConfig.getLane(tx)
  inserted = mTxSortedSets[lane].insert(tx)
  if inserted:
    MUTATE mLaneCurrentCount[lane] +=
      laneConfig.getTxResources(tx, ledgerVersion)
```

### countTxsResources

```
countTxsResources(txs, ledgerVersion):
  laneResources = zero for each lane
  for each tx in txs:
    lane = laneConfig.getLane(tx)
    laneResources[lane] +=
      laneConfig.getTxResources(tx, ledgerVersion)
  → laneResources
```

### erase

```
erase(tx, ledgerVersion):
  ASSERT: tx is not null
  lane = laneConfig.getLane(tx)
  it = find tx in mTxSortedSets[lane]
  if found:
    res = laneConfig.getTxResources(tx, version)
    ASSERT: res <= mLaneCurrentCount[lane]
    MUTATE mLaneCurrentCount[lane] -= res
    remove from mTxSortedSets[lane]
```

### popTopTxs

```
popTopTxs(allowGaps, visitor, laneLeftUntilLimit,
    hadTxNotFittingLane, ledgerVersion,
    customLimits):
  limits = customLimits or mLaneLimits
  laneLeftUntilLimit = copy of limits
  hadTxNotFittingLane = all false

  loop:
    currIt = getTop()
    gapSkipped = false

    while not currIt.isEnd:
      tx = currIt.value
      res = laneConfig.getTxResources(tx, version)
      lane = laneConfig.getLane(tx)

      if res > laneLeftUntilLimit[lane]
         or res > laneLeftUntilLimit[GENERIC_LANE]:
        if allowGaps:
          gapSkipped = true
          erase(currIt)
          mark lane as hadTxNotFitting
          break
        else:
          if lane != GENERIC_LANE
             and res > laneLeftUntilLimit[lane]:
            currIt.dropLane()
          else:
            canPopSomeTx = false; break
      else:
        break

    if gapSkipped: continue
    if not canPopSomeTx or currIt.isEnd: break

    tx = currIt.value
    visitResult = visitor(tx)
    if visitResult == PROCESSED:
      laneLeftUntilLimit[GENERIC_LANE] -= res
      if lane != GENERIC_LANE:
        laneLeftUntilLimit[lane] -= res
    else if visitResult == REJECTED:
      hadTxNotFittingLane[GENERIC_LANE] = true
      hadTxNotFittingLane[lane] = true

    erase(currIt)
```

### canFitWithEviction

```
canFitWithEviction(tx, txDiscount, txsToEvict,
    ledgerVersion):
  ASSERT: comparator is not isGreater (min-first)

  lane = laneConfig.getLane(tx)
  txRes = laneConfig.getTxResources(tx, version)
  if txDiscount:
    txRes = subtractNonNegative(txRes, txDiscount)

  GUARD txRes > genericLaneLimit or
    txRes > laneLimits[lane]
      → (false, 0)

  total = totalResources()
  GUARD overflow on total+txRes or lane+txRes
      → (false, 0)

  newTotal = total + txRes
  newLane = mLaneCurrentCount[lane] + txRes

  ASSERT: laneCount[lane] <= total
  ASSERT: laneLimits[lane] <= genericLaneLimit

  if newTotal <= genericLaneLimit
     and newLane <= laneLimits[lane]:
    → (true, 0)  // fits without eviction

  iter = getTop()
  neededTotal = max(0, newTotal - genericLaneLimit)
  neededLane = max(0, newLane - laneLimits[lane])
  ASSERT: neededTotal > 0 or neededLane > 0

  while neededTotal > 0 or neededLane > 0:
    evictedDueToLaneLimit = false
    while not iter.isEnd:
      evictTx = iter.value
      evictLane = laneConfig.getLane(evictTx)

      if lane == GENERIC_LANE
         or lane == evictLane
         or neededTotal > neededLane:
        canEvict = true
      else:
        evictedDueToLaneLimit = true
        canEvict = false

      if not canEvict:
        iter.dropLane()
      else:
        break

    ASSERT: not iter.isEnd

    evictTx = iter.value
    "Evicted tx must have strictly lower fee"
    if not compareFeeOnly(evictTx, tx):
      minFee = computeBetterFee(tx,
        evictTx.inclusionFee, evictTx.numOps)
      → (false, minFee +
          (tx.fullFee - tx.inclusionFee))

    "Cannot evict from same account"
    if tx.sourceID == evictTx.sourceID:
      → (false, 0)

    txsToEvict.add(iter.value,
      evictedDueToLaneLimit)
    neededTotal = subtractNonNeg(neededTotal,
      evictResources)
    if lane == GENERIC or lane == evictLane:
      neededLane = subtractNonNeg(neededLane,
        evictResources)
    if neededTotal == 0 and neededLane == 0:
      → (true, 0)

    iter.advance()

  ASSERT: false  // should not reach here
```

### Iterator::getMutableInnerIter

```
getMutableInnerIter():
  ASSERT: not isEnd
  best = first lane iterator
  for each remaining lane iterator:
    if comparator(it.value, best.value):
      best = it
  → best
```

### Iterator::advance

```
advance():
  it = getMutableInnerIter()
  advance it.second
  if reached end of lane's sorted set:
    remove this lane from iters
```

### Iterator::dropLane

```
dropLane():
  remove current best lane from iters
```

### DexLimitingLaneConfig

```
DexLimitingLaneConfig(limit, dexLimit):
  mUseByteLimit = (limit.size ==
    NUM_CLASSIC_TX_BYTES_RESOURCES)
  mLaneLimits = [limit]
  if dexLimit present:
    append dexLimit to mLaneLimits

getLane(tx):
  if dex lane exists and tx.hasDexOperations:
    → DEX_LANE
  → GENERIC_LANE

getTxResources(tx, version):
  ASSERT: not tx.isSoroban
  → tx.getResources(mUseByteLimit, version)
```

### SorobanGenericLaneConfig

```
SorobanGenericLaneConfig(limit):
  mLaneLimits = [limit]

getLane(tx):
  GUARD not tx.isSoroban → error
  → GENERIC_LANE

getTxResources(tx, version):
  ASSERT: tx.isSoroban
  → tx.getResources(
      useByteLimitInClassic=false, version)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 650    | 210        |
| Functions     | 22     | 22         |
