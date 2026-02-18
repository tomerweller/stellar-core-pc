## Pseudocode: stellar-core/src/historywork/Progress.cpp

Utility function for formatting progress strings during batch work.

### fmtProgress

```
step = checkpointFrequency
"Step is only ever 8 or 64."
ASSERT: step != 0

if range.count == 0:
  → "<task> 0/0 (100%)"

first = range.first
last = range.last

clamp curr to [first, last]
if last < first:
  last = first

done = 1 + ((curr - first) / step)
total = 1 + ((last - first) / step)
pct = (100 * done) / total

→ "<task> done/total (pct%)"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 30     | 15         |
| Functions     | 1      | 1          |
