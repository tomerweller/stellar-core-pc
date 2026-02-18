## Pseudocode: stellar-core/src/ledger/CheckpointRange.cpp

Represents a contiguous range of history checkpoints. Can be
constructed directly or derived from a LedgerRange by snapping
to checkpoint boundaries.

### CheckpointRange (direct constructor)

```
CheckpointRange(first, count, frequency):
  ASSERT: first > 0
  ASSERT: (first + 1) % frequency == 0
  set mFirst = first
  set mCount = count
  set mFrequency = frequency
```

### Helper: checkpointCount

```
checkpointCount(firstCheckpoint, ledgerRange, hm):
  if ledgerRange.count == 0 → 0
  lastCheckpoint = checkpointContainingLedger(
    ledgerRange.last(), hm.config)
  frequency = getCheckpointFrequency(hm.config)
  → 1 + (lastCheckpoint - firstCheckpoint) / frequency
```

**Calls**: [HistoryManager::checkpointContainingLedger](../history/HistoryManager.pc.md#checkpointContainingLedger), [HistoryManager::getCheckpointFrequency](../history/HistoryManager.pc.md#getCheckpointFrequency)

### CheckpointRange (from LedgerRange)

```
CheckpointRange(ledgerRange, historyManager):
  mFirst = checkpointContainingLedger(
    ledgerRange.first, historyManager.config)
  mCount = checkpointCount(
    mFirst, ledgerRange, historyManager)
  mFrequency = getCheckpointFrequency(
    historyManager.config)

  ASSERT: mFirst > 0
  ASSERT: (mFirst + 1) % mFrequency == 0
  ASSERT: limit() >= mFirst
  ASSERT: (limit() + 1) % mFrequency == 0
  if mCount != 0:
    ASSERT: last() >= mFirst
    ASSERT: (last() + 1) % mFrequency == 0
```

**Calls**: [HistoryManager::checkpointContainingLedger](../history/HistoryManager.pc.md#checkpointContainingLedger), [HistoryManager::getCheckpointFrequency](../history/HistoryManager.pc.md#getCheckpointFrequency)

### toString

```
toString():
  → "[{mFirst},{limit()})"
```

### operator==

```
operator==(x, y):
  if x.mFirst != y.mFirst → false
  if x.mCount != y.mCount → false
  if x.mFrequency != y.mFrequency → false
  → true
```

### operator!=

```
operator!=(x, y):
  → NOT (x == y)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 60     | 34         |
| Functions     | 6      | 6          |
