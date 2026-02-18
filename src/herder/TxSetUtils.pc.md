## Pseudocode: stellar-core/src/herder/TxSetUtils.cpp

Utilities for sorting, filtering, and grouping transactions within
transaction sets — used during set construction and validation.

### Helper: removeTxs

"Target use case is to remove a subset of invalid
 transactions from a TxSet. txs.size >= txsToRemove.size"

```
removeTxs(txs, txsToRemove):
  removeSet = set of fullHash for each tx in txsToRemove

  newTxs = []
  for each tx in txs:
    if tx.fullHash not in removeSet:
      append tx to newTxs
  → newTxs
```

### AccountTransactionQueue (constructor)

```
AccountTransactionQueue(accountTxs):
  ASSERT: accountTxs is not empty
  mTxs = copy of accountTxs
  sort mTxs by seqNum ascending
  mNumOperations = sum of tx.numOperations
    for all txs
```

### AccountTransactionQueue::getTopTx

```
getTopTx():
  ASSERT: mTxs is not empty
  → mTxs.front
```

### AccountTransactionQueue::empty

```
empty():
  → mTxs is empty
```

### AccountTransactionQueue::popTopTx

```
popTopTx():
  ASSERT: mTxs is not empty
  mNumOperations -= mTxs.front.numOperations
  remove front of mTxs
```

### hashTxSorter

"Need to use hash of whole tx since multiple txs
 could have the same Contents"

```
hashTxSorter(tx1, tx2):
  → tx1.fullHash < tx2.fullHash
```

### sortTxsInHashOrder

```
sortTxsInHashOrder(transactions):
  sortedTxs = copy of transactions
  sort sortedTxs using hashTxSorter
  → sortedTxs
```

### sortParallelTxsInHashOrder

```
sortParallelTxsInHashOrder(stages):
  sortedStages = copy of stages
  for each stage in sortedStages:
    for each thread in stage:
      sort thread using hashTxSorter
    sort threads by first tx hash
      ASSERT: each thread is non-empty
  sort stages by first tx of first thread
    ASSERT: each stage and first thread non-empty
  → sortedStages
```

### buildAccountTxQueues

```
buildAccountTxQueues(txs):
  actTxMap = empty map<AccountID, list<tx>>
  for each tx in txs:
    actTxMap[tx.sourceID].append(tx)

  queues = []
  for each (_, actTxs) in actTxMap:
    append AccountTransactionQueue(actTxs)
      to queues
  → queues
```

### getInvalidTxList

```
getInvalidTxList(txs, app,
    lowerBoundCloseTimeOffset,
    upperBoundCloseTimeOffset):
  ASSERT: running on main thread
  ls = LedgerSnapshot(app)
  "done so minSeqLedgerGap is validated against
   the next ledgerSeq"
  MUTATE ls.header ledgerSeq =
    lastClosedLedgerNum + 1

  invalidTxs = []
  for each tx in txs:
    result = tx.checkValid(ls, 0,
      lowerBoundCloseTimeOffset,
      upperBoundCloseTimeOffset)
        REF: TransactionFrame::checkValid
    if not result.isSuccess:
      append tx to invalidTxs

  → invalidTxs
```

**Calls**: [getInvalidTxList](#getinvalidtxlist)

### trimInvalid

```
trimInvalid(txs, app,
    lowerBoundCloseTimeOffset,
    upperBoundCloseTimeOffset, invalidTxs):
  invalidTxs = getInvalidTxList(txs, app,
    lowerBoundCloseTimeOffset,
    upperBoundCloseTimeOffset)
  → removeTxs(txs, invalidTxs)
```

**Calls**: [getInvalidTxList](#getinvalidtxlist), [Helper: removeTxs](#helper-removetxs)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 160    | 95         |
| Functions     | 10     | 10         |
