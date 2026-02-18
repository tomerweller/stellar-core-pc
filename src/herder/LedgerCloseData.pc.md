## Pseudocode: stellar-core/src/herder/LedgerCloseData.cpp

Data structure for passing ledger close information from Herder to
LedgerManager. Includes a human-readable formatter for StellarValue.

### LedgerCloseData (constructor)

```
LedgerCloseData(ledgerSeq, txSet, value, expectedHash):
  store ledgerSeq, txSet, value, expectedHash
  ASSERT: txSet.contentsHash == value.txSetHash
```

### stellarValueToString

```
stellarValueToString(config, sv):
  result = "["

  if sv.ext is STELLAR_VALUE_SIGNED:
    append " SIGNED@" + shortString(sv.nodeID)

  append " txH: " + hexAbbrev(sv.txSetHash)
  append ", ct: " + sv.closeTime
  append ", upgrades: ["

  for each upgrade in sv.upgrades:
    if upgrade is empty:
      append "<empty>"
    else:
      try:
        lupgrade = deserialize(upgrade)  REF: Upgrades::toString
        append Upgrades.toString(lupgrade)
      on error:
        append "<unknown>"

  append " ] ]"
  → result
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 50     | 28         |
| Functions     | 2      | 2          |
