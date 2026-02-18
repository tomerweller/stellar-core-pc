## Pseudocode: stellar-core/src/transactions/SignatureChecker.cpp

Validates transaction signatures against a set of signers, accumulating weight until a threshold is met. Tracks signature cache metrics for the checkValid/apply flow.

### constructor

```
store protocolVersion, contentsHash, signatures
usedSignatures = array of false, size = signatures.size
```

### checkSignature

```
@version(=7):
  → true

signers = split signersV by key type
totalWeight = 0

"compare all available PRE_AUTH_TX with current
 transaction hash"
for each signer in signers[PRE_AUTH_TX]:
  if signer.key.preAuthTx == contentsHash:
    w = signer.weight
    @version(≥10):
      if w > UINT8_MAX:
        w = UINT8_MAX
    totalWeight += w
    if totalWeight >= neededWeight:
      → true

verified = verifyAll(signers[HASH_X],
  verify using verifyHashX(sig, signer.key))
if verified: → true

verified = verifyAll(signers[ED25519],
  verify using verify(sig, signer.key, hash))
if verified: → true

verified = verifyAll(signers[ED25519_SIGNED_PAYLOAD],
  verify using verifyEd25519SignedPayload(
    sig, signer.key))
if verified: → true

→ false
```

**Calls**: [verifyAll](#helper-verifyall) | [verifyHashX](SignatureUtils.pc.md#verifyhashx) | [verify](SignatureUtils.pc.md#verify) | [verifyEd25519SignedPayload](SignatureUtils.pc.md#verifyed25519signedpayload)

### Helper: verifyAll

```
for each sig at index i in signatures:
  for each signer in signers:
    if verify(sig, signer) is true:
      usedSignatures[i] = true
      w = signer.weight
      @version(≥10):
        if w > UINT8_MAX:
          w = UINT8_MAX
      totalWeight += w
      if totalWeight >= neededWeight:
        → true
      remove signer from list
      break

→ false
```

### checkAllSignaturesUsed

```
@version(=7):
  → true

for each flag in usedSignatures:
  if flag is false:
    → false
→ true
```

### flushTxSigCacheCounts

```
lock mutex
result = (cacheHits, cacheLookups)
reset cacheHits = 0
reset cacheLookups = 0
→ result
```

### disableCacheMetricsTracking

```
trackCacheMetrics = false
```

### updateTxSigCacheMetrics

```
GUARD trackCacheMetrics is false → return

lock mutex
if cacheLookupRes != NO_LOOKUP:
  ++cacheLookups
if cacheLookupRes == HIT:
  ++cacheHits
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~100 | ~65 |
| Functions | 6 | 6 |
