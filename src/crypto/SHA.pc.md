## Pseudocode: stellar-core/src/crypto/SHA.cpp

SHA-256 one-shot and streaming hash, HMAC-SHA256,
and HKDF extract/expand operations using libsodium.

### sha256

```
function sha256(bin):
  out = new uint256
  status = crypto_hash_sha256(
    out, bin.data, bin.size
  )
  GUARD status != 0
    → error "crypto_hash_sha256"
  → out
```

### subSha256

```
function subSha256(seed, counter):
  sha = new SHA256
  sha.add(seed)
  sha.add(xdr_to_opaque(counter))
  → sha.finish()
```

**Calls**: [SHA256::add](#sha256add), [SHA256::finish](#sha256finish)

### SHA256::reset

```
function reset():
  status = crypto_hash_sha256_init(mState)
  GUARD status != 0
    → error "crypto_hash_sha256_init"
  MUTATE mFinished = false
```

### SHA256::add

```
function add(bin):
  GUARD mFinished
    → error "adding bytes to finished SHA256"
  status = crypto_hash_sha256_update(
    mState, bin.data, bin.size
  )
  GUARD status != 0
    → error "crypto_hash_sha256_update"
```

### SHA256::finish

```
function finish():
  out = new uint256
  ASSERT: sizeof(out) == sha256_BYTES
  GUARD mFinished
    → error "finishing already-finished SHA256"
  status = crypto_hash_sha256_final(
    mState, out
  )
  GUARD status != 0
    → error "crypto_hash_sha256_final"
  MUTATE mFinished = true
  → out
```

### hmacSha256

"HMAC-SHA256"

```
function hmacSha256(key, bin):
  out = new HmacSha256Mac
  status = crypto_auth_hmacsha256(
    out.mac, bin.data, bin.size, key.key
  )
  GUARD status != 0
    → error "crypto_auth_hmacsha256"
  → out
```

### hmacSha256Verify

```
function hmacSha256Verify(hmac, key, bin):
  → crypto_auth_hmacsha256_verify(
      hmac.mac, bin.data, bin.size,
      key.key
    ) == 0
```

### hkdfExtract

"Unsalted HKDF-extract(bytes) == HMAC(<zero>, bytes)"

```
function hkdfExtract(bin):
  zerosalt = new HmacSha256Key (all zeros)
  mac = hmacSha256(zerosalt, bin)
  key = new HmacSha256Key
  key.key = mac.mac
  → key
```

**Calls**: [hmacSha256](#hmacsha256)

### hkdfExpand

"Single-step HKDF-expand(key, bytes)
 == HMAC(key, bytes|0x1)"

```
function hkdfExpand(key, bin):
  bytes = copy of bin
  append 0x01 to bytes
  mac = hmacSha256(key, bytes)
  out = new HmacSha256Key
  out.key = mac.mac
  → out
```

**Calls**: [hmacSha256](#hmacsha256)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 85     | 68         |
| Functions     | 9      | 9          |
