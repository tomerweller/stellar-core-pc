## Pseudocode: stellar-core/src/transactions/SignatureUtils.cpp

Utility functions for creating and verifying decorated signatures (ed25519, hash-x, ed25519 signed payload).

### sign

```
result.signature = secretKey.sign(hash)
result.hint = getHint(secretKey.publicKey.ed25519)
→ result
```

**Calls**: [getHint](#gethint)

### verify (SignerKey overload)

```
pubKey = convertKey(signerKey)
→ verify(sig, pubKey, hash)
```

**Calls**: [verify](#verify-publickey-overload)

### verify (PublicKey overload)

```
GUARD !doesHintMatch(pubKey.ed25519, sig.hint)
                              → (false, NO_LOOKUP)
→ verifySig(pubKey, sig.signature, hash)
```

**Calls**: [doesHintMatch](#doeshintmatch)

### verifyEd25519SignedPayload

```
signedPayload = signer.ed25519SignedPayload()

GUARD !doesHintMatch(
  getSignedPayloadHint(signedPayload), sig.hint)
                              → (false, NO_LOOKUP)

pubKey.ed25519 = signedPayload.ed25519
→ verifySig(pubKey, sig.signature,
            signedPayload.payload)
```

**Calls**: [getSignedPayloadHint](#getsignedpayloadhint) | [doesHintMatch](#doeshintmatch)

### signHashX

```
out = copy of x bytes into signature
ASSERT: if x.data is null then x must be empty
result.signature = out
result.hint = getHint(sha256(x))
→ result
```

**Calls**: [getHint](#gethint)

### verifyHashX

```
GUARD !doesHintMatch(signerKey.hashX, sig.hint)
                              → false
→ signerKey.hashX == sha256(sig.signature)
```

**Calls**: [doesHintMatch](#doeshintmatch)

### getSignedPayloadHint

```
pubKeyHint = getHint(signedPayload.ed25519)
payloadHint = getHint(signedPayload.payload)
hint[0..3] = pubKeyHint[0..3] XOR payloadHint[0..3]
→ hint
```

**Calls**: [getHint](#gethint)

### getHint

```
GUARD bs is empty → empty hint

if hint.size > bs.size:
  copy bs.size bytes from start of bs
else:
  copy last hint.size bytes from bs
→ hint
```

NOTE: Hint is the last 4 bytes of the key material.

### doesHintMatch

```
GUARD bs.size < hint.size → false
→ (last hint.size bytes of bs) == hint
```

## Summary
| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~90 | ~55 |
| Functions | 8 | 8 |
