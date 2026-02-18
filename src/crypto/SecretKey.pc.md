## Pseudocode: stellar-core/src/crypto/SecretKey.cpp

Ed25519 secret/public key management, signature creation,
signature verification with a process-wide cache, and
StrKey logging utilities.

CONST VERIFY_SIG_CACHE_SIZE = 250,000

### Helper: verifySigCacheKey

```
function verifySigCacheKey(key, signature, bin):
  ASSERT: key.type == ED25519
  hasher = new BLAKE2
  hasher.add(key.ed25519)
  hasher.add(signature)
  hasher.add(bin)
  → hasher.finish()
```

**Calls**: [BLAKE2::add](BLAKE2.pc.md#blake2add), [BLAKE2::finish](BLAKE2.pc.md#blake2finish)

### SecretKey::getPublicKey

```
function getPublicKey():
  → mPublicKey
```

### SecretKey::getSeed

```
function getSeed():
  ASSERT: mKeyType == ED25519
  seed = new Seed
  seed.keyType = mKeyType
  status = crypto_sign_ed25519_sk_to_seed(
    seed.data, mSecretKey.data
  )
  GUARD status != 0
    → error "error extracting seed"
  → seed
```

### SecretKey::getStrKeySeed

```
function getStrKeySeed():
  ASSERT: mKeyType == ED25519
  → toStrKey(STRKEY_SEED_ED25519, getSeed().data)
```

**Calls**: [getSeed](#secretkeygetseed), [toStrKey](StrKey.pc.md#tostrkey)

### SecretKey::getStrKeyPublic

```
function getStrKeyPublic():
  → KeyUtils::toStrKey(getPublicKey())
```

### SecretKey::isZero

```
function isZero():
  for each byte i in mSecretKey:
    if i != 0:
      → false
  → true
```

### SecretKey::sign

```
function sign(bin):
  ASSERT: mKeyType == ED25519
  out = new Signature[64 bytes]
  status = crypto_sign_detached(
    out, null, bin.data, bin.size,
    mSecretKey
  )
  GUARD status != 0
    → error "error while signing"
  → out
```

### SecretKey::random

```
function random():
  sk = new SecretKey
  ASSERT: sk.keyType == ED25519
  status = crypto_sign_keypair(
    sk.publicKey.ed25519, sk.secretKey
  )
  GUARD status != 0
    → error "error generating random secret key"
  → sk
```

### SecretKey::fromSeed

```
function fromSeed(seed):
  sk = new SecretKey
  ASSERT: sk.keyType == ED25519
  GUARD seed.size != SEED_BYTES
    → error "seed does not match byte size"
  status = crypto_sign_seed_keypair(
    sk.publicKey.ed25519, sk.secretKey,
    seed.data
  )
  GUARD status != 0
    → error "error generating secret key from seed"
  → sk
```

### SecretKey::fromStrKeySeed

```
function fromStrKeySeed(strKeySeed):
  (ver, seed) = fromStrKey(strKeySeed)
  GUARD decode failed
    OR ver != STRKEY_SEED_ED25519
    OR seed.size != SEED_BYTES
    OR strKeySeed.size != expectedStrKeySize
    → error "invalid seed"

  sk = new SecretKey
  ASSERT: sk.keyType == ED25519
  status = crypto_sign_seed_keypair(
    sk.publicKey.ed25519, sk.secretKey,
    seed.data
  )
  GUARD status != 0
    → error "error generating from seed"
  → sk
```

**Calls**: [fromStrKey](StrKey.pc.md#fromstrkey), [getStrKeySize](StrKey.pc.md#getstrkeysize)

### PubKeyUtils::clearVerifySigCache

```
function clearVerifySigCache():
  lock(gVerifySigCacheMutex)
  gVerifySigCache.clear()
```

### PubKeyUtils::enableRustDalekVerify

```
function enableRustDalekVerify():
  lock(gVerifySigCacheMutex)
  MUTATE gUseRustDalekVerify = true
```

### PubKeyUtils::seedVerifySigCache

```
function seedVerifySigCache(seed):
  lock(gVerifySigCacheMutex)
  gVerifySigCache.seed(seed)
```

### PubKeyUtils::flushVerifySigCacheCounts

```
function flushVerifySigCacheCounts(
    out hits, out misses):
  lock(gVerifySigCacheMutex)
  hits = gVerifyCacheHit
  misses = gVerifyCacheMiss
  MUTATE gVerifyCacheHit = 0
  MUTATE gVerifyCacheMiss = 0
```

### KeyFunctions<PublicKey>::getKeyVersionIsSupported

```
function getKeyVersionIsSupported(keyVersion):
  switch keyVersion:
    case STRKEY_PUBKEY_ED25519: → true
    default:                    → false
```

### KeyFunctions<PublicKey>::getKeyVersionIsVariableLength

```
function getKeyVersionIsVariableLength(keyVersion):
  → false
```

### KeyFunctions<PublicKey>::toKeyType

```
function toKeyType(keyVersion):
  switch keyVersion:
    case STRKEY_PUBKEY_ED25519:
      → PUBLIC_KEY_TYPE_ED25519
    default:
      → error "invalid public key type"
```

### KeyFunctions<PublicKey>::toKeyVersion

```
function toKeyVersion(keyType):
  switch keyType:
    case PUBLIC_KEY_TYPE_ED25519:
      → STRKEY_PUBKEY_ED25519
    default:
      → error "invalid public key type"
```

### KeyFunctions<PublicKey>::getEd25519Value

```
function getEd25519Value(key):
  switch key.type:
    case PUBLIC_KEY_TYPE_ED25519:
      → key.ed25519
    default:
      → error "invalid public key type"
```

### KeyFunctions<PublicKey>::getKeyValue

```
function getKeyValue(key):
  → xdr_to_opaque(getEd25519Value(key))
```

**Calls**: [getEd25519Value](#keyfunctionspublickeygetED25519value)

### KeyFunctions<PublicKey>::setKeyValue

```
function setKeyValue(key, data):
  switch key.type:
    case PUBLIC_KEY_TYPE_ED25519:
      xdr_from_opaque(data, key.ed25519)
    default:
      → error "invalid public key type"
```

### PubKeyUtils::verifySig

"Process-wide global Ed25519 signature-verification
 cache. This is a pure mathematical function and has
 no relationship to the state of the process; caching
 its results centrally makes all signature-verification
 faster and has no effect on correctness."

```
function verifySig(key, signature, bin):
  ASSERT: key.type == ED25519
  GUARD signature.size != 64
    → {valid=false, NO_LOOKUP}

  cacheKey = verifySigCacheKey(
    key, signature, bin
  )

  lock(gVerifySigCacheMutex):
    if gVerifySigCache.exists(cacheKey):
      MUTATE gVerifyCacheHit += 1
      → {gVerifySigCache.get(cacheKey), HIT}
    shouldUseRustDalek = gUseRustDalekVerify

  if shouldUseRustDalek:
    ok = verify_ed25519_signature_dalek(
      key.ed25519, signature, bin
    )
  else:
    ok = crypto_sign_verify_detached(
      signature, bin, key.ed25519
    ) == 0

  lock(gVerifySigCacheMutex):
    MUTATE gVerifyCacheMiss += 1
    gVerifySigCache.put(cacheKey, ok)
  → {ok, MISS}
```

**Calls**: [verifySigCacheKey](#helper-verifysigcachekey)

### PubKeyUtils::random

```
function random():
  pk = new PublicKey(type=ED25519)
  fill pk.ed25519 with random bytes
  → pk
```

### StrKeyUtils::logKey

```
function logKey(stream, key):
  "see if it's a public key"
  try:
    pk = KeyUtils::fromStrKey<PublicKey>(key)
    logPublicKey(stream, pk)
    return

  "see if it's a seed"
  try:
    sk = SecretKey::fromStrKeySeed(key)
    logSecretKey(stream, sk)
    return

  "if it's a hex string, display in all forms"
  try:
    data = hexToBin256(key)
    pk = PublicKey(type=ED25519, ed25519=data)
    logPublicKey(stream, pk)
    sk = SecretKey::fromSeed(data)
    logSecretKey(stream, sk)
    print other StrKey interpretations:
      PRE_AUTH_TX, HASH_X,
      SIGNED_PAYLOAD, MUXED_ACCOUNT,
      CONTRACT
    return

  "try generic strkey decoding"
  (ver, decoded) = fromStrKey(key)
  if success:
    print type name for ver
    print hex of decoded
    return

  print "Unknown key type"
```

**Calls**: [fromStrKeySeed](#secretkeyfromstrkeyseed), [fromSeed](#secretkeyfromseed), [hexToBin256](Hex.pc.md#hextobin256), [fromStrKey](StrKey.pc.md#fromstrkey)

### HashUtils::random

```
function random():
  res = new Hash
  fill res with random bytes
  → res
```

### hash<PublicKey>

```
function hash(k):
  ASSERT: k.type == ED25519
  → hash(k.ed25519)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 350    | 200        |
| Functions     | 25     | 25         |
