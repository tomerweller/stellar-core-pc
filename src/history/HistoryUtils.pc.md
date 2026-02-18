## Pseudocode: stellar-core/src/history/HistoryUtils.cpp

Template utility to seek forward in an XDR stream to find an entry matching a target ledger sequence.

### getHistoryEntryForLedger

```
fn getHistoryEntryForLedger(stream, currentEntry,
                            targetLedger, validateFn):
  readNextWithValidation = closure:
    res = stream.readOne(currentEntry)
    if res and validateFn exists:
      validateFn(currentEntry.ledgerSeq)
    → res

  do:
    if currentEntry.ledgerSeq < targetLedger:
      "Advancing past txhistory entry"
      continue

    else if currentEntry.ledgerSeq > targetLedger:
      "No entry for this ledger"
      break

    else:
      "Found the entry for our target ledger"
      → true

  while stream ok and readNextWithValidation()

  → false
```

**Template instantiations:**
- `getHistoryEntryForLedger<TransactionHistoryEntry>`
- `getHistoryEntryForLedger<TransactionHistoryResultEntry>`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 32     | 18         |
| Functions     | 1      | 1          |
