## Pseudocode: stellar-core/src/overlay/TxDemandsManager.cpp

Manages the pull-mode transaction demand cycle. Periodically
iterates over peers' advertised tx hashes, decides whether to
demand, retry, or discard each, batches demands per peer, and
tracks latency of fulfilled demands.

```
CONST MAX_DELAY_DEMAND = 2 seconds
CONST MAX_RETRY_COUNT  // (defined in header)
```

### start

```
demand()
```

### shutdown

```
cancel demandTimer
```

### getMaxDemandSize

```
ledgerCloseTime = expectedLedgerCloseTime
queueSizeInOps = getOpsFloodLedger(
    herder.maxQueueSizeOps, FLOOD_OP_RATE_PER_LEDGER)
queueSizeInOps += getOpsFloodLedger(
    herder.maxQueueSizeSorobanOps,
    FLOOD_SOROBAN_RATE_PER_LEDGER)
res = bigDivide(queueSizeInOps,
                FLOOD_DEMAND_PERIOD_MS,
                ledgerCloseTime, ROUND_UP)
→ clamp(res, 1, TX_DEMAND_VECTOR_MAX_SIZE)
```

**Calls**: `TxAdverts::getOpsFloodLedger`, `Herder::getMaxQueueSizeOps`, `Herder::getMaxQueueSizeSorobanOps`

### retryDelayDemand

```
res = numAttemptsMade * FLOOD_DEMAND_BACKOFF_DELAY_MS
→ min(res, MAX_DELAY_DEMAND)
```

### demandStatus

```
if tx is banned OR herder already has tx:
  → DISCARD

lookup txHash in demandHistoryMap
if not found:
  → DEMAND

demandedPeers = history entry's peer set
if peer already in demandedPeers:
  → DISCARD

numDemanded = size of demandedPeers
if numDemanded < MAX_RETRY_COUNT:
  if (now - lastDemanded) >= retryDelayDemand(numDemanded):
    → DEMAND
  else:
    → RETRY_LATER

→ DISCARD
```

**Calls**: `Herder::isBannedTx`, `Herder::getTx`

### startDemandTimer

```
schedule demandTimer(FLOOD_DEMAND_PERIOD_MS) → demand()
```

### demand

```
GUARD overlayManager is shutting down → return

now = clock.now()

--- Expire obsolete demand records ---
maxRetention = MAX_DELAY_DEMAND * MAX_RETRY_COUNT * 2
while pendingDemands not empty:
  entry = demandHistoryMap[pendingDemands.front]
  if (now - entry.firstDemanded) >= maxRetention:
    if not entry.latencyRecorded:
      record metric: abandoned demand
    pop pendingDemands
    erase from demandHistoryMap
  else:
    break

--- Build demand batches per peer ---
peers = overlayManager.getRandomAuthenticatedPeers()
maxDemandSize = getMaxDemandSize()

do:
  anyNewDemand = false
  for each peer in peers:
    while peer.demandList.size < maxDemandSize
          AND peer.hasAdvert():
      txHash = peer.popAdvert()
      switch demandStatus(txHash, peer):
        DEMAND:
          append txHash to peer's demand list
          if txHash not in demandHistoryMap:
            push txHash to pendingDemands
            record firstDemanded = now
          else:
            record metric: demand timeout
          record peer in demandHistoryMap[txHash]
          record lastDemanded = now
          anyNewDemand = true
          break inner loop (one new demand per pass)
        RETRY_LATER:
          append txHash to peer's retry list
        DISCARD:
          skip
while anyNewDemand

--- Send demands and re-queue retries ---
for each peer in peers:
  peer.sendTxDemand(demand list)
  peer.retryAdvert(retry list)

ASSERT: pendingDemands.size == demandHistoryMap.size
startDemandTimer()
```

**Calls**: `OverlayManager::getRandomAuthenticatedPeers`, `Peer::sendTxDemand`, `Peer::retryAdvert`

### recordTxPullLatency

```
lookup hash in demandHistoryMap
now = clock.now()

if found:
  --- End-to-end pull time ---
  if not entry.latencyRecorded:
    delta = now - entry.firstDemanded
    record metric: txPullLatency(delta)
    mark entry.latencyRecorded = true

  --- Per-peer pull time ---
  lookup peer in entry.peers
  if found:
    delta = now - peerDemandTime
    record metric: peerTxPullLatency(delta)
    record peer metric: pullLatency(delta)
```

### recvTxDemand

```
for each hash h in demand.txHashes:
  tx = herder.getTx(h)
  if tx exists:
    record metric: message fulfilled
    peer.sendMessage(tx.toStellarMessage())
  else:
    if herder.isBannedTx(h):
      record metric: banned message unfulfilled
    else:
      record metric: unknown message unfulfilled
```

**Calls**: `Herder::getTx`, `Herder::isBannedTx`, `Peer::sendMessage`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~340   | ~120       |
| Functions     | 8      | 8          |
