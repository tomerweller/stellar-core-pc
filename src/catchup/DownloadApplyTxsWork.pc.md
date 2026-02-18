## Pseudocode: stellar-core/src/catchup/DownloadApplyTxsWork.cpp

Batch work that yields a sequence per checkpoint: download
transaction files, apply them, optionally wait for publish
queue and bucket merges, then clean up temporary files.

### constructor

```
DownloadApplyTxsWork(app, downloadDir, range,
                     lastApplied, waitForPublish,
                     archive):
  mCheckpointToQueue =
    checkpointContainingLedger(range.first)
```

### yieldMoreWork

```
yieldMoreWork():
  GUARD not hasNext()
    -> error "no more children to iterate"

  ft = FileTransferInfo(
    downloadDir, TRANSACTIONS, checkpointToQueue)
  getAndUnzip = GetAndUnzipRemoteFileWork(ft,
    archive)

  low = firstLedgerInCheckpointContaining(
    checkpointToQueue)
  high = min(checkpointToQueue, range.last)

  onFailureCb = fn():
    "archive maybe contains corrupt file"

  apply = ApplyCheckpointWork(
    downloadDir, LedgerRange(low..high),
    onFailureCb)

  seq = [getAndUnzip]

  maybeWaitForMerges = fn(app):
    if CATCHUP_WAIT_MERGES_TX_APPLY_FOR_TESTING:
      bl = bucketManager.liveBucketList
      bl.resolveAnyReadyFutures()
      -> bl.futuresAllResolved()
    -> true

  if lastYieldedWork exists:
    prev = lastYieldedWork
    pqFellBehind = false
    predicate = fn(app):
      GUARD prev.state != SUCCESS -> false

      if waitForPublish:
        length = publishQueueLength()
        if length <= PUBLISH_QUEUE_UNBLOCK:
          pqFellBehind = false
        else if length > PUBLISH_QUEUE_MAX:
          pqFellBehind = true
        res = not pqFellBehind
      -> res AND maybeWaitForMerges(app)

    append ConditionalWork(predicate, apply)
      to seq
  else:
    append ConditionalWork(
      maybeWaitForMerges, apply) to seq

  for each fileTransfer in filesToTransfer:
    append delete-work(fileTransfer) to seq

  nextWork = WorkSequence(seq)
  checkpointToQueue += checkpointFrequency
  lastYieldedWork = nextWork
  -> nextWork
```

**Calls**: [GetAndUnzipRemoteFileWork](../historywork/GetAndUnzipRemoteFileWork.pc.md#doWork), [ApplyCheckpointWork](ApplyCheckpointWork.pc.md#onRun)

### resetIter

```
resetIter():
  checkpointToQueue =
    checkpointContainingLedger(range.first)
  clear lastYieldedWork
  lastApplied = lm.lastClosedLedgerHeader
```

### hasNext

```
hasNext():
  GUARD range.count == 0 -> false
  last = checkpointContainingLedger(range.last)
  -> checkpointToQueue <= last
```

### onSuccess

```
onSuccess():
  lastApplied = lm.lastClosedLedgerHeader
```

### getStatus

```
getStatus():
  first = checkpointContainingLedger(range.first)
  last = checkpointContainingLedger(range.last)
  checkpointsStarted =
    (checkpointToQueue - first) / frequency
  checkpointsApplied =
    checkpointsStarted - numWorksInBatch
  totalCheckpoints =
    (last - first) / frequency + 1
  pct = 100 * checkpointsApplied / total
  -> "Download & apply: {remaining} left ({pct}%)"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~200   | ~80        |
| Functions     | 6      | 6          |
