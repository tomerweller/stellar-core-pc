## Pseudocode: stellar-core/src/historywork/VerifyTxResultsWork.cpp

"Verify transaction results for a checkpoint. This work requires downloaded ledger header and transaction result files."

Extends BasicWork. Runs verification on a background thread.

### constructor

```
store downloadDir, checkpoint
retry = NEVER
```

### onReset

```
close mHdrIn, mResIn
mTxResultEntry = {}
mDone = false
mEc = no error
mLastSeenLedger = 0
```

### onRun

```
if mDone:
  → mEc ? FAILURE : SUCCESS

postOnBackgroundThread:
  verified = verifyTxResultsOfCheckpoint()
  if !verified:
    ec = io_error

  postOnMainThread:
    self.mEc = ec
    self.mDone = true
    self.wakeUp()

→ WAITING
```

### verifyTxResultsOfCheckpoint

```
open ledger header file for checkpoint
open results file for checkpoint

while readOne(curr) from header stream:
  ledgerSeq = curr.header.ledgerSeq
  txResultEntry = getCurrentTxResultSet(ledgerSeq)
  resultSetHash = sha256(txResultEntry.txResultSet)

  genesis = (ledgerSeq == GENESIS_LEDGER_SEQ and
             txResultEntry.results is empty)

  if !genesis and resultSetHash != curr.header.txSetResultHash:
    "Hash of result set does not agree with result hash in ledger header"
    → false

→ true
```

### getCurrentTxResultSet

```
trs.ledgerSeq = ledger

validateFn = callback(readLedger):
  low = firstLedgerInCheckpointContaining(checkpoint)
  GUARD readLedger > checkpoint or readLedger < low
    → error "Results outside of checkpoint range"
  GUARD readLedger <= mLastSeenLedger
    → error "Malformed or duplicate results: ledgers must be strictly increasing"
  mLastSeenLedger = readLedger

foundEntry = getHistoryEntryForLedger(
  resIn, mTxResultEntry, ledger, validateFn)

if foundEntry:
  trs.txResultSet = mTxResultEntry.txResultSet

→ trs
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 125    | 45         |
| Functions     | 4      | 4          |
