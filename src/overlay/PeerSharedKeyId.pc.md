## Pseudocode: stellar-core/src/overlay/PeerSharedKeyId.cpp

### operator==

```
→ (x.ecdhPublicKey == y.ecdhPublicKey) and (x.role == y.role)
```

### operator!=

```
→ !(x == y)
```

### hash<PeerSharedKeyId>::operator()

```
→ hash(x.ecdhPublicKey) XOR hash(x.role)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 34     | 6          |
| Functions     | 3      | 3          |
