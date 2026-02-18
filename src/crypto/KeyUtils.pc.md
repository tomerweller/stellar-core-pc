## Pseudocode: stellar-core/src/crypto/KeyUtils.cpp

Maps StrKey version bytes to their expected key payload
sizes, used during StrKey encoding and decoding validation.

### KeyUtils::getKeyVersionSize

```
function getKeyVersionSize(keyVersion):
  switch keyVersion:
    case STRKEY_PUBKEY_ED25519:
    case STRKEY_SEED_ED25519:
      → 32  // crypto_sign_PUBLICKEYBYTES
    case STRKEY_PRE_AUTH_TX:
    case STRKEY_HASH_X:
      → 32
    case STRKEY_SIGNED_PAYLOAD_ED25519:
      → 96  // "32 bytes key + 64 bytes payload"
    default:
      → error "invalid key version"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 15     | 12         |
| Functions     | 1      | 1          |
