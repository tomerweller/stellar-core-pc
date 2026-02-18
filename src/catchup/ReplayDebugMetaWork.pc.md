## Pseudocode: stellar-core/src/catchup/ReplayDebugMetaWork.cpp

Replays ledger close meta from debug meta files: unzips each
file, applies contained ledgers, then applies the latest
saved transaction set for the final ledger.

### Helper: ApplyLedgersFromMetaWork::doReset

```
ApplyLedgersFromMetaWork.doReset():
  close metaIn stream
  fileOpen = false
  reset applyLedgerWork
```

### Helper: ApplyLedgersFromMetaWork::doWork

```
ApplyLedgersFromMetaWork.doWork():
  if not fileOpen:
    metaIn.open(filename)
    fileOpen = true

  if applyLedgerWork exists:
    if applyLedgerWork.state == SUCCESS:
      reset applyLedgerWork
    else:
      -> applyLedgerWork.state

  if targetLedger != 0
     AND lm.lastClosedLedgerNum >= targetLedger:
    -> WORK_SUCCESS

  "ledger close meta can't have gaps"
  lcm = read next LedgerCloseMeta from metaIn
  GUARD read failed (end of stream)
    -> WORK_SUCCESS

  header = getLedgerHeader(lcm)
  ledgerSeq = header.ledgerSeq
  lcl = lm.lastClosedLedgerNum

  if ledgerSeq <= lcl:
    "old ledger, skipping"
    -> WORK_RUNNING

  GUARD ledgerSeq > lcl + 1
    -> WORK_FAILURE  // "too far, run catchup"

  txSet = extract txSet from lcm based on
    lcm.version (v0, v1, or v2)

  lcd = LedgerCloseData(
    ledgerSeq, txSet, header.scpValue)

  ASSERT: applyLedgerWork is null
  applyLedgerWork = addWork<ApplyLedgerWork>(lcd)
  -> WORK_RUNNING
```

**Calls**: [ApplyLedgerWork](ApplyLedgerWork.pc.md#onRun)

### Helper: ApplyLedgersFromMetaWork::onSuccess

```
ApplyLedgersFromMetaWork.onSuccess():
  close metaIn stream
```

### constructor

```
ReplayDebugMetaWork(app, targetLedger, metaDir):
  files = listMetaDebugFiles(metaDir)
  nextToApply = files.begin
```

### applyLastLedger

```
applyLastLedger():
  open latestTxSetFile from metaDir
  read StoredDebugTransactionSet
  GUARD read failed
    -> WORK_FAILURE  // "debug tx set missing"

  lcl = lm.lastClosedLedgerNum
  if lcl + 1 == debugTxSet.ledgerSeq:
    lm.applyLedger(
      toLedgerCloseData(debugTxSet),
      externalize=false)
  else:
    "LCL does not match expected next ledger"

  -> WORK_SUCCESS
```

**Calls**: [LedgerManager::applyLedger](../ledger/LedgerManager.pc.md#applyLedger)

### doWork

```
doWork():
  if currentWorkSequence exists:
    if it succeeded:
      reset currentWorkSequence
      advance nextToApply
    else:
      -> currentWorkSequence.state

  ASSERT: currentWorkSequence is null

  if nextToApply == end of files:
    if targetLedger == 0
       OR lm.lastClosedLedgerNum < targetLedger:
      "apply latest saved tx set on top"
      -> applyLastLedger()
    -> WORK_SUCCESS

  filename = *nextToApply
  isZipped = matches META_DEBUG_ZIP_FILE_REGEX
  zipped = metaDebugDir / filename
  unzipped = zipped (without .gz if zipped)

  seq = []
  if isZipped:
    append GunzipFileWork(zipped) to seq
  append ApplyLedgersFromMetaWork(unzipped,
    targetLedger) to seq
  append cleanup work (remove unzipped if was
    zipped) to seq

  currentWorkSequence = addWork<WorkSequence>(seq)
  -> WORK_RUNNING
```

**Calls**: [applyLastLedger](#applyLastLedger), [ApplyLedgersFromMetaWork::doWork](#helper-applyledgersfrommetaworkdowork)

### doReset

```
doReset():
  nextToApply = files.begin
  reset currentWorkSequence
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~200   | ~95        |
| Functions     | 8      | 8          |
