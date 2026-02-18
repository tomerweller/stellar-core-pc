## Pseudocode: stellar-core/src/overlay/TxAdverts.cpp

Manages outgoing and incoming transaction hash adverts for
pull-mode flooding. Batches outgoing adverts by count or
timer, and queues incoming adverts with bounded capacity.

CONST ADVERT_CACHE_SIZE = 50000

### constructor

```
TxAdverts(app):
  mApp = app
  mAdvertHistory = LRU cache (capacity ADVERT_CACHE_SIZE)
  mAdvertTimer = timer(app)
```

### flushAdvert

```
flushAdvert():
  GUARD mOutgoingTxHashes is empty     → return

  msg = new StellarMessage(type = FLOOD_ADVERT)
  msg.floodAdvert.txHashes = mOutgoingTxHashes
  mOutgoingTxHashes.clear()

  post on main thread:
    ASSERT: sendCb is set
    sendCb(msg)
```

### shutdown

```
shutdown():
  mAdvertTimer.cancel()
```

### start

```
start(sendCb):
  GUARD sendCb is null
    → error "sendCb must be set"
  mSendCb = sendCb
```

### startAdvertTimer

```
startAdvertTimer():
  mAdvertTimer.expires_from_now(
    config.FLOOD_ADVERT_PERIOD_MS
  )
  mAdvertTimer.async_wait(callback):
    if no error:
      flushAdvert()
```

**Calls**: `flushAdvert`

### queueOutgoingAdvert

```
queueOutgoingAdvert(txHash):
  if mOutgoingTxHashes is empty:
    startAdvertTimer()

  append txHash to mOutgoingTxHashes

  "Flush at earliest of:
   1. hash count reaches threshold
   2. oldest hash waited FLOOD_TX_PERIOD_MS"
  if mOutgoingTxHashes.size == getMaxAdvertSize():
    flushAdvert()
```

**Calls**: `startAdvertTimer`, `flushAdvert`, `getMaxAdvertSize`

### seenAdvert

```
seenAdvert(hash):
  → mAdvertHistory.exists(hash)
```

### rememberHash

```
rememberHash(hash, ledgerSeq):
  mAdvertHistory.put(hash, ledgerSeq)
```

### size

```
size():
  → mIncomingTxHashes.size
     + mTxHashesToRetry.size
```

### retryIncomingAdvert

```
retryIncomingAdvert(list):
  splice list onto end of mTxHashesToRetry
  limit = ledgerManager.getLastMaxTxSetSizeOps()
                  REF: LedgerManager::getLastMaxTxSetSizeOps
  while size() > limit:
    popIncomingAdvert()
```

**Calls**: `popIncomingAdvert`

### queueIncomingAdvert

```
queueIncomingAdvert(txHashes, seq):
  for each hash in txHashes:
    rememberHash(hash, seq)

  limit = ledgerManager.getLastMaxTxSetSizeOps()

  "If txHashes exceeds limit, skip the ones
   that would be immediately popped"
  startIdx = 0
  if txHashes.size > limit:
    startIdx = txHashes.size - limit

  for i = startIdx to txHashes.size:
    append txHashes[i] to mIncomingTxHashes

  while size() > limit:
    popIncomingAdvert()
```

**Calls**: `rememberHash`, `popIncomingAdvert`

### popIncomingAdvert

```
popIncomingAdvert():
  GUARD size() <= 0
    → error "No advert to pop"

  if mTxHashesToRetry is not empty:
    h = mTxHashesToRetry.front
    mTxHashesToRetry.pop_front()
    → h
  else:
    h = mIncomingTxHashes.front
    mIncomingTxHashes.pop_front()
    → h
```

NOTE: Retry hashes are drained before incoming hashes.

### clearBelow

```
clearBelow(ledgerSeq):
  mAdvertHistory.erase_if(
    seq → seq < ledgerSeq
  )
```

### getOpsFloodLedger

```
getOpsFloodLedger(maxOps, rate):
  opsToFlood = rate * maxOps
  ASSERT: opsToFlood >= 0.0
  → opsToFlood as int64
```

### getMaxAdvertSize

```
getMaxAdvertSize():
  ledgerCloseTime =
    ledgerManager.getExpectedLedgerCloseTime()

  opsToFloodPerLedger = getOpsFloodLedger(
    ledgerManager.getLastMaxTxSetSizeOps(),
    config.FLOOD_OP_RATE_PER_LEDGER
  )

  @version(>= SOROBAN_PROTOCOL_VERSION):
    limits = ledgerManager
             .getLastClosedSorobanNetworkConfig()
    opsToFloodPerLedger += getOpsFloodLedger(
      limits.ledgerMaxTxCount(),
      config.FLOOD_SOROBAN_RATE_PER_LEDGER
    )

  res = bigDivideOrThrow(
    opsToFloodPerLedger,
    config.FLOOD_ADVERT_PERIOD_MS,
    ledgerCloseTime,
    ROUND_UP
  )

  → clamp(res, 1, TX_ADVERT_VECTOR_MAX_SIZE)
```

**Calls**: `getOpsFloodLedger`, `bigDivideOrThrow`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 170    | 112        |
| Functions     | 14     | 14         |
