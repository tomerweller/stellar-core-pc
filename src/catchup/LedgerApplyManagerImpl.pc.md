## Pseudocode: stellar-core/src/catchup/LedgerApplyManagerImpl.cpp

Manages the catchup lifecycle: buffers out-of-sync ledgers,
decides when to start catchup, applies sequential ledgers,
tracks catchup metrics, and coordinates with CatchupWork.

### Constants

```
CONST MAX_EXTERNALIZE_LEDGER_APPLY_DRIFT = 12
```

### getCatchupCount

```
getCatchupCount():
  ASSERT: thread is main
  if config.CATCHUP_COMPLETE:
    -> UINT32_MAX
  -> config.CATCHUP_RECENT
```

### processLedger

```
processLedger(ledgerData, isLatestSlot):
  ASSERT: thread is main
  updateLastQueuedToApply()

  if catchupWorkIsDone():
    if catchupWork.state == FAILURE
       AND catchupWork.fatalFailure:
      catchupFatalFailure = true
    reset catchupWork
    logAndUpdateCatchupStatus(true)

  "always skip old ledgers"
  lastReceivedSeq = ledgerData.ledgerSeq
  GUARD lastReceivedSeq <= lastQueuedToApply
    -> PROCESSED_ALL_LEDGERS_SEQUENTIALLY

  "always add a newer ledger"
  syncingLedgers.insert(lastReceivedSeq,
    ledgerData)
  largestLedgerSeqHeard = max(
    largestLedgerSeqHeard, lastReceivedSeq)

  "1. catchup not running; 2. received next
   sequential ledger: try to apply"
  if catchupWork is null
     AND lastReceivedSeq == lastQueuedToApply + 1:
    tryApplySyncingLedgers()
    -> PROCESSED_ALL_LEDGERS_SEQUENTIALLY

  "for rest: LCL has fallen behind, must buffer"

  "if catchup has started, just buffer"
  if catchupWork exists:
    if ledgerData.ledgerSeq
       <= catchupWork.config.toLedger:
      -> WAIT_TO_APPLY_BUFFERED_OR_CATCHUP
    trimSyncingLedgers()
    logAndUpdateCatchupStatus(true)
    -> WAIT_TO_APPLY_BUFFERED_OR_CATCHUP

  trimSyncingLedgers()

  "wait some ledgers beyond smallest buffered
   checkpoint ledger before triggering catchup"
  firstInBuffer = syncingLedgers.first
  lastInBuffer = syncingLedgers.last

  if config.modeDoesCatchupWithBucketList
     AND isFirstLedgerInCheckpoint(firstInBuffer)
     AND firstInBuffer < lastInBuffer
     AND not lm.isApplying:
    if not catchupFatalFailure:
      startOnlineCatchup()
    else:
      "skipping catchup: incompatible core version"
  else:
    requiredFirst =
      if isFirstLedgerInCheckpoint(firstInBuffer):
        firstInBuffer
      else:
        firstLedgerAfterCheckpointContaining(
          firstInBuffer)
    triggerLedger = ledgerToTriggerCatchup(
      requiredFirst)
    "compute wait message / ETA"

  logAndUpdateCatchupStatus(true, message)
  -> WAIT_TO_APPLY_BUFFERED_OR_CATCHUP
```

**Calls**: [tryApplySyncingLedgers](#tryapplysyncingledgers), [startOnlineCatchup](#startonlinecatchup), [trimSyncingLedgers](#trimsyncingledgers), [updateLastQueuedToApply](#updatelastqueuedtoapply)

### startCatchup

```
startCatchup(configuration, archive):
  ASSERT: thread is main
  updateLastQueuedToApply()

  lastClosed = lastQueuedToApply
  GUARD cfg.toLedger != CURRENT
        AND cfg.toLedger <= lastClosed
    -> error "target not newer than LCL"

  "offline catchup not triggered by buffered"
  ASSERT: cfg.offline == syncingLedgers.empty
  ASSERT: catchupWork is null

  catchupWork = workScheduler.scheduleWork<
    CatchupWork>(configuration, archive)
```

**Calls**: [CatchupWork](CatchupWork.pc.md#doWork)

### getStatus

```
getStatus():
  ASSERT: thread is main
  -> catchupWork ? catchupWork.status : ""
```

### getCatchupWorkState

```
getCatchupWorkState():
  ASSERT: thread is main
  ASSERT: catchupWork exists
  -> catchupWork.state
```

### catchupWorkIsDone

```
catchupWorkIsDone():
  ASSERT: thread is main
  -> catchupWork exists AND catchupWork.isDone
```

### isCatchupInitialized

```
isCatchupInitialized():
  ASSERT: thread is main
  -> catchupWork is not null
```

### logAndUpdateCatchupStatus

```
logAndUpdateCatchupStatus(contiguous, message):
  ASSERT: thread is main
  if message not empty:
    state = contiguous ? "" : " (discontiguous)"
      + message
    if state != existing status:
      update status message
  else:
    remove status message
```

### maybeGetNextBufferedLedgerToApply

```
maybeGetNextBufferedLedgerToApply():
  ASSERT: thread is main
  updateLastQueuedToApply()
  trimSyncingLedgers()

  if syncingLedgers not empty
     AND syncingLedgers.first.seq
         == lastQueuedToApply + 1:
    -> syncingLedgers.first
  -> empty
```

### maybeGetLargestBufferedLedger

```
maybeGetLargestBufferedLedger():
  ASSERT: thread is main
  if syncingLedgers not empty:
    -> syncingLedgers.last
  -> empty
```

### getLargestLedgerSeqHeard

```
getLargestLedgerSeqHeard():
  ASSERT: thread is main
  -> largestLedgerSeqHeard
```

### getMaxQueuedToApply

```
getMaxQueuedToApply():
  ASSERT: thread is main
  updateLastQueuedToApply()
  -> lastQueuedToApply
```

### updateLastQueuedToApply

```
updateLastQueuedToApply():
  ASSERT: thread is main
  if lastQueuedToApply not set:
    lastQueuedToApply = lm.lastClosedLedgerNum
  else:
    lastQueuedToApply = max(
      lastQueuedToApply,
      lm.lastClosedLedgerNum)
```

### startOnlineCatchup

```
startOnlineCatchup():
  ASSERT: thread is main
  ASSERT: syncingLedgers.size > 1

  "catchup just before first buffered ledger to
   verify history consistency - compare
   previousLedgerHash of buffered ledger with
   last one downloaded from history"
  lcd = syncingLedgers.first
  firstBufferedSeq = lcd.ledgerSeq
  hash = lcd.txSet.previousLedgerHash
  startCatchup(
    (firstBufferedSeq - 1, hash),
    getCatchupCount(),
    Mode.ONLINE)
```

**Calls**: [startCatchup](#startCatchup)

### trimSyncingLedgers

```
trimSyncingLedgers():
  ASSERT: thread is main

  remove ledgers < (lastQueuedToApply + 1)

  if syncingLedgers not empty:
    lastBuffered = syncingLedgers.last.seq
    if isFirstLedgerInCheckpoint(lastBuffered):
      "nodes may not have started publishing
       this checkpoint yet; keep last buffered
       and checkpoint before"
      remove ledgers <
        firstLedgerInCheckpointContaining(
          lastBuffered - 1)
    else:
      "nodes must have started publishing;
       delete all before this checkpoint"
      remove ledgers <
        firstLedgerInCheckpointContaining(
          lastBuffered)
```

### tryApplySyncingLedgers

```
tryApplySyncingLedgers():
  ASSERT: thread is main
  nextToApply = lastQueuedToApply + 1
  lcl = lm.lastClosedLedgerNum

  for each (seq, lcd) in syncingLedgers:
    "missing ledger, stop"
    GUARD nextToApply != lcd.ledgerSeq -> break

    "too many queued; let node go into catchup"
    ASSERT: lastQueuedToApply >= lcl
    GUARD nextToApply - lcl
          >= MAX_EXTERNALIZE_LEDGER_APPLY_DRIFT
      -> break

    if config.parallelLedgerClose:
      lm.beginApply()
      post to ledgerCloseThread:
        GUARD app.isStopping -> return
        lm.applyLedger(lcd, externalize=true)
    else:
      lm.applyLedger(lcd, externalize=true)

    lastQueuedToApply = lcd.ledgerSeq
    nextToApply += 1

  erase applied ledgers from syncingLedgers
```

**Calls**: [LedgerManager::applyLedger](../ledger/LedgerManager.pc.md#applyLedger)

### Metrics update functions

```
historyArchiveStatesDownloaded(num):
  ASSERT: thread is main
  MUTATE metrics historyArchiveStatesDownloaded
    += num

ledgersVerified(num):
  ASSERT: thread is main
  MUTATE metrics ledgersVerified += num

ledgerChainsVerificationFailed(num):
  ASSERT: thread is main
  MUTATE metrics verificationFailed += num

bucketsApplied(num):
  ASSERT: thread is main
  MUTATE metrics bucketsApplied += num

txSetsApplied(num):
  ASSERT: thread is main
  MUTATE metrics txSetsApplied += num

fileDownloaded(type, num):
  ASSERT: thread is main
  if type == BUCKET:
    MUTATE metrics bucketsDownloaded += num
  else if type == LEDGER:
    MUTATE metrics checkpointsDownloaded += num
  else if type == TRANSACTIONS:
    MUTATE metrics txSetsDownloaded += num
  else if type != RESULTS AND type != SCP:
    -> error "unknown file type"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~450   | ~200       |
| Functions     | 20     | 20         |
