## Pseudocode: stellar-core/src/crypto/BLAKE2.cpp

BLAKE2b (generichash) one-shot and streaming hash operations
using libsodium's `crypto_generichash` API.

### blake2

```
function blake2(bin):
  ASSERT: generichash output == 32 bytes
  out = new uint256
  status = crypto_generichash(
    out, 32, bin.data, bin.size,
    key=null, keylen=0
  )
  GUARD status != 0
    → error "crypto_generichash"
  → out
```

### BLAKE2::reset

```
function reset():
  status = crypto_generichash_init(
    mState, key=null, keylen=0,
    outlen=generichash_BYTES
  )
  GUARD status != 0
    → error "crypto_generichash_init"
  MUTATE mFinished = false
```

### BLAKE2::add

```
function add(bin):
  GUARD mFinished
    → error "adding bytes to finished BLAKE2"
  status = crypto_generichash_update(
    mState, bin.data, bin.size
  )
  GUARD status != 0
    → error "crypto_generichash_update"
```

### BLAKE2::finish

```
function finish():
  GUARD mFinished
    → error "finishing already-finished BLAKE2"
  out = new uint256
  status = crypto_generichash_final(
    mState, out, 32
  )
  GUARD status != 0
    → error "crypto_generichash_final"
  → out
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 45     | 36         |
| Functions     | 4      | 4          |
