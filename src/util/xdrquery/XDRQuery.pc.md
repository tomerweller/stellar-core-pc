## Pseudocode: stellar-core/src/util/xdrquery/XDRQuery.cpp

Lightweight constructors and accessors for XDR query
objects: matchers, field extractors, and accumulators
that operate over XDR-encoded ledger entries.

### XDRMatcher (constructor)

```
mQuery = query
mTtlGetter = ttlGetter
```

### XDRFieldExtractor (constructor)

```
mQuery = query
mTtlGetter = ttlGetter
```

### XDRFieldExtractor::getColumnNames

```
→ mFieldList.getColumnNames()
```

### XDRAccumulator (constructor)

```
mQuery = query
mTtlGetter = ttlGetter
```

### XDRAccumulator::getAccumulators

```
→ mAccumulatorList.getAccumulators()
```

### noTtlGetter

```
→ error "TTLGetter not available"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~30    | ~15        |
| Functions     | 6      | 6          |
