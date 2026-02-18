## Pseudocode: stellar-core/src/catchup/ApplyLedgerWork.cpp

Thin work wrapper that applies a single ledger close to the
local ledger via LedgerManager.

### onRun

```
onRun():
  ledgerManager.applyLedger(
    ledgerCloseData, externalize=false)
  -> WORK_SUCCESS
```

**Calls**: [LedgerManager::applyLedger](../ledger/LedgerManager.pc.md#applyLedger)

### onAbort

```
onAbort():
  -> true
```

### getStatus

```
getStatus():
  -> "apply ledger {ledgerCloseData.ledgerSeq}"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~20    | ~10        |
| Functions     | 3      | 3          |
