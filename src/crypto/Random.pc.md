## Pseudocode: stellar-core/src/crypto/Random.cpp

Generates cryptographically random byte vectors using
libsodium's `randombytes_buf`.

### randomBytes

```
function randomBytes(length):
  vec = new byte[length]
  fill vec with random bytes via
    randombytes_buf(vec, length)
  → vec
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 6      | 5          |
| Functions     | 1      | 1          |
