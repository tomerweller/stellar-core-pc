## Pseudocode: stellar-core/src/catchup/ApplyBufferedLedgersWork.cpp

Drains the buffered ledger queue after catchup, applying each
ledger close conditionally once bucket merges are resolved.

### onReset

```
onReset():
  clear conditionalWork
```

### onRun

```
onRun():
  if conditionalWork exists:
    crank conditionalWork
    if conditionalWork.state != SUCCESS:
      -> conditionalWork.state

  lcd = ledgerApplyManager
    .maybeGetNextBufferedLedgerToApply()

  GUARD lcd is empty
    -> WORK_SUCCESS

  applyLedger = new ApplyLedgerWork(app, lcd)

  predicate = fn(app):
    bl = app.bucketManager.liveBucketList
    bl.resolveAnyReadyFutures()
    maxLevel = bl.getMaxMergeLevel(
      lm.lastClosedLedgerNum + 1)
    -> bl.futuresAllResolved(maxLevel)

  conditionalWork = new ConditionalWork(
    app, predicate, applyLedger,
    pollInterval = 500ms)

  conditionalWork.start()
  -> WORK_RUNNING
```

**Calls**: [LedgerApplyManager::maybeGetNextBufferedLedgerToApply](LedgerApplyManagerImpl.pc.md#maybeGetNextBufferedLedgerToApply), [ApplyLedgerWork](ApplyLedgerWork.pc.md#onRun)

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
    -> false  // not yet aborted
  -> true
```

### getStatus

```
getStatus():
  -> "Applying buffered ledgers: {status}"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~75    | ~40        |
| Functions     | 5      | 5          |
