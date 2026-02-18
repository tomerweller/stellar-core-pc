# Pseudocode: stellar-core/src/util/HashOfHash.cpp

## Module: std::hash specialization for uint256

---

### hash<uint256>::operator()

```
→ shortHash::computeHash(first 8 bytes of x)
```

**Calls**: [shortHash::computeHash](../crypto/ShortHash.pc.md#computeHash)

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~5     | ~3         |
| Functions    | 1      | 1          |
