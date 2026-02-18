## Pseudocode: stellar-core/src/database/DatabaseUtils.cpp

Utility for batch-deleting old ledger entries from database tables.

### deleteOldEntriesHelper

```
fn deleteOldEntriesHelper(sess, ledgerSeq, count,
                          tableName, ledgerSeqColumn):
  curMin = SELECT MIN(ledgerSeqColumn) FROM tableName

  if got valid result:
    "safe to cast down as it's at most ledgerSeq"
    m = min(curMin + count, ledgerSeq)
    DELETE FROM tableName
      WHERE ledgerSeqColumn <= m
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 16     | 8          |
| Functions     | 1      | 1          |
