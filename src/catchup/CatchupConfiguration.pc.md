## Pseudocode: stellar-core/src/catchup/CatchupConfiguration.cpp

Provides catchup configuration: target ledger, count of
ledgers to replay, and mode. Includes ledger string parsers.

### constructor (with hash)

```
CatchupConfiguration(ledgerHashPair, count, mode):
  mCount = count
  mLedgerHashPair = ledgerHashPair
  mMode = mode
```

### constructor (ledger number)

```
CatchupConfiguration(toLedger, count, mode):
  mCount = count
  mLedgerHashPair = (toLedger, none)
  mMode = mode
```

### resolve

```
resolve(remoteCheckpoint):
  cfg = copy of self
  if toLedger() == CURRENT:
    cfg.ledgerHashPair.first = remoteCheckpoint
  -> cfg
```

### parseLedger

```
parseLedger(str):
  if str == "current":
    -> CURRENT

  result = parseUnsignedLong(str)
  GUARD parse incomplete OR result < 2
    -> error "{str} is not a valid ledger number"
  -> result
```

### parseLedgerCount

```
parseLedgerCount(str):
  if str == "max":
    -> UINT32_MAX

  result = parseUnsignedLong(str)
  GUARD parse incomplete
    -> error "{str} is not a valid ledger count"
  -> result
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~50    | ~30        |
| Functions     | 5      | 5          |
