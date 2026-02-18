## Pseudocode: stellar-core/src/overlay/FlowControlCapacity.cpp

Manages flow-control capacity for peer message processing.
Two concrete variants: message-count based and byte-count
based. Tracks both local reading capacity (flood + total)
and outbound sending capacity.

---

## FlowControlMessageCapacity

### constructor

```
FlowControlMessageCapacity(config, nodeID):
  → base FlowControlCapacity(config, nodeID)
  mCapacity = getCapacityLimits()
```

### getMsgResourceCount

```
getMsgResourceCount(msg):
  "Each message takes one unit of capacity"
  → 1
```

### getCapacityLimits

```
getCapacityLimits():
  → {
    floodCapacity = config.PEER_FLOOD_READING_CAPACITY,
    totalCapacity = config.PEER_READING_CAPACITY
  }
```

### releaseOutboundCapacity

```
releaseOutboundCapacity(msg):
  ASSERT: msg.type == SEND_MORE_EXTENDED
  numMessages = FlowControl::getNumMessages(msg)
                        REF: FlowControl::getNumMessages
  if not hasOutboundCapacity(msg) and numMessages != 0:
    NOTE: log that we got outbound capacity
  MUTATE mOutboundCapacity += numMessages
```

### canRead

```
canRead():
  ASSERT: mCapacity.mTotalCapacity is set
  → *mCapacity.mTotalCapacity > 0
```

---

## FlowControlByteCapacity

### constructor

```
FlowControlByteCapacity(config, nodeID, capacity):
  → base FlowControlCapacity(config, nodeID)
  mCapacityLimits = {
    floodCapacity = capacity,
    totalCapacity = none
  }
  mCapacity = mCapacityLimits
```

### getCapacityLimits

```
getCapacityLimits():
  → mCapacityLimits
```

### getMsgResourceCount

```
getMsgResourceCount(msg):
  → msgBodySize(msg)
```

### releaseOutboundCapacity

```
releaseOutboundCapacity(msg):
  ASSERT: msg.type == SEND_MORE_EXTENDED
  numBytes = msg.sendMoreExtendedMessage.numBytes
  if not hasOutboundCapacity(msg) and numBytes != 0:
    NOTE: log that we got outbound byte capacity
  MUTATE mOutboundCapacity += numBytes
```

### canRead

```
canRead():
  ASSERT: mCapacity.mTotalCapacity is NOT set
  → true
```

### handleTxSizeIncrease

```
handleTxSizeIncrease(increase):
  MUTATE mCapacity.mFloodCapacity += increase
  MUTATE mCapacityLimits.mFloodCapacity += increase
```

---

## FlowControlCapacity (base)

### constructor

```
FlowControlCapacity(config, nodeID):
  ASSERT: threadIsMain()
  mConfig = config
  mNodeID = nodeID
```

### checkCapacityInvariants

```
checkCapacityInvariants():
  ASSERT: getCapacityLimits().mFloodCapacity
          >= mCapacity.mFloodCapacity

  if getCapacityLimits().mTotalCapacity is set:
    ASSERT: mCapacity.mTotalCapacity is set
    ASSERT: *getCapacityLimits().mTotalCapacity
            >= *mCapacity.mTotalCapacity
  else:
    ASSERT: mCapacity.mTotalCapacity is NOT set
```

### lockOutboundCapacity

```
lockOutboundCapacity(msg):
  if isFloodMessage(msg):
                        REF: OverlayManager::isFloodMessage
    ASSERT: hasOutboundCapacity(msg)
    MUTATE mOutboundCapacity -= getMsgResourceCount(msg)
```

### lockLocalCapacity

```
lockLocalCapacity(msg):
  checkCapacityInvariants()
  msgResources = getMsgResourceCount(msg)

  if mCapacity.mTotalCapacity is set:
    ASSERT: *mCapacity.mTotalCapacity >= msgResources
    MUTATE *mCapacity.mTotalCapacity -= msgResources

  if isFloodMessage(msg):
    "No capacity to process flood message"
    if mCapacity.mFloodCapacity < msgResources:
      → false

    MUTATE mCapacity.mFloodCapacity -= msgResources

  → true
```

### releaseLocalCapacity

```
releaseLocalCapacity(msg):
  releasedFloodCapacity = 0
  resourcesFreed = getMsgResourceCount(msg)

  if mCapacity.mTotalCapacity is set:
    MUTATE *mCapacity.mTotalCapacity += resourcesFreed

  if isFloodMessage(msg):
    releasedFloodCapacity = resourcesFreed
    MUTATE mCapacity.mFloodCapacity += resourcesFreed

  checkCapacityInvariants()
  → releasedFloodCapacity
```

### hasOutboundCapacity

```
hasOutboundCapacity(msg):
  → mOutboundCapacity >= getMsgResourceCount(msg)
```

### Helper: msgBodySize

```
msgBodySize(msg):
  → xdr_size(msg) as uint64
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 165    | 108        |
| Functions     | 14     | 14         |
