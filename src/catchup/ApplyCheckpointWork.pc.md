## Pseudocode: stellar-core/src/catchup/ApplyCheckpointWork.cpp

Applies transactions from a single checkpoint's ledger and
transaction files, verifying ledger hashes at each step.

### constructor

```
ApplyCheckpointWork(app, downloadDir,
                    range, onFailureCb):
  checkpoint = checkpointContainingLedger(
    range.first)

  "enforce application of a single checkpoint"
  low = firstLedgerInCheckpointContaining(
    checkpoint)
  GUARD range.first != low
    -> error "range must align with checkpoint"
  GUARD range.count > 0
        AND range.last > checkpoint
    -> error "range must span at most 1 checkpoint"
```

### closeFiles

```
closeFiles():
  close hdrIn, txIn
  filesOpen = false
```

### onReset

```
onReset():
  clear conditionalWork
  closeFiles()
```

### openInputFiles

```
openInputFiles():
  close any open streams
  hdrIn = open ledger header file for checkpoint
  txIn = open transaction file for checkpoint
  reset txHistoryEntry, headerHistoryEntry
  filesOpen = true
```

### getCurrentTxSet

```
getCurrentTxSet():
  seq = lm.lastClosedLedgerNum + 1
  found = getHistoryEntryForLedger(
    txIn, txHistoryEntry, seq)

  if found:
    if txHistoryEntry.ext.v == 0:
      -> TxSetXDRFrame.makeFromWire(
           txHistoryEntry.txSet)
    else:
      -> TxSetXDRFrame.makeFromWire(
           txHistoryEntry.ext.generalizedTxSet)

  -> TxSetXDRFrame.makeEmpty(
       lm.lastClosedLedgerHeader)
```

### getNextLedgerCloseData

```
getNextLedgerCloseData():
  GUARD hdrIn is closed OR cannot read next entry
    -> error "no more ledgers to replay"

  header = headerHistoryEntry.header
  lclHeader = lm.lastClosedLedgerHeader

  "if we are >1 before LCL, skip"
  if header.ledgerSeq + 1 < lclHeader.ledgerSeq:
    -> null

  "if we are one before LCL, check hash knits up"
  if header.ledgerSeq + 1 == lclHeader.ledgerSeq:
    GUARD headerHistoryEntry.hash
          != lclHeader.previousLedgerHash
      -> error "failed to connect on LCL predecessor"
    -> null

  "if we are at LCL, check hash matches"
  if header.ledgerSeq == lclHeader.ledgerSeq:
    GUARD headerHistoryEntry.hash != lclHeader.hash
      -> error "disagreed on hash at LCL"
    -> null

  "if past current, cannot catch up"
  GUARD header.ledgerSeq
        != lclHeader.ledgerSeq + 1
    -> error "replay overshot current ledger"

  "must agree on LCL hash"
  GUARD header.previousLedgerHash
        != lclHeader.hash
    -> error "disagreed on LCL hash"

  txset = getCurrentTxSet()

  "verify txhash matches ledger header"
  GUARD header.scpValue.txSetHash
        != txset.contentsHash
    -> error "replay txset hash differs"

  -> new LedgerCloseData(
       header.ledgerSeq, txset,
       header.scpValue,
       headerHistoryEntry.hash)
```

**Calls**: [getCurrentTxSet](#getCurrentTxSet)

### onRun

```
onRun():
  if conditionalWork exists:
    crank conditionalWork

    if conditionalWork.state == SUCCESS:
      "verify produced hash matches replay header"
      GUARD lm.lastClosedLedgerHeader.hash
            != headerHistoryEntry.hash
        -> error "produced mismatched ledger hash"
      ledgerApplyManager.txSetsApplied()
    else:
      -> conditionalWork.state

  done = (range.count == 0
    OR lm.lastClosedLedgerNum == range.last)

  if done:
    closeFiles()
    -> WORK_SUCCESS

  if not filesOpen:
    openInputFiles()

  lcd = getNextLedgerCloseData()
  GUARD lcd is null -> WORK_RUNNING

  applyLedger = new ApplyLedgerWork(app, lcd)

  predicate = fn(app):
    bl = bucketManager.liveBucketList
    bl.resolveAnyReadyFutures()
    maxLevel = bl.getMaxMergeLevel(
      lm.lastClosedLedgerNum + 1)
    -> bl.futuresAllResolved(maxLevel)

  conditionalWork = new ConditionalWork(
    app, predicate, applyLedger, 500ms)

  conditionalWork.start()
  -> WORK_RUNNING
```

**Calls**: [getNextLedgerCloseData](#getNextLedgerCloseData), [ApplyLedgerWork](ApplyLedgerWork.pc.md#onRun), [openInputFiles](#openInputFiles), [LedgerApplyManager::txSetsApplied](LedgerApplyManagerImpl.pc.md#txSetsApplied)

### shutdown

```
shutdown():
  if conditionalWork exists:
    conditionalWork.shutdown()
  BasicWork.shutdown()
```

### onAbort

```
onAbort():
  if conditionalWork exists and not done:
    conditionalWork.crank()
    -> false
  -> true
```

### onFailureRaise

```
onFailureRaise():
  if onFailure callback exists:
    invoke onFailure()
```

### getStatus

```
getStatus():
  if state == WORK_RUNNING:
    -> "Last applied ledger: {lcl}"
  -> BasicWork.getStatus()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~320   | ~130       |
| Functions     | 11     | 11         |
