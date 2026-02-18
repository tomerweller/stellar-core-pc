# Pseudocode: stellar-core/src/util/MetricResetter.cpp

## Module: Visitor that clears all metric types

---

### Process (Counter)
```
counter.clear()
```

### Process (Meter)
```
meter.clear()
```

### Process (Histogram)
```
histogram.clear()
```

### Process (Timer)
```
timer.clear()
```

### Process (Buckets)
```
buckets.clear()
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~25    | ~10        |
| Functions    | 5      | 5          |
