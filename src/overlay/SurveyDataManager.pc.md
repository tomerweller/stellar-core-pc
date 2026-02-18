## Pseudocode: stellar-core/src/overlay/SurveyDataManager.cpp

Manages the lifecycle of a time-sliced network survey through
three phases: INACTIVE → COLLECTING → REPORTING. During
collection, snapshots initial peer/node metrics. On
transition to reporting, finalizes delta metrics. Handles
phase timeouts and data retrieval for survey responses.

```
CONST COLLECTING_PHASE_MAX_DURATION = 30 minutes
CONST REPORTING_PHASE_MAX_DURATION  = 3 hours
```

```
STATE_MACHINE: SurveyPhase
  STATES: [INACTIVE, COLLECTING, REPORTING]
  TRANSITIONS:
    INACTIVE   → COLLECTING: startSurveyCollecting
    COLLECTING → REPORTING:  stopSurveyCollecting / timeout
    REPORTING  → INACTIVE:   timeout / reset
```

### Helper: fillTimeSlicedPeerDataList

```
if idx >= peerData.size:
  → empty list

maxEnd = min(peerData.size, idx + result.max_size)
copy peerData[idx..maxEnd] into result
→ result
```

### Helper: initializeCollectingPeerData

```
ASSERT: peerData map is empty
for each (id, peer) in peers:
  copy peer's current metrics as initial snapshot
    into peerData[id]
```

### startSurveyCollecting

```
if phase == INACTIVE:
  MUTATE phase = COLLECTING
  record collectStartTime = now()
  store nonce, surveyorID from message
  initialize collectingNodeData with
    (lostSyncCount, initialState)

  if inbound AND outbound collecting data are empty:
    initializeCollectingPeerData(inboundPeers)
    initializeCollectingPeerData(outboundPeers)
    → true

  emitInconsistencyError("startSurveyCollecting")
  → false

→ false   NOTE: already active survey
```

### startReportingPhase

```
GUARD phase != COLLECTING
      OR finalInboundPeerData not empty
      OR finalOutboundPeerData not empty
  → emitInconsistencyError, return false

MUTATE phase = REPORTING
record collectEndTime = now()

finalizePeerData(inboundPeers,
    collectingInbound → finalInbound)
finalizePeerData(outboundPeers,
    collectingOutbound → finalOutbound)
finalizeNodeData(config)

clear collectingInboundPeerData
clear collectingOutboundPeerData
→ true
```

**Calls**: `finalizePeerData`, `finalizeNodeData`

### stopSurveyCollecting

```
if phase == COLLECTING
   AND nonce matches
   AND surveyor matches:
  → startReportingPhase(inboundPeers,
                        outboundPeers, config)
→ false
```

### modifyNodeData

```
if phase == COLLECTING:
  if collectingNodeData has value:
    apply modifier function f
  else:
    emitInconsistencyError("modifyNodeData")
```

### modifyPeerData

```
if phase == COLLECTING:
  lookup peer in collectingInboundPeerData
  if found:
    apply modifier function f
    return

  lookup peer in collectingOutboundPeerData
  if found:
    apply modifier function f
```

### recordDroppedPeer

```
if phase == COLLECTING:
  if erase from collectingInboundPeerData == 0:
    erase from collectingOutboundPeerData

  if collectingNodeData has value:
    MUTATE collectingNodeData.droppedAuthenticatedPeers += 1
  else:
    emitInconsistencyError("recordDroppedPeer")
```

### getNonce

```
→ mNonce
```

### nonceIsReporting

```
→ phase == REPORTING AND nonce matches
```

### fillSurveyData

```
if phase == REPORTING
   AND nonce matches
   AND surveyor matches:
  GUARD finalNodeData is empty
    → emitInconsistencyError, return false

  response.nodeData = finalNodeData
  response.inboundPeers =
    fillTimeSlicedPeerDataList(
      finalInboundPeerData, request.inboundPeersIndex)
  response.outboundPeers =
    fillTimeSlicedPeerDataList(
      finalOutboundPeerData, request.outboundPeersIndex)
  → true
→ false
```

### getFinalNodeData

```
if phase != REPORTING OR finalNodeData is empty:
  emitInconsistencyError("getFinalNodeData()")
→ finalNodeData
```

### getFinalInboundPeerData

```
if phase != REPORTING:
  emitInconsistencyError("getFinalInboundPeerData()")
→ finalInboundPeerData
```

### getFinalOutboundPeerData

```
if phase != REPORTING:
  emitInconsistencyError("getFinalOutboundPeerData()")
→ finalOutboundPeerData
```

### surveyIsActive

```
→ phase != INACTIVE
```

### updateSurveyPhase

```
switch phase:
  COLLECTING:
    GUARD collectStartTime missing
          OR collectEndTime present
      → emitInconsistencyError, return
    if now > collectStartTime + collectingMaxDuration:
      "Survey collecting phase has expired.
       Advancing to reporting phase."
      startReportingPhase(inbound, outbound, config)

  REPORTING:
    GUARD collectStartTime missing
          OR collectEndTime missing
      → emitInconsistencyError, return
    if now > collectEndTime + reportingMaxDuration:
      "Survey reporting phase has expired.
       Resetting survey data."
      reset()

  INACTIVE:
    GUARD collectStartTime present
          OR collectEndTime present
      → emitInconsistencyError, return
    NOTE: nothing to do
```

### reset

```
MUTATE phase = INACTIVE
clear collectStartTime, collectEndTime
clear nonce, surveyor
clear collectingNodeData
clear collectingInboundPeerData
clear collectingOutboundPeerData
clear finalNodeData
clear finalInboundPeerData
clear finalOutboundPeerData
```

### emitInconsistencyError

```
log error: "Encountered inconsistent survey data
  while executing `<where>`. Resetting survey state."
reset()
```

### finalizeNodeData

```
GUARD finalNodeData already present
      OR collectingNodeData missing
  → emitInconsistencyError, return

create finalNodeData
MUTATE finalNodeData.addedAuthenticatedPeers =
  collectingNodeData.addedAuthenticatedPeers
MUTATE finalNodeData.droppedAuthenticatedPeers =
  collectingNodeData.droppedAuthenticatedPeers
MUTATE finalNodeData.totalInboundPeerCount =
  finalInboundPeerData.size
MUTATE finalNodeData.totalOutboundPeerCount =
  finalOutboundPeerData.size
MUTATE finalNodeData.p75SCPFirstToSelfLatencyMs =
  collectingNodeData histogram p75
MUTATE finalNodeData.p75SCPSelfToOtherLatencyMs =
  collectingNodeData histogram p75
MUTATE finalNodeData.lostSyncCount =
  currentLostSyncCount - initialLostSyncCount

if initialState was ACQUIRING_CONSENSUS
   or CATCHING_UP:
  "Node was out-of-sync at the start of the survey"
  MUTATE finalNodeData.lostSyncCount += 1

MUTATE finalNodeData.isValidator = config.NODE_IS_VALIDATOR
MUTATE finalNodeData.maxInboundPeerCount =
  config.MAX_ADDITIONAL_PEER_CONNECTIONS
MUTATE finalNodeData.maxOutboundPeerCount =
  config.TARGET_PEER_CONNECTIONS

clear collectingNodeData
```

### finalizePeerData

```
for each (id, peer) in peers:
  lookup id in collectingPeerData
  if found:
    create finalData entry
    MUTATE finalStats.id = id
    MUTATE finalStats.versionStr = peer.remoteVersion
    MUTATE finalStats.messagesRead =
      current.messageRead - initial.messageRead
    MUTATE finalStats.messagesWritten =
      current.messageWrite - initial.messageWrite
    MUTATE finalStats.bytesRead =
      current.byteRead - initial.byteRead
    MUTATE finalStats.bytesWritten =
      current.byteWrite - initial.byteWrite
    MUTATE finalStats.secondsConnected =
      (now - peer.connectedTime) in seconds
    MUTATE finalStats.uniqueFloodBytesRecv =
      current - initial (unique flood bytes)
    MUTATE finalStats.duplicateFloodBytesRecv =
      current - initial (duplicate flood bytes)
    MUTATE finalStats.uniqueFetchBytesRecv =
      current - initial (unique fetch bytes)
    MUTATE finalStats.duplicateFetchBytesRecv =
      current - initial (duplicate fetch bytes)
    MUTATE finalStats.uniqueFloodMessageRecv =
      current - initial (unique flood messages)
    MUTATE finalStats.duplicateFloodMessageRecv =
      current - initial (duplicate flood messages)
    MUTATE finalStats.uniqueFetchMessageRecv =
      current - initial (unique fetch messages)
    MUTATE finalStats.duplicateFetchMessageRecv =
      current - initial (duplicate fetch messages)
    MUTATE finalData.averageLatencyMs =
      median of collectingData latency histogram
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~530   | ~200       |
| Functions     | 18     | 18         |
