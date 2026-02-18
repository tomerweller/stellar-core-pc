## Pseudocode: stellar-core/src/herder/TransactionQueue.cpp

Transaction queue managing pending transactions per source account, with
fee-based eviction, arbitrage damping, rate-limited flooding, and
per-account replace-by-fee logic. Supports both classic and Soroban
transaction queues as subclasses.

CONST FEE_MULTIPLIER = 10  // replace-by-fee threshold

---

### Helper: canReplaceByFee

"returns true, if a transaction can be replaced by another"
"minFee is set when returning false, and is the smallest full fee
that would allow replace by fee to succeed"
"Note that replace-by-fee logic is done on inclusion fee"

```
canReplaceByFee(tx, oldTx, out minFee):
  newFee = tx.inclusionFee
  newNumOps = max(1, tx.numOperations)
  oldFee = oldTx.inclusionFee
  oldNumOps = max(1, oldTx.numOperations)

  "newFee / newNumOps >= FEE_MULTIPLIER * oldFee / oldNumOps"
  "is equivalent to"
  "newFee * oldNumOps >= FEE_MULTIPLIER * oldFee * newNumOps"
  oldTotalFee = bigMultiply(oldFee, newNumOps)
  minFeeN = oldTotalFee * FEE_MULTIPLIER

  result = newFee >= 0
           AND bigMultiply(newFee, oldNumOps) >= minFeeN
  if NOT result:
    if NOT bigDivide128(minFee, minFeeN,
                        oldNumOps, ROUND_UP):
      minFee = INT64_MAX
    else:
      "Add the potential flat component"
      minFee += tx.fullFee - tx.inclusionFee
  → result
```

**Calls**: `bigMultiply`, `bigDivide128`

---

### Helper: isDuplicateTx

```
isDuplicateTx(oldTx, newTx):
  if oldTx.envelopeType == newTx.envelopeType:
    → oldTx.fullHash == newTx.fullHash
  else if oldTx.envelopeType == TX_FEE_BUMP:
    feeBump = cast oldTx to FeeBumpTransactionFrame
    → feeBump.innerFullHash == newTx.fullHash
  → false
```

---

### Helper: containsFilteredOperation

```
containsFilteredOperation(ops, filteredTypes):
  → any op in ops where
      op.type is in filteredTypes
```

---

### TransactionQueue (constructor)

```
TransactionQueue(app, pendingDepth, banDepth,
                 poolLedgerMultiplier, isSoroban):
  txQueueLimiter = new TxQueueLimiter(
    poolLedgerMultiplier, app, isSoroban)
  filteredTypes = config.EXCLUDE_TRANSACTIONS_CONTAINING_OPERATION_TYPE
  broadcastSeed = random uniform [0, UINT64_MAX]
```

**Calls**: `TxQueueLimiter::TxQueueLimiter`

---

### ClassicTransactionQueue (constructor)

```
ClassicTransactionQueue(app, pendingDepth,
                        banDepth, poolLedgerMultiplier):
  base = TransactionQueue(app, pendingDepth,
    banDepth, poolLedgerMultiplier, isSoroban=false)
  "Arb tx damping is only relevant to classic txs"
  initialize arbTx metrics counters
  initialize sizeByAge counters [0..pendingDepth)
  initialize queue metrics (banned, sum, count,
    self-sum, self-count, evicted, filtered, etc.)
  broadcastOpCarryover = [empty classic resource]
```

---

### SorobanTransactionQueue (constructor)

```
SorobanTransactionQueue(app, pendingDepth, banDepth,
                        poolLedgerMultiplier,
                        keysToFilter):
  base = TransactionQueue(app, pendingDepth,
    banDepth, poolLedgerMultiplier, isSoroban=true)
  initialize sizeByAge counters [0..pendingDepth)
  initialize queue metrics (soroban-specific)
  broadcastOpCarryover = [empty soroban resource]
  keysToFilter = keysToFilter
```

---

### sourceAccountPending

```
sourceAccountPending(accountID):
  → accountID exists in accountStates
```

---

### canAdd

```
canAdd(tx, out stateIter, out txsToEvict):
  GUARD isBanned(tx.fullHash)
    → TRY_AGAIN_LATER
  GUARD isFiltered(tx)
    → FILTERED
  GUARD NOT tx.validateSorobanTxForFlooding(keysToFilter)
    → FILTERED (increment filtered-due-to-fp-keys)

  GUARD tx.fullFee < 0 OR tx.inclusionFee < 0
    → ERROR(txMALFORMED)

  stateIter = accountStates.find(tx.sourceID)
  currentTx = null
  ledgerVersion = lastClosedLedger.header.ledgerVersion

  if stateIter exists:
    transaction = stateIter.transaction
    if transaction exists:
      currentTx = transaction.tx

      GUARD isDuplicateTx(currentTx, tx)
        → DUPLICATE

      "Any transaction older than current one is invalid"
      GUARD tx.seqNum < currentTx.seqNum
        → ERROR(txBAD_SEQ)

      "Before rejecting Soroban due to source account
       limit, check validity of declared resources"
      if tx.isSoroban:
        GUARD NOT tx.checkSorobanResources(
            sorobanNetworkConfig, ledgerVersion,
            diagnosticEvents)
          → ERROR(txSOROBAN_INVALID, diagnostics)

      if tx.envelopeType != TX_FEE_BUMP:
        "Already a tx in queue, reject any new tx"
        → TRY_AGAIN_LATER
      else:
        GUARD tx.seqNum != currentTx.seqNum
          → TRY_AGAIN_LATER

        GUARD NOT canReplaceByFee(tx, currentTx,
                                   minFee)
          → ERROR(txINSUFFICIENT_FEE, minFee)

        if currentTx.feeSourceID == tx.feeSourceID:
          newFullFee -= currentTx.fullFee

  "Subtle: transactions are rejected based on the
   source account limit prior to this point. This is
   safe because we can't evict transactions from the
   same source account"
  canAddRes = txQueueLimiter.canAddTx(
    tx, currentTx, txsToEvict,
    ledgerVersion, broadcastSeed)
  if NOT canAddRes.allowed:
    ban({tx})
    increment txsNotAcceptedDueToLowFee
    if canAddRes.minFee != 0:
      → ERROR(txINSUFFICIENT_FEE, canAddRes.minFee)
    → TRY_AGAIN_LATER

  closeTime = lastClosedLedger.scpValue.closeTime
  @version(>=19):
    "minSeqLedgerGap validated against next ledgerSeq"
    snapshot.ledgerHeader.ledgerSeq =
      lastClosedLedgerNum + 1

  validationResult = tx.checkValid(
    appConnector, snapshot, 0, 0,
    upperBoundCloseTimeOffset, diagnosticEvents)
  GUARD NOT validationResult.isSuccess
    → ERROR(validationResult, diagnostics)

  "Note: stateIter corresponds to getSourceID()
   which is not necessarily the same as
   getFeeSourceID()"
  feeSource = snapshot.getAccount(tx.feeSourceID)
  totalFees = accountStates[tx.feeSourceID].totalFees
              or 0 if not found
  GUARD availableBalance(feeSource) - newFullFee
        < totalFees
    → ERROR(txINSUFFICIENT_BALANCE)

  @version(<25):
    GUARD NOT tx.validateSorobanMemo
      → ERROR(txSOROBAN_INVALID,
              "Soroban txs not allowed to use memo
               or muxed source account")

  → PENDING (with success result)
```

**Calls**: `isBanned`, `isFiltered`, `isDuplicateTx`, `canReplaceByFee`, `TxQueueLimiter::canAddTx`, `TransactionFrameBase::checkValid`, `getAvailableBalance`
REF: TransactionFrameBase::checkValid
REF: TxQueueLimiter::canAddTx

---

### tryAdd

```
tryAdd(tx, submittedFromSelf):
  GUARD NOT tx.XDRProvidesValidFee
    → ERROR(txMALFORMED)

  txsToEvict = []
  res = canAdd(tx, stateIter, txsToEvict)
  GUARD res.code != PENDING → res

  "only evict if successful"
  if stateIter not found:
    stateIter = accountStates.insert(
      tx.sourceID, new AccountState)

  oldTx = stateIter.transaction

  if oldTx exists:
    "Drop current transaction, replace with tx"
    prepareDropTransaction(stateIter)
    oldTx = {tx, now, submittedFromSelf}
  else:
    "New transaction for this account"
    stateIter.transaction = {tx, now, submittedFromSelf}
    increment sizeByAge[stateIter.age]

  "Update fee accounting"
  MUTATE accountStates[tx.feeSourceID]
    .totalFees += tx.fullFee

  "make space so that we can add this transaction"
  evictedCount = 0
  txQueueLimiter.evictTransactions(txsToEvict, tx,
    callback: for each evicted tx:
      evictedCount++
      ban({evictedTx}))
  increment txsEvictedByHigherFee by evictedCount
  txQueueLimiter.addTransaction(tx)
  knownTxHashes[tx.fullHash] = tx

  broadcast(false)
  → res
```

**Calls**: `canAdd`, `prepareDropTransaction`, `TxQueueLimiter::evictTransactions`, `TxQueueLimiter::addTransaction`, `broadcast`

---

### releaseFeeMaybeEraseAccountState

```
releaseFeeMaybeEraseAccountState(tx):
  iter = accountStates.find(tx.feeSourceID)
  ASSERT: iter exists AND iter.totalFees >= tx.fullFee

  MUTATE iter.totalFees -= tx.fullFee
  if NOT iter.hasTransaction AND iter.totalFees == 0:
    accountStates.erase(iter)
```

---

### prepareDropTransaction

```
prepareDropTransaction(accountState):
  ASSERT: accountState.transaction exists
  txQueueLimiter.removeTransaction(
    accountState.transaction.tx)
  knownTxHashes.erase(
    accountState.transaction.tx.fullHash)
  releaseFeeMaybeEraseAccountState(
    accountState.transaction.tx)
```

**Calls**: `TxQueueLimiter::removeTransaction`, `releaseFeeMaybeEraseAccountState`

---

### dropTransaction

```
dropTransaction(stateIter):
  ASSERT: stateIter.transaction exists
  prepareDropTransaction(stateIter)

  stateIter.transaction = null

  "If queue for stateIter is now empty:
   (1) erase if not fee-source for other tx
   (2) reset age otherwise"
  if stateIter.totalFees == 0:
    accountStates.erase(stateIter)
  else:
    stateIter.age = 0
```

**Calls**: `prepareDropTransaction`

---

### removeApplied

```
removeApplied(appliedTxs):
  now = clock.now
  for each appliedTx in appliedTxs:
    stateIter = accountStates.find(
      appliedTx.sourceID)
    if stateIter exists:
      transaction = stateIter.transaction
      if transaction exists:
        "Match sequence number rather than hash,
         because any tx with seqNum <= highest
         applied seqNum has been applied or become
         invalid"
        if transaction.tx.seqNum
           <= appliedTx.seqNum:
          decrement sizeByAge[stateIter.age]
          stateIter.age = 0

          "update metric for time spent for applied
           transactions using exact match"
          if transaction.tx.fullHash
             == appliedTx.fullHash:
            elapsed = now - transaction.insertionTime
            increment transactionsDelay(elapsed)
            if transaction.submittedFromSelf:
              increment selfDelay(elapsed)

          "WARNING: stateIter may be invalid after"
          dropTransaction(stateIter)

    "Ban applied tx"
    bannedTransactions.front.insert(
      appliedTx.fullHash)
```

**Calls**: `dropTransaction`

---

### ban

```
ban(banTxs):
  "Group transactions by source account"
  transactionsByAccount = {}
  for each tx in banTxs:
    ASSERT: unique source account per tx
    transactionsByAccount[tx.sourceID] = tx
    if bannedFront.insert(tx.fullHash) is new:
      increment bannedTransactionsCounter

  for each (accountID, tx) in transactionsByAccount:
    stateIter = accountStates.find(accountID)
    if stateIter exists:
      transaction = stateIter.transaction
      "Only ban transactions actually in the queue"
      if transaction exists
         AND transaction.tx.fullHash == tx.fullHash:
        decrement sizeByAge[stateIter.age]
        "WARNING: stateIter may be invalid after"
        dropTransaction(stateIter)
```

**Calls**: `dropTransaction`

---

### shift

```
shift():
  bannedTransactions.popBack()
  bannedTransactions.pushFront(empty set)
  arbitrageFloodDamping.clear()

  sizes = [0] * pendingDepth
  evictedDueToAge = 0

  for each (account, state) in accountStates:
    if state.transaction exists:
      state.age++

    if pendingDepth == state.age:
      if state.transaction exists:
        prepareDropTransaction(state)
        bannedFront.insert(
          state.transaction.tx.fullHash)
        increment bannedTransactionsCounter
        state.transaction = null
        evictedDueToAge++
      if state.totalFees == 0:
        erase from accountStates
      else:
        state.age = 0
    else:
      sizes[state.age] += (1 if transaction exists)

  increment txsEvictedDueToAge by evictedDueToAge
  update sizeByAge metrics from sizes

  txQueueLimiter.resetEvictionState()
  "pick a new randomizing seed for tie breaking"
  broadcastSeed = random uniform [0, UINT64_MAX]

  "Reset flood queue with new seed (drops all existing
   non-broadcasted transactions, re-added in rebroadcast)"
  txQueueLimiter.resetBestFeeTxs(
    ledgerVersion, broadcastSeed)
```

**Calls**: `prepareDropTransaction`, `TxQueueLimiter::resetEvictionState`, `TxQueueLimiter::resetBestFeeTxs`

---

### isBanned

```
isBanned(hash):
  → any set in bannedTransactions contains hash
```

---

### getTransactions

```
getTransactions(lcl):
  txs = []
  nextLedgerSeq = lcl.ledgerSeq + 1
  startingSeq = getStartingSequenceNumber(nextLedgerSeq)
  for each (account, state) in accountStates:
    if state.transaction exists
       AND state.transaction.tx.seqNum != startingSeq:
      txs.append(state.transaction.tx)
  → txs
```

---

### getTx

```
getTx(hash):
  if hash in knownTxHashes:
    → knownTxHashes[hash]
  → null
```

---

### isFiltered

```
isFiltered(tx):
  GUARD filteredTypes is empty → false
  switch tx.envelopeType:
    TX_V0:
      → containsFilteredOperation(
          tx.envelope.v0.operations, filteredTypes)
    TX:
      → containsFilteredOperation(
          tx.envelope.v1.operations, filteredTypes)
    TX_FEE_BUMP:
      → containsFilteredOperation(
          tx.envelope.feeBump.innerTx.v1.operations,
          filteredTypes)
```

**Calls**: `containsFilteredOperation`

---

### findAllAssetPairsInvolvedInPaymentLoops

"Heuristic: an arbitrage transaction is any tx that has
1 or more path payments that collectively form a payment
loop — a sequence of order-book conversions of some asset
back to itself via intermediate steps."

"Such transactions are not outright banned, just damped
so they do not overload the network."

```
findAllAssetPairsInvolvedInPaymentLoops(tx):
  assetToNum = {}   // Asset → index
  numToAsset = []   // index → Asset
  graph = []        // adjacency BitSets

  for each op in tx.rawOperations:
    if op is PATH_PAYMENT_STRICT_RECEIVE
       or PATH_PAYMENT_STRICT_SEND:
      "build directed edges: src → path[0] → ... → dst"
      internSegment(op.sendAsset, op.destAsset, op.path)

  "Build TarjanSCCCalculator for the graph,
   return edges that participate in nontrivial SCCs
   (which are loops). O(|v| + |e|)"
  tsc = TarjanSCCCalculator()
  tsc.calculateSCCs(graph.size, graph)

  result = []
  for each scc in tsc.SCCs:
    if scc.count > 1:
      for each src in scc:
        edgesInSCC = graph[src] intersect scc
        for each dst in edgesInSCC:
          result.append(AssetPair(
            numToAsset[src], numToAsset[dst]))
  → result
```

**Calls**: `TarjanSCCCalculator::calculateSCCs`

---

### ClassicTransactionQueue::allowTxBroadcast

```
allowTxBroadcast(tx):
  allowTx = true
  allowance = config.FLOOD_ARB_TX_BASE_ALLOWANCE
  GUARD allowance < 0 → true

  "If arb tx damping is enabled, only flood the first
   few arb txs touching an asset pair in any given
   ledger, exponentially reducing the odds of further
   arb tx broadcast on a per-asset-pair basis"
  arbPairs = findAllAssetPairsInvolvedInPaymentLoops(tx)
  if arbPairs is empty:
    → true

  increment arbTxSeenCounter

  maxBroadcast = 0
  hashMapIters = []
  "NB: essential to reserve() so iterators stay valid"
  arbitrageFloodDamping.reserve(
    arbitrageFloodDamping.size + arbPairs.size)

  for each key in arbPairs:
    (iter, _) = arbitrageFloodDamping.emplace(key, 0)
    hashMapIters.append(iter)
    maxBroadcast = max(maxBroadcast, iter.value)

  "Admit while no pair has hit the allowance"
  allowTx = maxBroadcast < allowance

  "If any pair is over allowance, dampen randomly"
  if NOT allowTx:
    dist = geometric(config.FLOOD_ARB_TX_DAMPING_FACTOR)
    k = maxBroadcast - allowance
    allowTx = dist.sample() >= k

  "If we admit, bump all pairs on the path"
  if allowTx:
    for each iter in hashMapIters:
      iter.value++
  else:
    increment arbTxDroppedCounter

  → allowTx
```

**Calls**: `findAllAssetPairsInvolvedInPaymentLoops`

---

### broadcastTx

```
broadcastTx(tx):
  allowTx = allowTxBroadcast(tx)

  if NOT allowTx:
    "Return false so caller doesn't count tx against
     per-timeslice counters"
    → SKIPPED

  if overlayManager.broadcastMessage(
       tx.toStellarMessage, tx.fullHash):
    → SUCCESS
  else:
    → ALREADY
```

**Calls**: `allowTxBroadcast`, `OverlayManager::broadcastMessage`

---

### ClassicTransactionQueue::getMaxResourcesToFloodThisPeriod

```
getMaxResourcesToFloodThisPeriod():
  opRatePerLedger = config.FLOOD_OP_RATE_PER_LEDGER
  maxOps = lastMaxTxSetSizeOps
  opsToFloodLedger = opRatePerLedger * maxOps
  ASSERT: opsToFloodLedger >= 0 and representable

  opsToFlood = broadcastOpCarryover[GENERIC_LANE]
    + bigDivide(opsToFloodLedger,
        floodPeriod, expectedLedgerCloseTime,
        ROUND_UP)
  ASSERT: 0 <= opsToFlood <= UINT32_MAX

  maxDexOps = config.MAX_DEX_TX_OPERATIONS_IN_TX_SET
  dexOpsToFlood = null
  if maxDexOps configured:
    maxDexOps = min(maxOps, maxDexOps)
    dexOpsToFloodLedger = maxDexOps * opRatePerLedger
    dexOpsCarryover = broadcastOpCarryover[DEX_LANE]
                      or 0
    dexOpsToFlood = dexOpsCarryover + bigDivide(
      dexOpsToFloodLedger, floodPeriod,
      expectedLedgerCloseTime, ROUND_UP)

  → (opsToFlood, dexOpsToFlood)
```

---

### SorobanTransactionQueue::getMaxResourcesToFloodThisPeriod

```
getMaxResourcesToFloodThisPeriod():
  ratePerLedger = config.FLOOD_SOROBAN_RATE_PER_LEDGER
  sorRes = maxLedgerResources(soroban=true)
  totalFloodPerLedger = sorRes * ratePerLedger

  resToFlood = broadcastOpCarryover[GENERIC_LANE]
    + bigDivide(totalFloodPerLedger,
        floodPeriod, expectedLedgerCloseTime,
        ROUND_UP)
  → (resToFlood, null)
```

---

### ClassicTransactionQueue::broadcastSome

```
broadcastSome():
  (opsToFlood, dexOpsToFlood) =
    getMaxResourcesToFloodThisPeriod()
  ASSERT: opsToFlood.size == NUM_CLASSIC_TX_RESOURCES
  if dexOpsToFlood:
    ASSERT: dexOpsToFlood.size == NUM_CLASSIC_TX_RESOURCES

  totalToFlood = txQueueLimiter.getTotalResourcesToFlood()
  banningTxs = []

  visitor = fn(tx):
    bStatus = broadcastTx(tx)
    if bStatus == SUCCESS:
      totalToFlood -= tx.resources
      → PROCESSED
    else if bStatus == SKIPPED:
      "Ban the transaction and skip its resources"
      banningTxs.append(tx)
      → SKIPPED
    else:
      "Already broadcasted, skip without counting"
      → SKIPPED

  customLimits = [opsToFlood]
  if dexOpsToFlood:
    customLimits.append(dexOpsToFlood)
  txQueueLimiter.visitTopTxs(
    visitor, broadcastOpCarryover,
    ledgerVersion, customLimits)

  ban(banningTxs)
  "carry over remainder, up to MAX_OPS_PER_TX ops"
  for each opsLeft in broadcastOpCarryover:
    ASSERT: opsLeft.size == NUM_CLASSIC_TX_RESOURCES
    opsLeft = limitTo(opsLeft, MAX_OPS_PER_TX + 1)
  → NOT totalToFlood.isZero
```

**Calls**: `getMaxResourcesToFloodThisPeriod`, `broadcastTx`, `TxQueueLimiter::visitTopTxs`, `ban`

---

### SorobanTransactionQueue::broadcastSome

```
broadcastSome():
  resToFlood = getMaxResourcesToFloodThisPeriod().first
  totalResToFlood =
    txQueueLimiter.getTotalResourcesToFlood()

  visitor = fn(tx):
    bStatus = broadcastTx(tx)
    "Skipped does not apply to Soroban"
    ASSERT: bStatus != SKIPPED
    if bStatus == SUCCESS:
      totalResToFlood -= tx.resources
      → PROCESSED
    else:
      "Already broadcasted, skip without counting"
      → SKIPPED

  customLimits = [resToFlood]
  txQueueLimiter.visitTopTxs(
    visitor, broadcastOpCarryover,
    ledgerVersion, customLimits)

  maxPerTx = maxSorobanTransactionResources()
  for each resLeft in broadcastOpCarryover:
    "Limit carry-over to 1 max resource transaction"
    resLeft = limitTo(resLeft, maxPerTx)
  → NOT totalResToFlood.isZero
```

**Calls**: `getMaxResourcesToFloodThisPeriod`, `broadcastTx`, `TxQueueLimiter::visitTopTxs`

---

### broadcast

```
broadcast(fromCallback):
  GUARD shutdown OR (NOT fromCallback AND waiting)
    → return
  waiting = false

  needsMore = false
  if NOT fromCallback:
    "don't do anything right away, wait for timer"
    needsMore = true
  else:
    needsMore = broadcastSome()

  if needsMore:
    waiting = true
    set broadcastTimer to floodPeriod ms
    on timer expiry: broadcast(true)
```

**Calls**: `broadcastSome`

---

### rebroadcast

```
rebroadcast():
  "force to rebroadcast everything"
  for each (account, state) in accountStates:
    if state.transaction exists:
      txQueueLimiter.markTxForFlood(
        state.transaction.tx, ledgerVersion)
  broadcast(false)
```

**Calls**: `TxQueueLimiter::markTxForFlood`, `broadcast`

---

### shutdown

```
shutdown():
  shutdown = true
  broadcastTimer.cancel()
```

---

### SorobanTransactionQueue::getMaxQueueSizeOps

```
getMaxQueueSizeOps():
  @version(>= SOROBAN_PROTOCOL_VERSION):
    res = txQueueLimiter.maxScaledLedgerResources(
      isSoroban=true)
    ASSERT: res.size == NUM_SOROBAN_TX_RESOURCES
    → res[OPERATIONS]
  @version(< SOROBAN_PROTOCOL_VERSION):
    → 0
```

---

### ClassicTransactionQueue::getMaxQueueSizeOps

```
getMaxQueueSizeOps():
  res = txQueueLimiter.maxScaledLedgerResources(
    isSoroban=false)
  ASSERT: res.size == NUM_CLASSIC_TX_RESOURCES
  → res[OPERATIONS]
```

---

### SorobanTransactionQueue::resetAndRebuild

```
resetAndRebuild(keysToFilter):
  ASSERT: threadIsMain()

  keysToFilter = keysToFilter

  "Extract all current transactions before clearing"
  existingTxs = []
  for each (accountID, state) in accountStates:
    if state.transaction exists:
      existingTxs.append(state.transaction.tx)

  "Clear all relevant queue state"
  "mArbitrageFloodDamping and mBannedTransactions
   cannot be invalidated by a protocol upgrade"
  accountStates.clear()
  knownTxHashes.clear()
  txQueueLimiter.reset(ledgerVersion)

  "Re-add all existing transactions"
  "Surge pricing logic in tryAdd handles sorting
   and evictions based on the new limits"
  for each tx in existingTxs:
    tryAdd(tx, submittedFromSelf=false)
```

**Calls**: `TxQueueLimiter::reset`, `tryAdd`

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1250  | ~450       |
| Functions     | 25     | 25         |
