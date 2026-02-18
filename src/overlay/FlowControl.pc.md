## Pseudocode: stellar-core/src/overlay/FlowControl.cpp

Per-peer flow control that manages both message-count and
byte-count capacity for flood messages (transactions, SCP,
adverts, demands). Maintains four priority-ordered outbound
queues, applies back-pressure via SEND_MORE_EXTENDED, and
enforces queue size limits with trimming.

### FlowControl (constructor)

```
ASSERT: threadIsMain()
initialize flowControlCapacity (messages)
initialize flowControlBytesCapacity (bytes)
set noOutboundCapacity = now()
```

### hasOutboundCapacity

```
ASSERT: not main thread (or not using background thread)
→ messageCapacity.hasOutboundCapacity(msg)
  AND bytesCapacity.hasOutboundCapacity(msg)
```

### noOutboundCapacityTimeout

```
→ noOutboundCapacity has value
  AND (now - noOutboundCapacity) >= timeout
```

### setPeerID

```
ASSERT: threadIsMain()
MUTATE nodeID = peerID
```

### maybeReleaseCapacity

```
ASSERT: threadIsMain()

if msg.type == SEND_MORE_EXTENDED:
  if noOutboundCapacity has value:
    record metric: flood throttle duration
  clear noOutboundCapacity

  messageCapacity.releaseOutboundCapacity(msg)
  bytesCapacity.releaseOutboundCapacity(msg)
```

**Calls**: `FlowControlCapacity::releaseOutboundCapacity`

### processSentMessages

```
ASSERT: not main thread (or not using background thread)

for each priority queue index i:
  for each sent message in sentMessages[i]:
    queue = outboundQueues[i]

    if queue empty OR message != queue.front:
      "queue got cleaned up, skip"
      continue

    switch queue.front.message.type:
      TRANSACTION:
        s = bytesCapacity.getMsgResourceCount(msg)
        ASSERT: txQueueByteCount >= s
        MUTATE txQueueByteCount -= s
      SCP_MESSAGE:
        (no tracking)
      FLOOD_DEMAND:
        s = front.floodDemand.txHashes.size
        ASSERT: demandQueueTxHashCount >= s
        MUTATE demandQueueTxHashCount -= s
      FLOOD_ADVERT:
        s = front.floodAdvert.txHashes.size
        ASSERT: advertQueueTxHashCount >= s
        MUTATE advertQueueTxHashCount -= s
      default:
        error "Unknown message type"

    pop front of queue
```

### getNextBatchToSend

```
ASSERT: not main thread (or not using background thread)

batchToSend = []
for each queue in outboundQueues:
  for each outboundMsg in queue:
    if not hasOutboundCapacity(msg):
      "Start a timeout for SEND_MORE"
      set noOutboundCapacity = now()
      break

    if outboundMsg.beingSent:
      continue

    append outboundMsg to batchToSend
    mark outboundMsg.beingSent = true

    messageCapacity.lockOutboundCapacity(msg)
    bytesCapacity.lockOutboundCapacity(msg)

    NOTE: "Do not pop messages here, cleanup
    after the call to async_write"

→ batchToSend
```

**Calls**: `FlowControlCapacity::lockOutboundCapacity`

### updateMsgMetrics

```
diff = now - timePlaced

switch msg.type:
  TRANSACTION:
    ASSERT: isFloodMessage(msg)
    update outboundQueueDelayTxs(diff)
  SCP_MESSAGE:
    update outboundQueueDelaySCP(diff)
  FLOOD_DEMAND:
    update outboundQueueDelayDemand(diff)
  FLOOD_ADVERT:
    update outboundQueueDelayAdvert(diff)
  default:
    error "Unknown message type"
```

### handleTxSizeIncrease

```
ASSERT: threadIsMain()
ASSERT: increase > 0
"Bump flood capacity to accommodate the upgrade"
bytesCapacity.handleTxSizeIncrease(increase)
```

### beginMessageProcessing

```
ASSERT: not main thread (or not using background thread)
→ messageCapacity.lockLocalCapacity(msg)
  AND bytesCapacity.lockLocalCapacity(msg)
```

### endMessageProcessing

```
floodDataProcessed +=
  messageCapacity.releaseLocalCapacity(msg)
floodDataProcessedBytes +=
  bytesCapacity.releaseLocalCapacity(msg)
totalMsgsProcessed++

ASSERT: floodDataProcessed <=
  FLOW_CONTROL_SEND_MORE_BATCH_SIZE

shouldSendMore =
  (floodDataProcessed == SEND_MORE_BATCH_SIZE)
  OR (floodDataProcessedBytes >= bytesBatchSize)

res = {0, 0, 0}
if totalMsgsProcessed == PEER_READING_CAPACITY:
  res.numTotalMessages = totalMsgsProcessed
  reset totalMsgsProcessed = 0

if shouldSendMore:
  res.numFloodMessages = floodDataProcessed
  res.numFloodBytes = floodDataProcessedBytes
  reset floodDataProcessed = 0
  reset floodDataProcessedBytes = 0

→ res
```

### canRead

```
→ bytesCapacity.canRead() AND messageCapacity.canRead()
```

### getNumMessages

```
ASSERT: msg.type == SEND_MORE_EXTENDED
→ msg.sendMoreExtendedMessage.numMessages
```

### getMessagePriority

```
switch msg.type:
  SCP_MESSAGE:   → 0
  TRANSACTION:   → 1
    ASSERT: isFloodMessage(msg)
  FLOOD_DEMAND:  → 2
  FLOOD_ADVERT:  → 3
  default:
    error "Unknown message type"
```

### isSendMoreValid

```
ASSERT: threadIsMain()

if msg.type != SEND_MORE_EXTENDED:
  errorMsg = "unexpected message type"
  → false

"SEND_MORE_EXTENDED must have non-zero bytes,
but _can_ have 0 messages to support upgrades"
if msg.sendMoreExtendedMessage.numBytes == 0:
  errorMsg = "invalid message"
  → false

overflow =
  numMessages > (UINT64_MAX - outboundCapacity)
  OR numBytes > (UINT64_MAX - outboundBytesCapacity)
if overflow:
  errorMsg = "Peer capacity overflow"
  → false

→ true
```

### addMsgAndMaybeTrimQueue

```
ASSERT: threadIsMain()
ASSERT: msg is not null

switch msg.type:
  SCP_MESSAGE:
    msgQInd = 0

  TRANSACTION:
    ASSERT: isFloodMessage(msg)
    msgQInd = 1
    bytes = bytesCapacity.getMsgResourceCount(msg)
    "Don't accept transactions that are over
    allowed byte limit"
    if bytes > herder.getMaxTxSize():
      return
    MUTATE txQueueByteCount += bytes

  FLOOD_DEMAND:
    msgQInd = 2
    MUTATE demandQueueTxHashCount +=
      msg.floodDemand.txHashes.size

  FLOOD_ADVERT:
    msgQInd = 3
    MUTATE advertQueueTxHashCount +=
      msg.floodAdvert.txHashes.size

  default:
    error "Unknown message type"

append msg with timestamp to outboundQueues[msgQInd]
limit = ledgerManager.lastMaxTxSetSizeOps

--- Trim queue if over limit ---
if type == TRANSACTION:
  isOverLimit = queue.size > limit
    OR txQueueByteCount > outboundQueueByteLimit
  "If at limit, probably really behind,
   so drop the entire queue"
  if isOverLimit:
    MUTATE txQueueByteCount = 0
    clear queue
    record metric: dropped txs

else if type == SCP_MESSAGE:
  "When at limit, do not drop SCP messages,
   critical to consensus"
  minSlot = herder.minLedgerSeqToRemember
  checkpointSeq = herder.mostRecentCheckpointSeq
  valueReplaced = false
  for each entry in queue:
    if entry.beingSent:
      skip
    if entry.slotIndex < minSlot
       AND entry.slotIndex != checkpointSeq:
      erase entry; dropped++
    else if not valueReplaced
            AND entry != last
            AND herder.isNewerNominationOrBallotSt(
                entry.statement, last.statement):
      ASSERT: last not beingSent
      ASSERT: entry not beingSent
      valueReplaced = true
      replace entry with last; pop last
      dropped++
    else:
      advance
  record metric: dropped SCP

else if type == FLOOD_ADVERT:
  if advertQueueTxHashCount > limit:
    MUTATE advertQueueTxHashCount = 0
    clear queue
    record metric: dropped adverts

else if type == FLOOD_DEMAND:
  if demandQueueTxHashCount > limit:
    MUTATE demandQueueTxHashCount = 0
    clear queue
    record metric: dropped demands
```

**Calls**: `Herder::getMinLedgerSeqToRemember`, `Herder::getMostRecentCheckpointSeq`, `Herder::isNewerNominationOrBallotSt`, `Herder::getMaxTxSize`

### getFlowControlJsonInfo

```
ASSERT: threadIsMain()

build JSON with:
  local_capacity.reading (if total capacity exists)
  local_capacity.flood
  peer_capacity
  local_capacity_bytes.reading (if total exists)
  local_capacity_bytes.flood
  peer_capacity_bytes

if not compact:
  add outbound_queue_delay_scp_p75
  add outbound_queue_delay_txs_p75
  add outbound_queue_delay_advert_p75
  add outbound_queue_delay_demand_p75

→ res
```

### maybeThrottleRead

```
if not canRead():
  record lastThrottle = now()
  → true
→ false
```

### stopThrottling

```
ASSERT: lastThrottle has value
record metric: read throttle duration
clear lastThrottle
```

### isThrottled

```
→ lastThrottle has value
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~625   | ~230       |
| Functions     | 19     | 19         |
