## Pseudocode: stellar-core/src/overlay/Hmac.cpp

### setSendMackey

```
LOCK mMutex
GUARD sendMacKey is not zero  → false (already set)
MUTATE mSendMacKey = key
→ true
```

### setRecvMackey

```
LOCK mMutex
GUARD recvMacKey is not zero  → false (already set)
MUTATE mRecvMacKey = key
→ true
```

### checkAuthenticatedMessage

"Verify sequence number and HMAC on incoming authenticated message"

```
LOCK mMutex
GUARD msg.sequence != mRecvMacSeq
  → false ("unexpected auth sequence")
GUARD isZero(mRecvMacKey)
  → false ("receive mac key is zero")
GUARD !hmacSha256Verify(msg.mac, mRecvMacKey,
         serialize(msg.sequence, msg.message))
  → false ("unexpected MAC")

MUTATE mRecvMacSeq += 1
→ true
```

**Calls**: hmacSha256Verify | isZero

### setAuthenticatedMessageBody

"Wrap a StellarMessage in an AuthenticatedMessage with sequence + HMAC"

```
LOCK mMutex
aMsg.message = msg

if msg.type != HELLO and msg.type != ERROR_MSG:
  aMsg.sequence = mSendMacSeq
  aMsg.mac = hmacSha256(mSendMacKey,
               serialize(mSendMacSeq, msg))
  MUTATE mSendMacSeq += 1
```

**Calls**: hmacSha256

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 89     | 28         |
| Functions     | 4      | 4          |
