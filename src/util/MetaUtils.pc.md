# Pseudocode: stellar-core/src/util/MetaUtils.cpp

## Module: Transaction meta normalization (deterministic sort order)

---

### Helper: remap (LedgerEntryChangeType → sort order)

"order that we want is: STATE, CREATED, UPDATED, REMOVED, RESTORED"

```
reindex = [1, 2, 3, 0, 4]
ASSERT: type >= 0 AND type < 5
→ reindex[type]
```

### Helper: getKeyFromChange

```
match change.type():
  STATE    → LedgerEntryKey(change.state())
  CREATED  → LedgerEntryKey(change.created())
  UPDATED  → LedgerEntryKey(change.updated())
  REMOVED  → change.removed()
  RESTORED → LedgerEntryKey(change.restored())
→ key
```

### Helper: CmpLedgerEntryChanges::operator()

```
lT = (getKeyFromChange(l), remap(l.type()), sha256(l))
rT = (getKeyFromChange(r), remap(r.type()), sha256(r))
→ lT < rT
```

**Calls**: [getKeyFromChange](#getKeyFromChange) | [remap](#remap)

### Helper: sortChanges

```
sort(changes, CmpLedgerEntryChanges)
```

### Helper: normalizeOps

```
for each operationMeta in ops:
  sortChanges(operationMeta.changes)
```

---

### normalizeMeta (TransactionMeta)

```
match meta.version():
  0:
    normalizeOps(meta.operations)
  1:
    sortChanges(meta.v1.txChanges)
    normalizeOps(meta.v1.operations)
  2:
    sortChanges(meta.v2.txChangesBefore)
    sortChanges(meta.v2.txChangesAfter)
    normalizeOps(meta.v2.operations)
  3:
    sortChanges(meta.v3.txChangesBefore)
    sortChanges(meta.v3.txChangesAfter)
    normalizeOps(meta.v3.operations)
  4:
    sortChanges(meta.v4.txChangesBefore)
    sortChanges(meta.v4.txChangesAfter)
    normalizeOps(meta.v4.operations)
  default:
    ASSERT: false
```

**Calls**: [sortChanges](#sortChanges) | [normalizeOps](#normalizeOps)

### normalizeMeta (LedgerCloseMeta)

```
match lcm.version():
  0:
    for each upgrade in v0.upgradesProcessing:
      sortChanges(upgrade.changes)
    for each tx in v0.txProcessing:
      sortChanges(tx.feeProcessing)
      normalizeMeta(tx.txApplyProcessing)
  1:
    for each upgrade in v1.upgradesProcessing:
      sortChanges(upgrade.changes)
    for each tx in v1.txProcessing:
      sortChanges(tx.feeProcessing)
      normalizeMeta(tx.txApplyProcessing)
  2:
    for each upgrade in v2.upgradesProcessing:
      sortChanges(upgrade.changes)
    for each tx in v2.txProcessing:
      sortChanges(tx.feeProcessing)
      normalizeMeta(tx.txApplyProcessing)
  default:
    abort()
```

**Calls**: [sortChanges](#sortChanges) | [normalizeMeta](#normalizeMeta-TransactionMeta)

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~130   | ~65        |
| Functions    | 7      | 7          |
