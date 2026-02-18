## Pseudocode: stellar-core/src/crypto/ShortHash.cpp

SipHash-2-4-based short hashing for hash tables, with a
process-wide random key and mutex-protected state.

### shortHash::initialize

```
function initialize():
  lock(gKeyMutex)
  crypto_shorthash_keygen(gKey)
```

### shortHash::getShortHashInitKey

```
function getShortHashInitKey():
  lock(gKeyMutex)
  arr = copy of gKey
  → arr
```

### shortHash::computeHash

```
function computeHash(b):
  lock(gKeyMutex)
  MUTATE gHaveHashed = true
  ASSERT: sizeof(uint64) == shorthash_BYTES
  res = crypto_shorthash(b.data, b.size, gKey)
  → res
```

### XDRShortHasher::constructor

```
function XDRShortHasher():
  lock(gKeyMutex)
  MUTATE gHaveHashed = true
  state = new SipHash24(gKey)
```

### XDRShortHasher::hashBytes

```
function hashBytes(bytes, len):
  state.update(bytes, len)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 30     | 22         |
| Functions     | 5      | 5          |
