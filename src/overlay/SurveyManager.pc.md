## Pseudocode: stellar-core/src/overlay/SurveyManager.cpp

Network survey system that allows a designated surveyor node to collect
topology and performance data from other nodes in the overlay. Uses
curve25519 encryption for response confidentiality and signature
verification for authenticity. Operates in two phases: collecting
(all nodes gather data) and reporting (surveyor requests/receives
results).

CONST SURVEY_THROTTLE_TIMEOUT_MULT = 3
CONST NUM_LEDGERS_BEFORE_IGNORE = 6  // ~30 seconds
CONST MAX_REQUEST_LIMIT_PER_LEDGER = 10

### Helper: peerStatsToJson

```
fn peerStatsToJson(peer):
    build JSON with:
      nodeId, version, messagesRead, messagesWritten,
      bytesRead, bytesWritten, secondsConnected,
      uniqueFloodBytesRecv, duplicateFloodBytesRecv,
      uniqueFetchBytesRecv, duplicateFetchBytesRecv,
      uniqueFloodMessageRecv, duplicateFloodMessageRecv,
      uniqueFetchMessageRecv, duplicateFetchMessageRecv
    -> json
```

### Helper: recordTimeSlicedLinkResults

```
fn recordTimeSlicedLinkResults(jsonResultList, peerList):
    for each peer in peerList:
        info = peerStatsToJson(peer.peerStats)
        info["averageLatencyMs"] = peer.averageLatencyMs
        append info to jsonResultList
```

### Helper: populatePeerResults

```
fn populatePeerResults(results, node,
                       inboundPeers, outboundPeers):
    "Fill in node data"
    results["addedAuthenticatedPeers"] =
        node.addedAuthenticatedPeers
    results["droppedAuthenticatedPeers"] =
        node.droppedAuthenticatedPeers
    results["numTotalInboundPeers"] =
        node.totalInboundPeerCount
    results["numTotalOutboundPeers"] =
        node.totalOutboundPeerCount
    results["p75SCPFirstToSelfLatencyMs"] =
        node.p75SCPFirstToSelfLatencyMs
    results["p75SCPSelfToOtherLatencyMs"] =
        node.p75SCPSelfToOtherLatencyMs
    results["lostSyncCount"] = node.lostSyncCount
    results["isValidator"] = node.isValidator
    results["maxInboundPeerCount"] =
        node.maxInboundPeerCount
    results["maxOutboundPeerCount"] =
        node.maxOutboundPeerCount

    "Fill in link data"
    recordTimeSlicedLinkResults(
        results["inboundPeers"], inboundPeers)
    recordTimeSlicedLinkResults(
        results["outboundPeers"], outboundPeers)
```

### Helper: getSurveyThrottleTimeoutMs

"We just need a rough estimate of the close time,
so use the default starting values here instead of
checking the actual network config."

```
fn getSurveyThrottleTimeoutMs(app):
    estimatedCloseTime =
        TARGET_LEDGER_CLOSE_TIME_BEFORE_PROTOCOL_23_MS

    if config has expectedLedgerCloseTimeOverride:
        estimatedCloseTime = override value

    -> estimatedCloseTime * SURVEY_THROTTLE_TIMEOUT_MULT
```

### SurveyManager (constructor)

```
fn SurveyManager(app):
    mSurveyThrottleTimer = new VirtualTimer
    mMessageLimiter = new MessageLimiter(
        app, NUM_LEDGERS_BEFORE_IGNORE,
        MAX_REQUEST_LIMIT_PER_LEDGER)
    SURVEY_THROTTLE_TIMEOUT_MS =
        getSurveyThrottleTimeoutMs(app)
    mSurveyDataManager = new SurveyDataManager(
        clock_fn, scp_lost_sync_meter, config)
```

### startSurveyReporting

```
fn startSurveyReporting():
    GUARD mRunningSurveyReportingPhase  -> false
    mRunningSurveyReportingPhase = true

    "results are only cleared when we start the
     NEXT survey so we can query the results after
     the survey closes"
    mResults.clear()

    "Add surveying node's data to results"
    node = surveyDataManager.getFinalNodeData()
    if node.has_value:
        results = mResults["topology"][self_key]
        populatePeerResults(results, node,
            getFinalInboundPeerData(),
            getFinalOutboundPeerData())
    else:
        error "surveying node didn't have finalized data"

    mBadResponseNodes.clear()

    "queued peers are only cleared when we start
     the NEXT survey so we know which peers were
     in our backlog before we stopped"
    mPeersToSurvey.clear()
    mPeersToSurveyQueue = empty queue

    mCurve25519SecretKey = curve25519RandomSecret()
    mCurve25519PublicKey =
        curve25519DerivePublic(mCurve25519SecretKey)

    "starts timer"
    topOffRequests()
    -> true
```

### stopSurveyReporting

```
fn stopSurveyReporting():
    GUARD !mRunningSurveyReportingPhase  -> (return)

    mRunningSurveyReportingPhase = false
    mSurveyThrottleTimer.cancel()
    clearCurve25519Keys(publicKey, secretKey)
    log "SurveyResults" as JSON
```

### broadcastStartSurveyCollecting

```
fn broadcastStartSurveyCollecting(nonce):
    GUARD surveyDataManager.surveyIsActive()  -> false

    build TIME_SLICED_SURVEY_START_COLLECTING msg:
        surveyorID = self public key
        nonce = nonce
        ledgerNum = tracking consensus ledger index
    sign startCollecting with NODE_SEED

    relayStartSurveyCollecting(msg, peer=null)
    -> true
```

### relayStartSurveyCollecting

```
fn relayStartSurveyCollecting(msg, peer):
    ASSERT: msg.type == TIME_SLICED_SURVEY_START_COLLECTING

    surveyorIsSelf =
        (startCollecting.surveyorID == self key)

    if !surveyorIsSelf:
        ASSERT: peer != null
        GUARD !surveyorPermitted(surveyorID)  -> (return)

    onSuccessValidation = fn():
        -> dropPeerIfSigInvalid(surveyorID,
            signature, body, peer)

    GUARD !messageLimiter
        .validateStartSurveyCollecting(
            startCollecting, surveyDataManager,
            onSuccessValidation)          -> (return)

    GUARD !surveyDataManager.startSurveyCollecting(
        startCollecting, inboundPeers,
        outboundPeers, appState)          -> (return)

    if peer != null:
        overlayManager.recvFloodedMsg(msg, peer)

    broadcast(msg)
```

**Calls**: `surveyorPermitted`, `dropPeerIfSigInvalid`, `SurveyDataManager::startSurveyCollecting`, `broadcast`

### broadcastStopSurveyCollecting

```
fn broadcastStopSurveyCollecting():
    maybeNonce = surveyDataManager.getNonce()
    GUARD !maybeNonce.has_value  -> false

    build TIME_SLICED_SURVEY_STOP_COLLECTING msg:
        surveyorID = self public key
        nonce = maybeNonce
        ledgerNum = tracking consensus ledger index
    sign stopCollecting with NODE_SEED

    relayStopSurveyCollecting(msg, peer=null)
    -> true
```

### relayStopSurveyCollecting

```
fn relayStopSurveyCollecting(msg, peer):
    ASSERT: msg.type == TIME_SLICED_SURVEY_STOP_COLLECTING

    surveyorIsSelf =
        (stopCollecting.surveyorID == self key)

    if !surveyorIsSelf:
        ASSERT: peer != null
        GUARD !surveyorPermitted(surveyorID)  -> (return)

    onSuccessValidation = fn():
        -> dropPeerIfSigInvalid(surveyorID,
            signature, body, peer)

    GUARD !messageLimiter
        .validateStopSurveyCollecting(
            stopCollecting,
            onSuccessValidation)          -> (return)

    GUARD !surveyDataManager.stopSurveyCollecting(
        stopCollecting, inboundPeers,
        outboundPeers, config)            -> (return)

    if peer != null:
        overlayManager.recvFloodedMsg(msg, peer)

    broadcast(msg)
```

**Calls**: `surveyorPermitted`, `dropPeerIfSigInvalid`, `SurveyDataManager::stopSurveyCollecting`, `broadcast`

### addNodeToRunningSurveyBacklog

```
fn addNodeToRunningSurveyBacklog(nodeToSurvey,
                                 inboundPeersIndex,
                                 outboundPeersIndex):
    GUARD !mRunningSurveyReportingPhase  -> (return)

    addPeerToBacklog(nodeToSurvey)
    mInboundPeerIndices[nodeToSurvey] =
        inboundPeersIndex
    mOutboundPeerIndices[nodeToSurvey] =
        outboundPeersIndex
```

**Calls**: `addPeerToBacklog`

### validateTimeSlicedSurveyResponse

```
fn validateTimeSlicedSurveyResponse(signedResponse,
                                     peer):
    response = signedResponse.response.response

    onSuccessValidation = fn():
        "Check nonce"
        GUARD !surveyDataManager.nonceIsReporting(
            signedResponse.response.nonce)  -> false
        "Check signature"
        -> dropPeerIfSigInvalid(
            response.surveyedPeerID,
            signedResponse.responseSignature,
            body, peer)

    if messageLimiter.recordAndValidateResponse(
        response, onSuccessValidation):
        -> response
    else:
        -> null
```

**Calls**: `SurveyDataManager::nonceIsReporting`, `dropPeerIfSigInvalid`, `SurveyMessageLimiter::recordAndValidateResponse`

### relayOrProcessResponse

```
fn relayOrProcessResponse(msg, peer):
    ASSERT: msg.type == TIME_SLICED_SURVEY_RESPONSE

    maybeResponse =
        validateTimeSlicedSurveyResponse(
            signedResponse, peer)
    GUARD !maybeResponse.has_value  -> (return)

    "mMessageLimiter filters out duplicates, so here
     we are guaranteed to record the message for the
     first time"
    overlayManager.recvFloodedMsg(msg, peer)

    if response.surveyorPeerID == self key:
        "only process if survey is still running
         and we haven't seen the response"
        if mRunningSurveyReportingPhase:
            try:
                decrypted = curve25519Decrypt(
                    secretKey, publicKey,
                    response.encryptedBody)
                body = xdr_from_opaque(decrypted)
                processTimeSlicedTopologyResponse(
                    response.surveyedPeerID, body)
            catch:
                mBadResponseNodes.add(
                    response.surveyedPeerID)
    else:
        "messageLimiter guarantees we only flood the
         response if we've seen the request"
        broadcast(msg)
```

**Calls**: `validateTimeSlicedSurveyResponse`, `curve25519Decrypt`, `processTimeSlicedTopologyResponse`, `broadcast`

### relayOrProcessRequest

```
fn relayOrProcessRequest(msg, peer):
    ASSERT: msg.type == TIME_SLICED_SURVEY_REQUEST

    surveyorIsSelf =
        (request.surveyorPeerID == self key)

    if !surveyorIsSelf:
        ASSERT: peer != null
        GUARD !surveyorPermitted(
            request.surveyorPeerID)       -> (return)

    onSuccessValidation = fn():
        "check nonce"
        res = surveyDataManager.nonceIsReporting(
            signedRequest.request.nonce)
        if res:
            "Check signature"
            res = dropPeerIfSigInvalid(
                request.surveyorPeerID,
                signedRequest.requestSignature,
                body, peer)
        if !res and surveyorIsSelf:
            error "Unexpected invalid survey request"
        -> res

    GUARD !messageLimiter.addAndValidateRequest(
        request, onSuccessValidation)     -> (return)

    if peer != null:
        overlayManager.recvFloodedMsg(msg, peer)

    if request.surveyedPeerID == self key:
        processTimeSlicedTopologyRequest(
            signedRequest.request)
    else:
        broadcast(msg)
```

**Calls**: `surveyorPermitted`, `dropPeerIfSigInvalid`, `SurveyMessageLimiter::addAndValidateRequest`, `processTimeSlicedTopologyRequest`, `broadcast`

### populateSurveyRequestMessage

```
fn populateSurveyRequestMessage(nodeToSurvey,
                                 type, request):
    request.ledgerNum =
        tracking consensus ledger index
    request.surveyorPeerID = self public key
    request.surveyedPeerID = nodeToSurvey
    request.encryptionKey = mCurve25519PublicKey
    request.commandType = type
```

### createTimeSlicedSurveyRequest

```
fn createTimeSlicedSurveyRequest(nodeToSurvey):
    build TIME_SLICED_SURVEY_REQUEST msg
    populateSurveyRequestMessage(nodeToSurvey,
        TIME_SLICED_SURVEY_TOPOLOGY, innerRequest)

    maybeNonce = surveyDataManager.getNonce()
    GUARD !maybeNonce.has_value  -> null
        "Reporting phase has ended. Drop the request."

    outerRequest.nonce = maybeNonce
    outerRequest.inboundPeersIndex =
        mInboundPeerIndices[nodeToSurvey]
    outerRequest.outboundPeersIndex =
        mOutboundPeerIndices[nodeToSurvey]

    sign outerRequest with NODE_SEED
    -> msg
```

**Calls**: `populateSurveyRequestMessage`, `SurveyDataManager::getNonce`

### sendTopologyRequest

```
fn sendTopologyRequest(nodeToSurvey):
    GUARD !mRunningSurveyReportingPhase  -> (return)

    newMsg = createTimeSlicedSurveyRequest(
        nodeToSurvey)

    if newMsg.has_value:
        "Record the request in message limiter
         and broadcast"
        relayOrProcessRequest(newMsg, peer=null)
```

**Calls**: `createTimeSlicedSurveyRequest`, `relayOrProcessRequest`

### processTimeSlicedTopologyResponse

```
fn processTimeSlicedTopologyResponse(surveyedPeerID,
                                      body):
    peerResults =
        mResults["topology"][surveyedPeerID]

    "SURVEY_TOPOLOGY_RESPONSE_V2 is the only type of
     survey response remaining in the XDR union"
    topologyBody = body.topologyResponseBodyV2()
    populatePeerResults(peerResults,
        topologyBody.nodeData,
        topologyBody.inboundPeers,
        topologyBody.outboundPeers)
```

**Calls**: `populatePeerResults`

### populateSurveyResponseMessage

```
fn populateSurveyResponseMessage(request, body,
                                  response):
    response.ledgerNum = request.ledgerNum
    response.surveyorPeerID = request.surveyorPeerID
    response.surveyedPeerID = self public key
    response.commandType = TIME_SLICED_SURVEY_TOPOLOGY

    try:
        response.encryptedBody =
            curve25519Encrypt(request.encryptionKey,
                xdr_to_opaque(body))
    catch:
        -> false

    -> true
```

### processTimeSlicedTopologyRequest

```
fn processTimeSlicedTopologyRequest(request):
    body.type = SURVEY_TOPOLOGY_RESPONSE_V2

    if !surveyDataManager.fillSurveyData(
        request, body.topologyResponseBodyV2()):
        "This shouldn't happen because nonce and
         phase should have already been checked
         prior to calling this function"
        error "unexpected nonce/phase mismatch"
        return

    build TIME_SLICED_SURVEY_RESPONSE msg
    outerResponse.nonce = request.nonce

    if !populateSurveyResponseMessage(
        request.request, body, innerResponse):
        return

    sign outerResponse with NODE_SEED
    broadcast(msg)
```

**Calls**: `SurveyDataManager::fillSurveyData`, `populateSurveyResponseMessage`, `broadcast`

### broadcast

```
fn broadcast(msg):
    overlayManager.broadcastMessage(msg)
```

### clearOldLedgers

```
fn clearOldLedgers(lastClosedLedgerSeq):
    messageLimiter.clearOldLedgers(
        lastClosedLedgerSeq)
```

### getJsonResults

```
fn getJsonResults():
    mResults["surveyInProgress"] =
        mRunningSurveyReportingPhase

    jsonBacklog = mResults["backlog"]
    jsonBacklog.clear()
    for each peer in mPeersToSurvey:
        jsonBacklog.append(peer as strKey)

    badResponseNodes = mResults["badResponseNodes"]
    badResponseNodes.clear()
    for each peer in mBadResponseNodes:
        badResponseNodes.append(peer as strKey)

    -> mResults
```

### getMsgSummary

```
fn getMsgSummary(msg):
    switch msg.type:
        TIME_SLICED_SURVEY_REQUEST:
            summary = "TIME_SLICED_SURVEY_REQUEST:"
            commandType = request.commandType
        TIME_SLICED_SURVEY_RESPONSE:
            summary = "TIME_SLICED_SURVEY_RESPONSE:"
            commandType = response.commandType
        TIME_SLICED_SURVEY_START_COLLECTING:
            -> "TIME_SLICED_SURVEY_START_COLLECTING"
        TIME_SLICED_SURVEY_STOP_COLLECTING:
            -> "TIME_SLICED_SURVEY_STOP_COLLECTING"
        default:
            error "invalid call"

    -> summary + commandTypeName(commandType)
```

### topOffRequests

```
fn topOffRequests():
    if surveyIsFinishedReporting():
        stopSurveyReporting()
        return

    "we only send up to MAX_REQUEST_LIMIT_PER_LEDGER
     requests and wait between topoffs to reduce the
     chance of exceeding the rate limit on any node
     relaying requests on the network"

    requestsSentInSchedule = 0
    while mRunningSurveyReportingPhase
        and requestsSentInSchedule <
            MAX_REQUEST_LIMIT_PER_LEDGER
        and mPeersToSurvey is not empty:

        if mPeersToSurveyQueue is empty:
            error "queue empty but set is not"
            mPeersToSurvey.clear()
            stopSurveyReporting()
            return

        key = mPeersToSurveyQueue.front()
        mPeersToSurvey.erase(key)
        mPeersToSurveyQueue.pop()

        sendTopologyRequest(key)
        requestsSentInSchedule += 1

    "schedule next top off"
    schedule topOffRequests() after
        SURVEY_THROTTLE_TIMEOUT_MS
```

**Calls**: `surveyIsFinishedReporting`, `stopSurveyReporting`, `sendTopologyRequest`

### addPeerToBacklog

```
fn addPeerToBacklog(nodeToSurvey):
    "filter conditions:
     1. already queued
     2. node would survey itself"
    GUARD (nodeToSurvey in mPeersToSurvey)
        or (nodeToSurvey == self key)     -> (return)

    mBadResponseNodes.erase(nodeToSurvey)

    "we clear the results because it's possible to
     send and receive multiple requests and responses
     for a surveyor-surveyed node pair. We expect
     the user to save any previous results before
     sending the duplicate requests"
    mResults["topology"][nodeToSurvey].clear()

    mPeersToSurvey.add(nodeToSurvey)
    mPeersToSurveyQueue.push(nodeToSurvey)
```

### dropPeerIfSigInvalid

```
fn dropPeerIfSigInvalid(key, signature, bin, peer):
    success = verifySig(key, signature, bin)

    if !success and peer != null:
        "we drop the connection to keep a bad peer
         from pegging the CPU with signature
         verification"
        peer.sendErrorAndDrop(ERR_MISC,
            "Survey has invalid signature")

    -> success
```

### commandTypeName

```
fn commandTypeName(type):
    res = xdr enum_name(type)
    if res == null:
        -> "UNKNOWN_SURVEY_MESSAGE_COMMAND_TYPE"
    -> res
```

### surveyorPermitted

```
fn surveyorPermitted(surveyorID):
    surveyorKeys = config.SURVEYOR_KEYS

    if surveyorKeys is empty:
        quorumMap =
            herder.getCurrentlyTrackedQuorum()
        -> surveyorID in quorumMap

    -> surveyorID in surveyorKeys
```

### modifyNodeData

```
fn modifyNodeData(f):
    surveyDataManager.modifyNodeData(f)
```

### modifyPeerData

```
fn modifyPeerData(peer, f):
    surveyDataManager.modifyPeerData(peer, f)
```

### recordDroppedPeer

```
fn recordDroppedPeer(peer):
    surveyDataManager.recordDroppedPeer(peer)
```

### updateSurveyPhase

```
fn updateSurveyPhase(inboundPeers, outboundPeers,
                      config):
    surveyDataManager.updateSurveyPhase(
        inboundPeers, outboundPeers, config)
```

### surveyIsFinishedReporting

```
fn surveyIsFinishedReporting():
    if !mRunningSurveyReportingPhase:
        -> true

    "Survey is finished when reporting phase ends"
    maybeNonce = surveyDataManager.getNonce()
    if !maybeNonce.has_value:
        -> true

    -> !surveyDataManager
        .nonceIsReporting(maybeNonce)
```

**Calls**: `SurveyDataManager::getNonce`, `SurveyDataManager::nonceIsReporting`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~860   | ~420       |
| Functions     | 27     | 27         |
