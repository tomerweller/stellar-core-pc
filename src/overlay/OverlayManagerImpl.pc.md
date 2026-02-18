## Pseudocode: stellar-core/src/overlay/OverlayManagerImpl.cpp

Manages the overlay network: peer connections (inbound/outbound),
peer lifecycle (pending -> authenticated -> dropped), DNS resolution,
periodic tick for connection management, flood message routing, flow
control, transaction reception, and survey coordination.

CONST PEER_IP_RESOLVE_DELAY = 600 seconds
CONST PEER_IP_RESOLVE_RETRY_DELAY = 10 seconds
CONST OUT_OF_SYNC_RECONNECT_DELAY = 60 seconds
CONST INITIAL_PEER_FLOOD_READING_CAPACITY_BYTES = 300000
CONST INITIAL_FLOW_CONTROL_SEND_MORE_BATCH_SIZE_BYTES = 100000

### canAcceptOutboundPeer

```
fn canAcceptOutboundPeer(address):
    GUARD availableOutboundPendingSlots() <= 0
        -> false
    GUARD mShuttingDown
        -> false
    -> true
```

### PeersList (constructor)

```
fn PeersList(overlayManager, metrics,
             directionString, cancelledName,
             maxAuthenticatedCount, surveyManager):
    init connection attempt/establish/drop/cancel
        meters for directionString
    mMaxAuthenticatedCount = maxAuthenticatedCount
    mSurveyManager = surveyManager
```

### PeersList::byAddress

```
fn byAddress(address):
    search mPending for peer with matching address
    if found: -> peer

    search mAuthenticated for peer with matching addr
    if found: -> peer

    -> null
```

### PeersList::removePeer

```
fn removePeer(peer):
    peer.assertShuttingDown()

    search mPending for peer
    if found in pending:
        "Prolong the lifetime of dropped peer for a
         bit until background thread is done
         processing it"
        move to mDropped
        erase from mPending
        mark connection dropped
        return

    search mAuthenticated for peer by peerID
    if found in authenticated:
        move to mDropped
        erase from mAuthenticated
        mark connection dropped
        surveyManager.recordDroppedPeer(peer)
        return

    warn "Dropping unlisted peer"
```

**Calls**: `SurveyManager::recordDroppedPeer`

### PeersList::moveToAuthenticated

```
fn moveToAuthenticated(peer):
    ASSERT: threadIsMain()

    find peer in mPending
    GUARD peer not in mPending
        -> false (mark cancelled)

    GUARD peer already in mAuthenticated
        -> false (mark cancelled)

    erase from mPending
    mAuthenticated[peer.peerID] = peer

    surveyManager.modifyNodeData(fn(nodeData):
        nodeData.mAddedAuthenticatedPeers += 1)

    -> true
```

**Calls**: `SurveyManager::modifyNodeData`

### PeersList::acceptAuthenticatedPeer

```
fn acceptAuthenticatedPeer(peer):
    ASSERT: threadIsMain()

    if overlayManager.isPreferred(peer):
        if mAuthenticated.size < maxAuthenticatedCount:
            -> moveToAuthenticated(peer)

        "Evict non-preferred peer for preferred peer"
        for each victim in mAuthenticated:
            if !overlayManager.isPreferred(victim):
                victim.sendErrorAndDrop(
                    ERR_LOAD,
                    "preferred peer selected instead")
                -> moveToAuthenticated(peer)

    if !config.PREFERRED_PEERS_ONLY
        and mAuthenticated.size < maxAuthenticatedCount:
        -> moveToAuthenticated(peer)

    mark cancelled
    -> false
```

**Calls**: `moveToAuthenticated`, `isPreferred`

### PeersList::shutdown

```
fn shutdown():
    for each p in mPending:
        p.sendErrorAndDrop(ERR_MISC, "shutdown")
    for each p in mAuthenticated:
        p.sendErrorAndDrop(ERR_MISC, "shutdown")
    for each p in mDropped:
        p.assertShuttingDown()
```

### OverlayManager::create

```
fn create(app):
    -> new OverlayManagerImpl(app)
```

### OverlayManagerImpl (constructor)

```
fn OverlayManagerImpl(app):
    mLiveInboundPeersCounter = shared_ptr(0)
    mPeerManager = new PeerManager(app)
    mDoor = new Door(app)
    mAuth = new PeerAuth(app)
    mShuttingDown = false
    mMessageCache = LRUCache(0xffff)
    mFloodGate = new FloodGate(app)
    mTxDemandsManager = new TxDemandsManager(app)
    mSurveyManager = new SurveyManager(app)
    mInboundPeers = PeersList("inbound",
        MAX_ADDITIONAL_PEER_CONNECTIONS)
    mOutboundPeers = PeersList("outbound",
        TARGET_PEER_CONNECTIONS)
    mResolvingPeersWithBackoff = true
    mResolvingPeersRetryCount = 0
    mScheduledMessages = LRUCache(100000)

    init peer sources for INBOUND, OUTBOUND,
        PREFERRED types
```

### start

```
fn start():
    mDoor.start()
    schedule after 2 seconds (if !RUN_STANDALONE):
        storeConfigPeers()
        purgeDeadPeers()
        triggerPeerResolution()
        tick()

    "Start demand logic"
    mTxDemandsManager.start()
```

**Calls**: `storeConfigPeers`, `purgeDeadPeers`, `triggerPeerResolution`, `tick`, `TxDemandsManager::start`

### getFlowControlBytesTotal

```
fn getFlowControlBytesTotal():
    ASSERT: threadIsMain()
    maxTxSize = herder.getMaxTxSize()
    ASSERT: maxTxSize > 0

    "If flow control parameters weren't provided in
     the config file, calculate them automatically"
    if config.PEER_FLOOD_READING_CAPACITY_BYTES == 0
        and config.FLOW_CONTROL_SEND_MORE_BATCH == 0:
        if INITIAL_CAPACITY - INITIAL_BATCH < maxTxSize:
            -> maxTxSize + INITIAL_BATCH
        -> INITIAL_PEER_FLOOD_READING_CAPACITY_BYTES

    "If flow control parameters were provided"
    -> config.PEER_FLOOD_READING_CAPACITY_BYTES
```

### getFlowControlBytesBatch

```
fn getFlowControlBytesBatch(config):
    if config.PEER_FLOOD_READING_CAPACITY_BYTES == 0
        and config.FLOW_CONTROL_SEND_MORE_BATCH == 0:
        -> INITIAL_FLOW_CONTROL_SEND_MORE_BATCH_SIZE

    -> config.FLOW_CONTROL_SEND_MORE_BATCH_SIZE_BYTES
```

### connectTo (address)

```
fn connectTo(address):
    connectToImpl(address, forceoutbound=false)
```

### connectToImpl

```
fn connectToImpl(address, forceoutbound):
    ASSERT: threadIsMain()

    currentConnection = getConnectedPeer(address)

    if !currentConnection
        or (forceoutbound and currentConnection
            is REMOTE_CALLED_US):
        GUARD !canAcceptOutboundPeer(address)  -> false
        peerManager.update(address,
            BackOffUpdate.INCREASE)
        -> addOutboundConnection(
            TCPPeer.initiate(app, address))
    else:
        error "already connected to node"
        -> false
```

**Calls**: `getConnectedPeer`, `canAcceptOutboundPeer`, `PeerManager::update`, `addOutboundConnection`, `TCPPeer::initiate`

### getPeersList

```
fn getPeersList(peer):
    switch peer.getRole():
        WE_CALLED_REMOTE:  -> mOutboundPeers
        REMOTE_CALLED_US:  -> mInboundPeers
        default: error "Unknown peer role"
```

### storePeerList

```
fn storePeerList(addresses, setPreferred, startup):
    type = PREFERRED if setPreferred else OUTBOUND
    if setPreferred:
        mConfigurationPreferredPeers.clear()

    for each peer in addresses:
        if setPreferred:
            mConfigurationPreferredPeers.add(peer)

        if startup:
            peerManager.update(peer, type,
                preferredTypeKnown=false,
                BackOffUpdate.HARD_RESET)
        else:
            "If address is present in the DB, update
             will ensure type is correctly updated.
             Note that this won't downgrade preferred
             peers back to outbound."
            peerManager.update(peer, type,
                preferredTypeKnown=false)
```

### storeConfigPeers

```
fn storeConfigPeers():
    "Synchronously resolve and store peers from config"
    storePeerList(
        resolvePeers(config.KNOWN_PEERS).first,
        preferred=false, startup=true)
    storePeerList(
        resolvePeers(config.PREFERRED_PEERS).first,
        preferred=true, startup=true)
```

**Calls**: `resolvePeers`, `storePeerList`

### purgeDeadPeers

```
fn purgeDeadPeers():
    peerManager.removePeersWithManyFailures(
        REALLY_DEAD_NUM_FAILURES_CUTOFF)
```

### triggerPeerResolution

```
fn triggerPeerResolution():
    ASSERT: !mResolvedPeers.valid()

    "Trigger DNS resolution on the background thread"
    task = fn():
        if !mShuttingDown:
            known = resolvePeers(config.KNOWN_PEERS)
            preferred = resolvePeers(
                config.PREFERRED_PEERS)
            -> ResolvedPeers{known, preferred,
                known.errors or preferred.errors}
        -> empty ResolvedPeers

    mResolvedPeers = task.get_future()
    post task to background thread
```

**Calls**: `resolvePeers`

### resolvePeers

```
fn resolvePeers(peers):
    addresses = []
    errors = false
    for each peer in peers:
        try:
            addresses.append(
                PeerBareAddress.resolve(peer, app))
        catch:
            errors = true
            error "Unable to resolve peer"
    -> (addresses, errors)
```

### getPeersToConnectTo

```
fn getPeersToConnectTo(maxNum, peerType):
    ASSERT: maxNum >= 0
    if maxNum == 0: -> []

    keep = fn(address):
        peer = getConnectedPeer(address)
        promote = peer exists
            and peerType == INBOUND
            and peer.role == REMOTE_CALLED_US
        -> !peer or promote

    "don't connect to too many peers at once"
    -> peerSources[peerType].getRandomPeers(
        min(maxNum, 50), keep)
```

### connectTo (maxNum, peerType)

```
fn connectTo(maxNum, peerType):
    -> connectTo(
        getPeersToConnectTo(maxNum, peerType),
        forceoutbound = (peerType == INBOUND))
```

### connectTo (peers, forceoutbound)

```
fn connectTo(peers, forceoutbound):
    count = 0
    for each address in peers:
        if connectToImpl(address, forceoutbound):
            count += 1
    -> count
```

### updateTimerAndMaybeDropRandomPeer

"If we haven't heard from the network for a while,
try randomly disconnecting a peer in hopes of
picking a better one."

```
fn updateTimerAndMaybeDropRandomPeer(shouldDrop):
    now = clock.now()

    if !herder.isTracking():
        if mLastOutOfSyncReconnect exists:
            if (now - mLastOutOfSyncReconnect >
                OUT_OF_SYNC_RECONNECT_DELAY)
                and shouldDrop:
                allPeers = getOutboundAuthenticatedPeers()
                nonPreferred = filter out preferred peers
                if nonPreferred is not empty:
                    randomPeer = rand_element(nonPreferred)
                    randomPeer.sendErrorAndDrop(
                        ERR_LOAD,
                        "random disconnect: out of sync")
                "Reset the timer to throttle dropping"
                mLastOutOfSyncReconnect = now
            else:
                "Still waiting for timeout"
                return
        else:
            "Start a timer after going out of sync.
             Note that we still want to wait for
             OUT_OF_SYNC_RECONNECT_DELAY for Herder
             recovery logic to trigger."
            mLastOutOfSyncReconnect = now
    else:
        "Reset timer when in-sync"
        mLastOutOfSyncReconnect = null
```

### tick

"called every PEER_AUTHENTICATION_TIMEOUT + 1 = 3 seconds"

```
fn tick():
    defer:
        reschedule tick() after
            (PEER_AUTHENTICATION_TIMEOUT + 1) seconds

    "Cleanup unreferenced peers"
    for each peerList in [mInboundPeers, mOutboundPeers]:
        for each p in peerList.mDropped:
            p.assertShuttingDown()
            if p.use_count == 1:
                erase p from mDropped

    "Process resolved peers if ready"
    if futureIsReady(mResolvedPeers):
        res = mResolvedPeers.get()
        storePeerList(res.known, preferred=false)
        storePeerList(res.preferred, preferred=true)
        retryDelay = PEER_IP_RESOLVE_DELAY

        if mResolvingPeersWithBackoff:
            if !res.errors:
                "no errors -> disable retries"
                mResolvingPeersWithBackoff = false
            else:
                mResolvingPeersRetryCount += 1
                newDelay = retryCount *
                    PEER_IP_RESOLVE_RETRY_DELAY
                if newDelay > PEER_IP_RESOLVE_DELAY:
                    mResolvingPeersWithBackoff = false
                else:
                    retryDelay = newDelay

        schedule triggerPeerResolution()
            after retryDelay

    "Check and update the overlay survey state"
    surveyManager.updateSurveyPhase(
        inboundPeers, outboundPeers, config)

    availablePending = availableOutboundPendingSlots()
    GUARD availablePending == 0  -> (return)

    availableAuth =
        availableOutboundAuthenticatedSlots()

    "First, connect to preferred peers"
    preferredToConnect =
        availableAuth + nonPreferredAuthenticatedCount()
    preferredToConnect =
        min(availablePending, preferredToConnect)
    pendingUsedByPreferred =
        connectTo(preferredToConnect, PREFERRED)
    ASSERT: pendingUsedByPreferred <= availablePending
    availablePending -= pendingUsedByPreferred

    "Only trigger reconnecting if no outbound slots
     available and we didn't establish new preferred"
    shouldDrop =
        availableAuth == 0 and availablePending > 0
    updateTimerAndMaybeDropRandomPeer(shouldDrop)

    availableAuth =
        availableOutboundAuthenticatedSlots()

    "Second, connect to more peers if capacity"
    NOTE: "connect even if PREFERRED_PEER_ONLY is set,
      to support key-based preferred peers mode"
    if availablePending > 0 and availableAuth > 0:
        CONST RESERVED_FOR_PROMOTION = 1
        outboundToConnect =
            if availablePending > RESERVED_FOR_PROMOTION:
                min(availablePending - RESERVED,
                    availableAuth)
            else: availablePending
        pendingUsedByOutbound =
            connectTo(outboundToConnect, OUTBOUND)
        ASSERT: pendingUsedByOutbound <= availablePending
        availablePending -= pendingUsedByOutbound

    "Finally, promote some inbound to outbound"
    if availablePending > 0:
        connectTo(availablePending, INBOUND)
```

**Calls**: `storePeerList`, `triggerPeerResolution`, `SurveyManager::updateSurveyPhase`, `connectTo`, `updateTimerAndMaybeDropRandomPeer`, `availableOutboundPendingSlots`, `availableOutboundAuthenticatedSlots`, `nonPreferredAuthenticatedCount`

### availableOutboundPendingSlots

```
fn availableOutboundPendingSlots():
    if mOutboundPeers.mPending.size <
        config.MAX_OUTBOUND_PENDING_CONNECTIONS:
        -> MAX_OUTBOUND_PENDING - pending.size
    -> 0
```

### availableOutboundAuthenticatedSlots

```
fn availableOutboundAuthenticatedSlots():
    adjustedTarget =
        if inboundAuthenticated.size == 0
            and !SKIP_CONNECTION_ADJUSTMENT_FOR_TESTING:
            MIN_INBOUND_FACTOR
        else:
            config.TARGET_PEER_CONNECTIONS

    if outboundAuthenticated.size < adjustedTarget:
        -> adjustedTarget - outboundAuthenticated.size
    -> 0
```

### nonPreferredAuthenticatedCount

```
fn nonPreferredAuthenticatedCount():
    count = 0
    for each p in mOutboundPeers.mAuthenticated:
        if !isPreferred(p):
            count += 1

    ASSERT: count <= TARGET_PEER_CONNECTIONS
    -> count
```

### getConnectedPeer

```
fn getConnectedPeer(address):
    outbound = mOutboundPeers.byAddress(address)
    -> outbound if found, else
        mInboundPeers.byAddress(address)
```

### clearLedgersBelow

```
fn clearLedgersBelow(ledgerSeq, lclSeq):
    mFloodGate.clearBelow(ledgerSeq)
    surveyManager.clearOldLedgers(lclSeq)
    for each peer in getAuthenticatedPeers():
        peer.clearBelow(ledgerSeq)
```

### updateSizeCounters

```
fn updateSizeCounters():
    set pending peers metric = getPendingPeersCount()
    set authenticated peers metric =
        getAuthenticatedPeersCount()
```

### maybeAddInboundConnection

```
fn maybeAddInboundConnection(peer):
    mInboundPeers.mConnectionsAttempted.mark()

    if peer:
        ASSERT: peer.role == REMOTE_CALLED_US
        haveSpace =
            haveSpaceForConnection(peer.address.IP)

        if mShuttingDown or !haveSpace:
            mark cancelled
            peer.drop("all pending inbound taken")
            mInboundPeers.mDropped.add(peer)
            return

        mark established
        mInboundPeers.mPending.add(peer)
        updateSizeCounters()
    else:
        mark cancelled
```

**Calls**: `haveSpaceForConnection`, `updateSizeCounters`

### isPossiblyPreferred

```
fn isPossiblyPreferred(ip):
    -> any configured preferred peer has matching IP
```

### haveSpaceForConnection

```
fn haveSpaceForConnection(ip):
    totalAuthenticated =
        inboundAuthenticatedPeers.size
    totalTracked = *liveInboundPeersCounter

    totalPendingCount = 0
    if totalTracked > totalAuthenticated:
        totalPendingCount =
            totalTracked - totalAuthenticated

    adjustedInCount =
        max(mInboundPeers.mPending.size,
            totalPendingCount)

    haveSpace = adjustedInCount <
        config.MAX_INBOUND_PENDING_CONNECTIONS

    if !haveSpace
        and adjustedInCount <
            MAX_INBOUND_PENDING + POSSIBLY_PREFERRED_EXTRA:
        "for peers that are possibly preferred, we
         allow extra incoming pending connections"
        haveSpace = isPossiblyPreferred(ip)

    -> haveSpace
```

**Calls**: `isPossiblyPreferred`

### addOutboundConnection

```
fn addOutboundConnection(peer):
    ASSERT: peer.role == WE_CALLED_REMOTE
    mark connection attempted

    if !canAcceptOutboundPeer(peer.address):
        mark cancelled
        peer.drop("all outbound connections taken")
        mOutboundPeers.mDropped.add(peer)
        -> false

    mark established
    mOutboundPeers.mPending.add(peer)
    updateSizeCounters()
    -> true
```

**Calls**: `canAcceptOutboundPeer`, `updateSizeCounters`

### removePeer

```
fn removePeer(peer):
    ASSERT: threadIsMain()
    getPeersList(peer).removePeer(peer)
    peerManager.removePeersWithManyFailures(
        REALLY_DEAD_NUM_FAILURES_CUTOFF,
        peer.address)
    updateSizeCounters()
```

### moveToAuthenticated

```
fn moveToAuthenticated(peer):
    result = getPeersList(peer).moveToAuthenticated(peer)
    updateSizeCounters()
    -> result
```

### acceptAuthenticatedPeer

```
fn acceptAuthenticatedPeer(peer):
    -> getPeersList(peer).acceptAuthenticatedPeer(peer)
```

### getInboundPendingPeers

```
fn getInboundPendingPeers():
    -> mInboundPeers.mPending
```

### getOutboundPendingPeers

```
fn getOutboundPendingPeers():
    -> mOutboundPeers.mPending
```

### getPendingPeers

```
fn getPendingPeers():
    -> mOutboundPeers.mPending +
       mInboundPeers.mPending
```

### getInboundAuthenticatedPeers

```
fn getInboundAuthenticatedPeers():
    -> mInboundPeers.mAuthenticated
```

### getOutboundAuthenticatedPeers

```
fn getOutboundAuthenticatedPeers():
    -> mOutboundPeers.mAuthenticated
```

### getAuthenticatedPeers

```
fn getAuthenticatedPeers():
    -> mOutboundPeers.mAuthenticated merged with
       mInboundPeers.mAuthenticated
```

### getPendingPeersCount

```
fn getPendingPeersCount():
    -> inboundPending.size + outboundPending.size
```

### getAuthenticatedPeersCount

```
fn getAuthenticatedPeersCount():
    -> inboundAuthenticated.size +
       outboundAuthenticated.size
```

### isPreferred

```
fn isPreferred(peer):
    if peer.address in mConfigurationPreferredPeers:
        -> true

    if peer is authenticated:
        if peer.peerID in config.PREFERRED_PEER_KEYS:
            -> true

    -> false
```

### isFloodMessage

```
fn isFloodMessage(msg):
    -> msg.type in [SCP_MESSAGE, TRANSACTION,
        FLOOD_DEMAND, FLOOD_ADVERT]
```

### getRandomAuthenticatedPeers

```
fn getRandomAuthenticatedPeers():
    result = extract peers from
        inbound + outbound authenticated
    shuffle result
    -> result
```

### getRandomInboundAuthenticatedPeers

```
fn getRandomInboundAuthenticatedPeers():
    result = extract peers from
        inbound authenticated
    shuffle result
    -> result
```

### getRandomOutboundAuthenticatedPeers

```
fn getRandomOutboundAuthenticatedPeers():
    result = extract peers from
        outbound authenticated
    shuffle result
    -> result
```

### recvFloodedMsgID

```
fn recvFloodedMsgID(peer, msgID):
    -> mFloodGate.addRecord(peer, msgID)
```

### checkScheduledAndCache

```
fn checkScheduledAndCache(tracker):
    if !tracker.maybeGetHash():
        -> false

    index = tracker.hash
    if index in mScheduledMessages:
        if mScheduledMessages[index].lock():
            -> true  // already scheduled

    mScheduledMessages.put(index, weak_ptr(tracker))
    -> false
```

### recvTransaction

```
fn recvTransaction(transaction, peer, index):
    ASSERT: threadIsMain()
    if transaction:
        "record that this peer sent us this tx"
        recvFloodedMsgID(peer, index)
        txDemandsManager.recordTxPullLatency(
            transaction.fullHash, peer)

        "add it to our current set and validate"
        addResult = herder.recvTransaction(
            transaction, fromOverlay=false)
        pulledRelevantTx = false

        if addResult not PENDING and not DUPLICATE:
            forgetFloodedMsg(index)
        else:
            if addResult != DUPLICATE:
                pulledRelevantTx = true

        mark pulledRelevantTxs or
            pulledIrrelevantTxs meter
```

**Calls**: `recvFloodedMsgID`, `TxDemandsManager::recordTxPullLatency`, `Herder::recvTransaction`, `forgetFloodedMsg`

### forgetFloodedMsg

```
fn forgetFloodedMsg(msgID):
    mFloodGate.forgetRecord(msgID)
```

### recvTxDemand

```
fn recvTxDemand(demand, peer):
    txDemandsManager.recvTxDemand(demand, peer)
```

### broadcastMessage

```
fn broadcastMessage(msg, hash):
    res = mFloodGate.broadcast(msg, hash)
    if res:
        mark messagesBroadcast meter
    -> res
```

### dropAll

```
fn dropAll(db):
    PeerManager.dropAll(db)
```

### getPeersKnows

```
fn getPeersKnows(hash):
    -> mFloodGate.getPeersKnows(hash)
```

### shutdown

```
fn shutdown():
    GUARD mShuttingDown  -> (return)

    mDoor.close()
    mFloodGate.shutdown()
    mInboundPeers.shutdown()
    mOutboundPeers.shutdown()
    mTxDemandsManager.shutdown()

    "Switch overlay to shutting down state _after_
     shutting down peers to allow graceful connection
     drop"
    mShuttingDown = true

    "Stop ticking and resolving peers"
    mTimer.cancel()
    mPeerIPTimer.cancel()
```

### recordMessageMetric

```
fn recordMessageMetric(stellarMsg, peer):
    ASSERT: threadIsMain()

    flood = false
    if isFloodMessage(stellarMsg)
        or msg.type in [SURVEY_START_COLLECTING,
            SURVEY_STOP_COLLECTING,
            SURVEY_REQUEST, SURVEY_RESPONSE]:
        flood = true
    else if msg.type not in [TX_SET,
        GENERALIZED_TX_SET, SCP_QUORUMSET]:
        return

    size = xdr_argpack_size(stellarMsg)
    hash = shortHash(stellarMsg)

    if hash in mMessageCache:
        if flood:
            mark duplicateFloodBytesRecv(size)
            MUTATE peerMetrics
                duplicateFloodBytesRecv += size
            MUTATE peerMetrics
                duplicateFloodMessageRecv += 1
        else:
            mark duplicateFetchBytesRecv(size)
            MUTATE peerMetrics
                duplicateFetchBytesRecv += size
            MUTATE peerMetrics
                duplicateFetchMessageRecv += 1
    else:
        mMessageCache.put(hash, placeholder)
        if flood:
            mark uniqueFloodBytesRecv(size)
            MUTATE peerMetrics
                uniqueFloodBytesRecv += size
            MUTATE peerMetrics
                uniqueFloodMessageRecv += 1
        else:
            mark uniqueFetchBytesRecv(size)
            MUTATE peerMetrics
                uniqueFetchBytesRecv += size
            MUTATE peerMetrics
                uniqueFetchMessageRecv += 1
```

### getOverlayThreadSnapshot

```
fn getOverlayThreadSnapshot():
    ASSERT: thread is OVERLAY type
    if !mOverlayThreadSnapshot:
        mOverlayThreadSnapshot =
            bucketManager.bucketSnapshotManager
                .copySearchableLiveBucketListSnapshot()
    -> mOverlayThreadSnapshot
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1400  | ~560       |
| Functions     | 45     | 45         |
