## Pseudocode: stellar-core/src/catchup/CatchupRange.cpp

Computes the range of ledgers to replay and/or the ledger at
which to apply buckets, given a catchup configuration and LCL.

### Helper: checkCatchupPreconditions

```
checkCatchupPreconditions(lastClosedLedger, cfg):
  GUARD lastClosedLedger < GENESIS_LEDGER_SEQ
    -> error "lastClosedLedger == 0"
  GUARD cfg.toLedger <= lastClosedLedger
    -> error "toLedger <= lastClosedLedger"
  GUARD cfg.toLedger <= GENESIS_LEDGER_SEQ
    -> error "toLedger <= GENESIS_LEDGER_SEQ"
  GUARD cfg.toLedger == CURRENT
    -> error "toLedger == CURRENT"
```

### Helper: calculateCatchupRange

```
calculateCatchupRange(lcl, cfg, historyManager):
  checkCatchupPreconditions(lcl, cfg)
  CONST INIT = GENESIS_LEDGER_SEQ

  fullReplayCount = cfg.toLedger - lcl

  "Case 1: replay from LCL, already past genesis"
  if lcl > INIT:
    replay = LedgerRange(lcl + 1, fullReplayCount)
    -> CatchupRange(replay)

  "all remaining cases have LCL == genesis"
  ASSERT: lcl == INIT
  fullReplay = LedgerRange(INIT + 1, fullReplayCount)

  "Case 2: full replay, count >= target - init"
  if cfg.count >= fullReplayCount:
    -> CatchupRange(fullReplay)

  "Case 3: buckets only, no replay; only possible
   when targeting exact end of checkpoint"
  if cfg.count == 0
     AND isLastLedgerInCheckpoint(cfg.toLedger):
    -> CatchupRange(cfg.toLedger)  // buckets only

  targetStart = cfg.toLedger - cfg.count + 1
  firstInCheckpoint =
    firstLedgerInCheckpointContaining(targetStart)

  "Case 4: target inside first checkpoint, replay"
  if firstInCheckpoint == INIT:
    -> CatchupRange(fullReplay)

  "Case 5: apply buckets, then replay"
  applyBucketsAt =
    lastLedgerBeforeCheckpointContaining(
      targetStart)
  replay = LedgerRange(firstInCheckpoint,
    cfg.toLedger - applyBucketsAt)
  -> CatchupRange(applyBucketsAt, replay)
```

**Calls**: [checkCatchupPreconditions](#helper-checkcatchuppreconditions), [HistoryManager::checkpointContainingLedger](../history/HistoryManager.pc.md#checkpointContainingLedger)

### constructor (buckets only)

```
CatchupRange(applyBucketsAtLedger):
  mApplyBuckets = true
  mApplyBucketsAtLedger = applyBucketsAtLedger
  mReplayRange = (0, 0)
  checkInvariants()
```

### constructor (replay only)

```
CatchupRange(replayRange):
  mApplyBuckets = false
  mApplyBucketsAtLedger = 0
  mReplayRange = replayRange
  checkInvariants()
```

### constructor (buckets + replay)

```
CatchupRange(applyBucketsAtLedger, replayRange):
  mApplyBuckets = true
  mApplyBucketsAtLedger = applyBucketsAtLedger
  mReplayRange = replayRange
  checkInvariants()
```

### constructor (from config)

```
CatchupRange(lastClosedLedger, cfg, histMgr):
  delegate to calculateCatchupRange(
    lastClosedLedger, cfg, histMgr)
  checkInvariants()
```

**Calls**: [calculateCatchupRange](#helper-calculatecatchuprange)

### checkInvariants

```
checkInvariants():
  "must be applying buckets and/or replaying"
  ASSERT: applyBuckets OR replayLedgers

  if not applyBuckets AND replayLedgers:
    "Cases 1, 2, 4: no buckets, only replay"
    ASSERT: applyBucketsAtLedger == 0
    ASSERT: replayRange.first != 0

  else if applyBuckets AND replayLedgers:
    "Case 5: buckets and replay"
    ASSERT: applyBucketsAtLedger != 0
    ASSERT: replayRange.first != 0
    ASSERT: applyBucketsAtLedger + 1
            == replayRange.first

  else:
    "Case 3: buckets only, no replay"
    ASSERT: applyBuckets AND not replayLedgers
    ASSERT: replayRange.first == 0
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~120   | ~85        |
| Functions     | 8      | 8          |
