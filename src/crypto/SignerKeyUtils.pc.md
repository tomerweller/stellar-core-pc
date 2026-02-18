## Pseudocode: stellar-core/src/crypto/SignerKeyUtils.cpp

Factory functions that construct SignerKey values for
pre-auth transaction hashes, hash-x preimages, and
ed25519 signed payloads.

### preAuthTxKey (TransactionFrame)

```
function preAuthTxKey(tx):
  sk = new SignerKey
  sk.type = SIGNER_KEY_TYPE_PRE_AUTH_TX
  sk.preAuthTx = tx.getContentsHash()
  → sk
```

### preAuthTxKey (FeeBumpTransactionFrame)

```
function preAuthTxKey(tx):
  sk = new SignerKey
  sk.type = SIGNER_KEY_TYPE_PRE_AUTH_TX
  sk.preAuthTx = tx.getContentsHash()
  → sk
```

### hashXKey

```
function hashXKey(bs):
  sk = new SignerKey
  sk.type = SIGNER_KEY_TYPE_HASH_X
  sk.hashX = sha256(bs)
  → sk
```

**Calls**: [sha256](SHA.pc.md#sha256)

### ed25519PayloadKey

```
function ed25519PayloadKey(ed25519, payload):
  sk = new SignerKey
  sk.type =
    SIGNER_KEY_TYPE_ED25519_SIGNED_PAYLOAD
  sk.ed25519SignedPayload.ed25519 = ed25519
  sk.ed25519SignedPayload.payload = payload
  → sk
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 30     | 24         |
| Functions     | 4      | 4          |
