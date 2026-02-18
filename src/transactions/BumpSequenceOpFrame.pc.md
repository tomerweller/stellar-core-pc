## Pseudocode: stellar-core/src/transactions/BumpSequenceOpFrame.cpp

### isOpSupported

```
→ version ≥ 10
```

### getThresholdLevel

```
"bumping sequence is low threshold"
→ LOW
```

### doCheckValid

```
GUARD bumpTo < 0              → BAD_SEQ
```

### doApply

```
sourceAccount = loadSourceAccount()
maybeUpdateAccountOnLedgerSeqUpdate(header,
  sourceAccount)
current = sourceAccount.seqNum

if bumpTo > current:
  MUTATE sourceAccount seqNum = bumpTo
  commit
@version(≥19):
  else:
    "we need to commit the changes from
    maybeUpdateAccountOnLedgerSeqUpdate"
    commit

→ SUCCESS
```

**Calls**: [maybeUpdateAccountOnLedgerSeqUpdate](TransactionUtils.pc.md#maybeupdateaccountonledgersequpdate)

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~45 | ~20 |
| Functions | 4 | 4 |
