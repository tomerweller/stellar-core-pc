# Pseudocode: stellar-core/src/util/RandHasher.cpp

## Module: Random hash mixer initialization

---

### randHash::initialize

```
lock(gInitMutex)
GUARD already initialized → return
gMixer = rand_uniform(SIZE_MIN, SIZE_MAX)
gHaveInitialized = true
```

**Calls**: [rand_uniform](Math.pc.md#rand_uniform)

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~12    | ~6         |
| Functions    | 1      | 1          |
