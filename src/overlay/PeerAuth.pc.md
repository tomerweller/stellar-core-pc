## Pseudocode: stellar-core/src/overlay/PeerAuth.cpp

Manages peer authentication via ECDH key exchange and
HMAC-based MAC key derivation. Certs are signed by the
node seed and expire hourly, refreshed every half hour.

CONST expirationLimit = 3600  // seconds; 1 hour

### Helper: makeAuthCert

"Certs are refreshed every half hour, good for an hour."

```
makeAuthCert(app, pub):
  cert.pubkey = pub
  cert.expiration = app.timeNow() + expirationLimit

  hash = sha256(xdr_serialize(
    app.networkID,
    ENVELOPE_TYPE_AUTH,
    cert.expiration,
    cert.pubkey
  ))
  cert.sig = app.config.NODE_SEED.sign(hash)
  → cert
```

### constructor

```
PeerAuth(app):
  mECDHSecretKey = curve25519RandomSecret()
  mECDHPublicKey = curve25519DerivePublic(mECDHSecretKey)
  mCert = makeAuthCert(app, mECDHPublicKey)
  mSharedKeyCache = LRU cache (capacity 0xffff)
```

### getAuthCert

```
getAuthCert():
  if mCert.expiration < app.timeNow() + expirationLimit/2:
    mCert = makeAuthCert(app, mECDHPublicKey)
  → mCert
```

### verifyRemoteAuthCert

```
verifyRemoteAuthCert(remoteNode, cert):
  GUARD cert.expiration < app.timeNow()  → false

  hash = sha256(xdr_serialize(
    app.networkID,
    ENVELOPE_TYPE_AUTH,
    cert.expiration,
    cert.pubkey
  ))
  → PubKeyUtils::verifySig(remoteNode, cert.sig, hash)
                    REF: PubKeyUtils::verifySig
```

### getSharedKey

```
getSharedKey(remotePublic, role):
  key = {remotePublic, role}
  if mSharedKeyCache.exists(key):
    → mSharedKeyCache.get(key)

  value = curve25519DeriveSharedKey(
    mECDHSecretKey, mECDHPublicKey,
    remotePublic,
    role == WE_CALLED_REMOTE
  )                       REF: curve25519DeriveSharedKey
  mSharedKeyCache.put(key, value)
  → value
```

### getSendingMacKey

"If WE_CALLED_REMOTE then sending key is K_AB,
 A is local and B is remote."
"If REMOTE_CALLED_US then sending key is K_BA,
 B is local and A is remote."

```
getSendingMacKey(remotePublic, localNonce,
                 remoteNonce, role):
  buf = []
  if role == WE_CALLED_REMOTE:
    append 0 to buf
    append localNonce to buf
    append remoteNonce to buf
  else:
    append 1 to buf
    append localNonce to buf
    append remoteNonce to buf

  k = getSharedKey(remotePublic, role)
  → hkdfExpand(k, buf)
```

**Calls**: `getSharedKey`, `hkdfExpand`

### getReceivingMacKey

"If WE_CALLED_REMOTE then receiving key is K_BA,
 A is local and B is remote."
"If REMOTE_CALLED_US then receiving key is K_AB,
 B is local and A is remote."

```
getReceivingMacKey(remotePublic, localNonce,
                   remoteNonce, role):
  buf = []
  if role == WE_CALLED_REMOTE:
    append 1 to buf
    append remoteNonce to buf
    append localNonce to buf
  else:
    append 0 to buf
    append remoteNonce to buf
    append localNonce to buf

  k = getSharedKey(remotePublic, role)
  → hkdfExpand(k, buf)
```

**Calls**: `getSharedKey`, `hkdfExpand`

NOTE: Sending and receiving keys use mirrored byte
prefixes and nonce ordering to produce distinct keys.

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 100    | 72         |
| Functions     | 6      | 6          |
