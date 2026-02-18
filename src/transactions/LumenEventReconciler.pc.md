## Pseudocode: stellar-core/src/transactions/LumenEventReconciler.cpp

Reconciles XLM balance changes from ledger deltas into mint or burn events for pre-protocol-8 operations where balance changes were not tracked explicitly by the inflation operation.

### Helper: calculateDeltaBalance

```
calculateDeltaBalance(current, previous):
  type = (current or previous).type
  if type is LEDGER_ENTRY:
    entryType = (current or previous).data.type
    if entryType == ACCOUNT:
      -> (current ? current.balance : 0)
       - (previous ? previous.balance : 0)
  -> 0
```

### reconcileEvents

"Should only be called pre protocol 8"

```
reconcileEvents(txSourceAccount, operation,
                ltxDelta, opEventManager):
  deltaBalances = sum over ltxDelta.entry of
    calculateDeltaBalance(entry.current,
                          entry.previous)

  GUARD deltaBalances == 0 -> return

  opSource = operation.sourceAccount
             ?? txSourceAccount

  if deltaBalances > 0:
    emit mint event(native,
      opSource, deltaBalances,
      insertAtBeginning = true)
  else:
    emit burn event(native,
      opSource, abs(deltaBalances))
```

**Calls**: [calculateDeltaBalance](#helper-calculatedeltabalance), [newMintEvent](EventManager.pc.md#newmintevent), [newBurnEvent](EventManager.pc.md#newburnevent)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~50    | ~25        |
| Functions     | 2      | 2          |
