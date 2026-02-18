## Pseudocode: stellar-core/src/ledger/LedgerRange.cpp

Simple value type representing a contiguous range of ledger
sequence numbers defined by a first ledger and a count.

### LedgerRange (constructor)

```
LedgerRange(first, count):
  ASSERT: count == 0 OR first > 0
  set mFirst = first
  set mCount = count
```

### toString

```
toString():
  → "[{first},{first + count})"
```

### operator==

```
operator==(x, y):
  if x.mFirst != y.mFirst → false
  if x.mCount != y.mCount → false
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
| Lines (logic) | 30     | 14         |
| Functions     | 4      | 4          |
