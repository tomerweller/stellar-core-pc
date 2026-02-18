## Pseudocode: stellar-core/src/crypto/SignerKey.cpp

KeyFunctions specialization for SignerKey, mapping between
StrKey version bytes and SignerKeyType enum variants, and
extracting/setting key payload bytes by type.

### KeyFunctions<SignerKey>::getKeyTypeName

```
function getKeyTypeName():
  → "signer key"
```

### KeyFunctions<SignerKey>::getKeyVersionIsSupported

```
function getKeyVersionIsSupported(keyVersion):
  switch keyVersion:
    case STRKEY_PUBKEY_ED25519:          → true
    case STRKEY_PRE_AUTH_TX:             → true
    case STRKEY_HASH_X:                  → true
    case STRKEY_SIGNED_PAYLOAD_ED25519:  → true
    default:                             → false
```

### KeyFunctions<SignerKey>::getKeyVersionIsVariableLength

```
function getKeyVersionIsVariableLength(
    keyVersion):
  switch keyVersion:
    case STRKEY_PUBKEY_ED25519:  → false
    case STRKEY_PRE_AUTH_TX:     → false
    case STRKEY_HASH_X:          → false
    case STRKEY_SIGNED_PAYLOAD_ED25519: → true
    default:
      → error "invalid signer key type"
```

### KeyFunctions<SignerKey>::toKeyType

```
function toKeyType(keyVersion):
  switch keyVersion:
    case STRKEY_PUBKEY_ED25519:
      → SIGNER_KEY_TYPE_ED25519
    case STRKEY_PRE_AUTH_TX:
      → SIGNER_KEY_TYPE_PRE_AUTH_TX
    case STRKEY_HASH_X:
      → SIGNER_KEY_TYPE_HASH_X
    case STRKEY_SIGNED_PAYLOAD_ED25519:
      → SIGNER_KEY_TYPE_ED25519_SIGNED_PAYLOAD
    default:
      → error "invalid signer key type"
```

### KeyFunctions<SignerKey>::toKeyVersion

```
function toKeyVersion(keyType):
  switch keyType:
    case SIGNER_KEY_TYPE_ED25519:
      → STRKEY_PUBKEY_ED25519
    case SIGNER_KEY_TYPE_PRE_AUTH_TX:
      → STRKEY_PRE_AUTH_TX
    case SIGNER_KEY_TYPE_HASH_X:
      → STRKEY_HASH_X
    case SIGNER_KEY_TYPE_ED25519_SIGNED_PAYLOAD:
      → STRKEY_SIGNED_PAYLOAD_ED25519
    default:
      → error "invalid signer key type"
```

### KeyFunctions<SignerKey>::getEd25519Value

```
function getEd25519Value(key):
  switch key.type:
    case SIGNER_KEY_TYPE_ED25519:
      → key.ed25519
    default:
      → error "invalid signer key type"
```

### KeyFunctions<SignerKey>::getKeyValue

```
function getKeyValue(key):
  switch key.type:
    case SIGNER_KEY_TYPE_ED25519:
      → xdr_to_opaque(key.ed25519)
    case SIGNER_KEY_TYPE_PRE_AUTH_TX:
      → xdr_to_opaque(key.preAuthTx)
    case SIGNER_KEY_TYPE_HASH_X:
      → xdr_to_opaque(key.hashX)
    case SIGNER_KEY_TYPE_ED25519_SIGNED_PAYLOAD:
      → xdr_to_opaque(key.ed25519SignedPayload)
    default:
      → error "invalid signer key type"
```

### KeyFunctions<SignerKey>::setKeyValue

```
function setKeyValue(key, data):
  switch key.type:
    case SIGNER_KEY_TYPE_ED25519:
      xdr_from_opaque(data, key.ed25519)
    case SIGNER_KEY_TYPE_PRE_AUTH_TX:
      xdr_from_opaque(data, key.preAuthTx)
    case SIGNER_KEY_TYPE_HASH_X:
      xdr_from_opaque(data, key.hashX)
    case SIGNER_KEY_TYPE_ED25519_SIGNED_PAYLOAD:
      xdr_from_opaque(
        data, key.ed25519SignedPayload
      )
    default:
      → error "invalid signer key type"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 115    | 80         |
| Functions     | 8      | 8          |
