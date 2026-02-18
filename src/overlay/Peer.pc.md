## Pseudocode: stellar-core/src/overlay/Peer.cpp

Implements the Peer class: the fundamental unit of overlay network
communication. Handles the full peer lifecycle from TCP connection
through authentication handshake, message dispatch, flow control,
ping/latency measurement, transaction pull-mode (adverts/demands),
and graceful shutdown. Each peer operates as a state machine
progressing through connection states.

STATE_MACHINE: Peer
  STATES: [CONNECTING, CONNECTED, GOT_HELLO, GOT_AUTH, CLOSING]
  TRANSITIONS:
    CONNECTING -> CONNECTED: TCP connect succeeds
    CONNECTED -> GOT_HELLO: valid HELLO received
    GOT_HELLO -> GOT_AUTH: valid AUTH received + accepted
    any -> CLOSING: drop() or shutdown

CONST PING_NOT_SENT = time_point::min()
CONST QUERY_RESPONSE_MULTIPLIER = 5
CONST AUTH_ACTION_QUEUE = "AUTH"

### Helper: populateSignatureCache

"Check the signature(s) in tx, adding the result to
the signature cache. Requires background signature
verification is enabled and current thread is overlay."

```
fn populateSignatureCache(app, tx):
    ASSERT: EXPERIMENTAL_BACKGROUND_TX_SIG_VERIFICATION
        and thread is OVERLAY
    snapshot = app.getOverlayThreadSnapshot()
    app.maybeCopySearchableBucketListSnapshot(snapshot)
    ledgerSnapshot = new LedgerSnapshot(snapshot)

    checkTxSignatures = fn(tx):
        hash = tx.getContentsHash()
        signatures = tx.envelope.signatures

        signatureChecker = new SignatureChecker(
            ledgerVersion, hash, signatures)
        signatureChecker.disableCacheMetricsTracking()

        "NOTE: Use getFeeSourceID so that this works
         for both TransactionFrame and
         FeeBumpTransactionFrame"
        sourceAccount = ledgerSnapshot.getAccount(
            tx.getFeeSourceID())
        if !sourceAccount: return

        "Check signatures, which will add the results
         to the signature cache. This is safe because:
         1. The signatures themselves are fixed
         2. The cache only contains results for
            low-level cryptographic checks"
        tx.checkAllTransactionSignatures(
            signatureChecker, sourceAccount,
            ledgerVersion)
        tx.checkOperationSignatures(
            signatureChecker, ledgerSnapshot, null)

    checkTxSignatures(tx)

    "Check signatures on inner tx if there is one"
    tx.withInnerTx(fn(innerTx):
        checkTxSignatures(innerTx))
```

**Calls**: `TransactionFrame::checkAllTransactionSignatures`, `TransactionFrame::checkOperationSignatures`

### Peer (constructor)

```
fn Peer(app, role):
    ASSERT: threadIsMain()
    mFlowControl = new FlowControl(
        appConnector, useBackgroundThread())
    mLastRead = now
    mLastWrite = now
    mRole = role
    mState = CONNECTING if WE_CALLED_REMOTE
             else CONNECTED
    mRemoteOverlayMinVersion = 0
    mRemoteOverlayVersion = 0
    mTxAdverts = new TxAdverts(app)
    mPingSentTime = PING_NOT_SENT
    mLastPing = 24 hours  // default very high value
    mSendNonce = randomBytes(nonce_size)
```

### CapacityTrackedMessage (constructor)

```
fn CapacityTrackedMessage(weakPeer, msg):
    self = weakPeer.lock()
    if !self: error "Invalid peer"

    self.beginMessageProcessing(msg)

    if msg.type in [SCP_MESSAGE, TRANSACTION]:
        mMaybeHash = xdrBlake2(msg)

    if msg.type == TRANSACTION:
        tx = makeTransactionFromWire(networkID,
            msg.transaction())
        "Pre-populate TransactionFrame cache hashes"
        tx.getFullHash()
        tx.getContentsHash()
        mTxsMap[hash] = tx

        if EXPERIMENTAL_BACKGROUND_TX_SIG_VERIFICATION
            and useBackgroundThread:
            populateSignatureCache(appConnector, tx)
```

**Calls**: `Peer::beginMessageProcessing`, `populateSignatureCache`

### CapacityTrackedMessage (destructor)

```
fn ~CapacityTrackedMessage():
    self = weakPeer.lock()
    if self:
        self.endMessageProcessing(msg)
```

### sendHello

```
fn sendHello():
    ASSERT: threadIsMain()
    build HELLO message:
        ledgerVersion = config.LEDGER_PROTOCOL_VERSION
        overlayMinVersion = config.OVERLAY_PROTOCOL_MIN
        overlayVersion = config.OVERLAY_PROTOCOL_VERSION
        versionStr = config.VERSION_STR
        networkID = mNetworkID
        listeningPort = config.PEER_PORT
        peerID = config.NODE_SEED.getPublicKey()
        cert = getAuthCert()
        nonce = mSendNonce
    sendMessage(msg)
```

### beginMessageProcessing

```
fn beginMessageProcessing(msg):
    ASSERT: mFlowControl exists
    success = mFlowControl.beginMessageProcessing(msg)
    if !success:
        drop("unexpected flood message, peer at capacity")
```

### endMessageProcessing

```
fn endMessageProcessing(msg):
    lock mStateMutex
    GUARD shouldAbort()  -> (return)
    ASSERT: mFlowControl exists

    "We may release reading capacity, which gets
     taken by the background thread immediately"
    res = mFlowControl.endMessageProcessing(msg)
    if res.numFloodMessages > 0 or res.numFloodBytes > 0:
        sendSendMore(res.numFloodMessages,
                     res.numFloodBytes)

    "If throttled, schedule read as soon as a
     full batch is processed"
    if mFlowControl.isThrottled()
        and res.numTotalMessages > 0:
        mFlowControl.stopThrottling()
        maybeExecuteInBackground(
            fn(self): self.scheduleRead())
```

**Calls**: `FlowControl::endMessageProcessing`, `sendSendMore`, `FlowControl::stopThrottling`

### getIOTimeout

```
fn getIOTimeout():
    ASSERT: threadIsMain()
    lock mStateMutex
    if isAuthenticated():
        "Normally willing to wait 30s"
        -> config.PEER_TIMEOUT seconds
    else:
        "Much less timing leeway during handshake"
        -> config.PEER_AUTHENTICATION_TIMEOUT seconds
```

### receivedBytes

```
fn receivedBytes(byteCount, gotFullMessage):
    mLastRead = now
    if gotFullMessage:
        mark messageRead meter
        mPeerMetrics.mMessageRead += 1
    mark byteRead meter(byteCount)
    mPeerMetrics.mByteRead += byteCount
```

### startRecurrentTimer

```
fn startRecurrentTimer():
    ASSERT: threadIsMain()
    lock mStateMutex
    CONST RECURRENT_TIMER_PERIOD = 5 seconds

    GUARD shouldAbort()  -> (return)

    pingPeer()

    schedule recurrentTimerExpired()
        after RECURRENT_TIMER_PERIOD
```

**Calls**: `pingPeer`

### initialize

```
fn initialize(address):
    ASSERT: threadIsMain()
    mAddress = address
    startRecurrentTimer()
```

### shutdownAndRemovePeer

```
fn shutdownAndRemovePeer(reason, dropDirection):
    ASSERT: threadIsMain()
    lock mStateMutex

    if state != GOT_AUTH:
        log debug "Dropping peer with state/role/reason"
    else if dropDirection == WE_DROPPED_REMOTE:
        log info "Dropping peer, reason"
    else:
        log info "Peer dropped us, reason"

    "Set peer state to CLOSING to prevent
     any further processing"
    setState(CLOSING)

    "Remove peer from peer lists tracked by
     OverlayManager"
    overlayManager.removePeer(this)
```

### recurrentTimerExpired

```
fn recurrentTimerExpired(error):
    ASSERT: threadIsMain()
    if !error:
        now = clock.now()
        timeout = getIOTimeout()
        stragglerTimeout =
            config.PEER_STRAGGLER_TIMEOUT seconds

        if (now - mLastRead >= timeout)
            and (now - mLastWrite >= timeout):
            mark timeoutIdle
            drop("idle timeout")
        else if mFlowControl and
            noOutboundCapacityTimeout(now,
                PEER_SEND_MODE_IDLE_TIMEOUT):
            drop("idle timeout, no new flood requests")
        else if (now - mEnqueueTimeOfLastWrite
                     >= stragglerTimeout):
            mark timeoutStraggler
            drop("straggling, cannot keep up")
        else:
            startRecurrentTimer()
```

**Calls**: `getIOTimeout`, `FlowControl::noOutboundCapacityTimeout`, `startRecurrentTimer`

### connectHandler

```
fn connectHandler(error):
    lock mStateMutex
    if error:
        drop("unable to connect: " + error.message)
    else:
        connected()
        setState(CONNECTED)
        "Always send HELLO from main thread"
        if useBackgroundThread():
            post sendHello() to main thread
        else:
            sendHello()
```

**Calls**: `sendHello`

### maybeExecuteInBackground

```
fn maybeExecuteInBackground(jobName, f):
    if useBackgroundThread()
        and !on overlay thread:
        ASSERT: threadIsMain()
        post f(self) to overlay thread
    else:
        "Execute directly if background processing
         disabled or already on background thread"
        f(self)
```

### sendDontHave

```
fn sendDontHave(type, itemID):
    ASSERT: threadIsMain()
    build DONT_HAVE msg with type and reqHash
    sendMessage(msg)
```

### sendSCPQuorumSet

```
fn sendSCPQuorumSet(qSet):
    ASSERT: threadIsMain()
    build SCP_QUORUMSET msg with qSet
    sendMessage(msg)
```

### sendGetTxSet

```
fn sendGetTxSet(setID):
    ASSERT: threadIsMain()
    build GET_TX_SET msg with txSetHash
    sendMessage(msg)
```

### sendGetQuorumSet

```
fn sendGetQuorumSet(setID):
    ASSERT: threadIsMain()
    build GET_SCP_QUORUMSET msg with qSetHash
    sendMessage(msg)
```

### sendGetScpState

```
fn sendGetScpState(ledgerSeq):
    ASSERT: threadIsMain()
    build GET_SCP_STATE msg with ledgerSeq
    sendMessage(msg)
```

### sendPeers

```
fn sendPeers():
    ASSERT: threadIsMain()
    maxPeerCount = min(50, peers.max_size)

    "send top peers we know about"
    peers = peerManager.getPeersToSend(
        maxPeerCount, mAddress)
    ASSERT: peers.size <= maxPeerCount

    if peers is not empty:
        build PEERS msg with peer XDR entries
        sendMessage(msg)
```

### sendError

```
fn sendError(error, message):
    ASSERT: threadIsMain()
    build ERROR_MSG with code and message
    sendMessage(msg)
```

### sendErrorAndDrop

```
fn sendErrorAndDrop(error, message):
    ASSERT: threadIsMain()
    sendError(error, message)
    drop(message, WE_DROPPED_REMOTE)
```

### sendSendMore

```
fn sendSendMore(numMessages, numBytes):
    build SEND_MORE_EXTENDED msg with
        numMessages and numBytes
    sendMessage(msg)
```

### sendAuth

```
fn sendAuth():
    ASSERT: threadIsMain()
    build AUTH msg with
        flags = AUTH_MSG_FLAG_FLOW_CONTROL_BYTES
    sendMessage(msg)
```

### msgSummary

```
fn msgSummary(msg):
    switch msg.type:
        ERROR_MSG:        -> "ERROR"
        HELLO:            -> "HELLO"
        AUTH:             -> "AUTH"
        DONT_HAVE:        -> "DONTHAVE type:hash"
        PEERS:            -> "PEERS count"
        GET_TX_SET:       -> "GETTXSET hash"
        TX_SET/GEN_TX_SET:-> "TXSET"
        TRANSACTION:      -> "TRANSACTION"
        GET_SCP_QUORUMSET:-> "GET_SCP_QSET hash"
        SCP_QUORUMSET:    -> "SCP_QSET"
        SCP_MESSAGE:      -> "SCP::TYPE (nodeID)"
        GET_SCP_STATE:    -> "GET_SCP_STATE seq"
        SURVEY_*:         -> SurveyManager.getMsgSummary
        SEND_MORE*:       -> "SENDMORE[_EXTENDED]"
        FLOOD_ADVERT:     -> "FLODADVERT"
        FLOOD_DEMAND:     -> "FLOODDEMAND"
        default:          -> "UNKNOWN"
```

### sendMessage

```
fn sendMessage(msg, log):
    mark send meter for msg.type

    ASSERT: mFlowControl exists
    if isFloodMessage(msg):
        ASSERT: threadIsMain()
        mFlowControl.addMsgAndMaybeTrimQueue(msg)
        maybeExecuteInBackground(fn(self):
            for each m in
                self.mFlowControl.getNextBatchToSend():
                self.sendAuthenticatedMessage(
                    m.mMessage, m.mTimeEmplaced))
    else:
        "Outgoing message is not flow-controlled,
         send it directly"
        sendAuthenticatedMessage(msg)
```

**Calls**: `FlowControl::addMsgAndMaybeTrimQueue`, `FlowControl::getNextBatchToSend`, `sendAuthenticatedMessage`

### sendAuthenticatedMessage

```
fn sendAuthenticatedMessage(msg, timePlaced):
    lock mStateMutex
    GUARD shouldAbort()  -> (return)

    cb = fn(self):
        "Construct authenticated message and place
         in queue _synchronously_. Important because
         we assign auth sequence to each message,
         which must be ordered"
        amsg = mHmac.setAuthenticatedMessageBody(msg)
        xdrBytes = xdr_to_msg(amsg)
        self.sendMessage(xdrBytes, msg)
        if timePlaced:
            self.mFlowControl.updateMsgMetrics(
                msg, timePlaced)

    "If already on background thread (via flow
     control), move msg to queue right away"
    maybeExecuteInBackground(
        "sendAuthenticatedMessage", cb)
```

**Calls**: `maybeExecuteInBackground`, `FlowControl::updateMsgMetrics`

### isConnected

```
fn isConnected(guard):
    -> mState != CONNECTING and mState != CLOSING
```

### isAuthenticated

```
fn isAuthenticated(guard):
    -> mState == GOT_AUTH
```

### shouldAbort

```
fn shouldAbort(guard):
    -> mState == CLOSING
        or overlayShuttingDown()
```

### recvAuthenticatedMessage

```
fn recvAuthenticatedMessage(amsg):
    ASSERT: !threadIsMain or !useBackgroundThread
    lock mStateMutex
    GUARD shouldAbort()  -> false

    if state >= GOT_HELLO
        and msg.type != ERROR_MSG:
        if !mHmac.checkAuthenticatedMessage(
            amsg, errorMsg):
            sendErrorAndDrop(ERR_AUTH, errorMsg)
            -> false

    "Start tracking capacity here, so read
     throttling is applied appropriately"
    msgTracker = new CapacityTrackedMessage(
        self, amsg.v0.message)

    "Categorize message for scheduler queue"
    switch msg.type:
        HELLO, AUTH:         cat = "AUTH"
        PEERS, ERROR_MSG,
        SEND_MORE*:          cat = "CTRL"
        TRANSACTION,
        FLOOD_ADVERT,
        FLOOD_DEMAND:        cat = "TX" (droppable)
        GET_TX_SET,
        GET_SCP_QUORUMSET,
        GET_SCP_STATE:       cat = "SCPQ" (droppable)
        DONT_HAVE, TX_SET,
        GENERALIZED_TX_SET,
        SCP_QUORUMSET,
        SCP_MESSAGE:         cat = "SCP"
        default:             cat = "MISC"

    "processing of incoming messages during
     authentication must be in-order"
    queueName = cat if authenticated
                else AUTH_ACTION_QUEUE

    "If a message is already scheduled, drop"
    if checkScheduledAndCache(msgTracker):
        -> true

    "Verify SCP signatures in background"
    if useBackgroundThread()
        and msg.type == SCP_MESSAGE:
        verifySig(nodeID, signature,
            xdr_to_opaque(networkID,
                ENVELOPE_TYPE_SCP, statement))

    "Move msgTracker into lambda, ensure
     destructor invoked from main thread only"
    post to main thread:
        self.recvMessage(msgTracker)

    ASSERT: msgTracker is null (moved)
    -> true
```

**Calls**: `CapacityTrackedMessage`, `checkScheduledAndCache`, `PubKeyUtils::verifySig`, `recvMessage`

### recvMessage

```
fn recvMessage(msgTracker):
    ASSERT: threadIsMain()
    lock mStateMutex
    GUARD shouldAbort()  -> (return)

    ignoreIfOutOfSync = msg.type in
        [TRANSACTION, FLOOD_ADVERT, FLOOD_DEMAND]
    if !ledgerManager.isSynced()
        and ignoreIfOutOfSync:
        "exit early during state rebuild"
        return

    try:
        recvRawMessage(msgTracker)
    catch CryptoError:
        drop("Bad crypto request")
```

**Calls**: `recvRawMessage`

### recvSendMore

```
fn recvSendMore(msg):
    ASSERT: threadIsMain()
    ASSERT: mFlowControl exists
    mFlowControl.maybeReleaseCapacity(msg)
    maybeExecuteInBackground(fn(self):
        for each m in
            self.mFlowControl.getNextBatchToSend():
            self.sendAuthenticatedMessage(
                m.mMessage, m.mTimeEmplaced))
```

**Calls**: `FlowControl::maybeReleaseCapacity`, `sendAuthenticatedMessage`

### recvRawMessage

```
fn recvRawMessage(msgTracker):
    ASSERT: threadIsMain()
    lock mStateMutex
    GUARD shouldAbort()  -> (return)

    GUARD !isAuthenticated and msg.type not in
        [HELLO, AUTH, ERROR_MSG]:
        drop("received before completed handshake")
        return

    GUARD msg.type == PEERS
        and role == REMOTE_CALLED_US:
        drop("received PEERS from inbound")
        return

    ASSERT: isAuthenticated or msg.type in
        [HELLO, AUTH, ERROR_MSG]
    recordMessageMetric(msg, self)

    "Dispatch to handler by message type"
    switch msg.type:
        ERROR_MSG:    recvError(msg)
        HELLO:        recvHello(msg.hello)
        AUTH:         recvAuth(msg)
        DONT_HAVE:    recvDontHave(msg)
        PEERS:        recvPeers(msg)
        TIME_SLICED_SURVEY_REQUEST:
            recvSurveyRequestMessage(msg)
        TIME_SLICED_SURVEY_RESPONSE:
            recvSurveyResponseMessage(msg)
        TIME_SLICED_SURVEY_START_COLLECTING:
            recvSurveyStartCollectingMessage(msg)
        TIME_SLICED_SURVEY_STOP_COLLECTING:
            recvSurveyStopCollectingMessage(msg)
        GET_TX_SET:   recvGetTxSet(msg)
        TX_SET:       recvTxSet(msg)
        GENERALIZED_TX_SET:
            recvGeneralizedTxSet(msg)
        TRANSACTION:  recvTransaction(msgTracker)
        GET_SCP_QUORUMSET:
            recvGetSCPQuorumSet(msg)
        SCP_QUORUMSET:
            recvSCPQuorumSet(msg)
        SCP_MESSAGE:  recvSCPMessage(msgTracker)
        GET_SCP_STATE:
            recvGetSCPState(msg)
        SEND_MORE / SEND_MORE_EXTENDED:
            ASSERT: mFlowControl exists
            if !mFlowControl.isSendMoreValid(
                msg, errorMsg):
                drop(errorMsg)
                return
            recvSendMore(msg)
        FLOOD_ADVERT: recvFloodAdvert(msg)
        FLOOD_DEMAND: recvFloodDemand(msg)
```

**Calls**: `recvError`, `recvHello`, `recvAuth`, `recvDontHave`, `recvPeers`, `recvSurveyRequestMessage`, `recvGetTxSet`, `recvTxSet`, `recvGeneralizedTxSet`, `recvTransaction`, `recvGetSCPQuorumSet`, `recvSCPQuorumSet`, `recvSCPMessage`, `recvGetSCPState`, `recvSendMore`, `recvFloodAdvert`, `recvFloodDemand`

### recvDontHave

```
fn recvDontHave(msg):
    ASSERT: threadIsMain()
    maybeProcessPingResponse(msg.dontHave.reqHash)
    herder.peerDoesntHave(
        msg.dontHave.type, msg.dontHave.reqHash, self)
```

**Calls**: `maybeProcessPingResponse`, `Herder::peerDoesntHave`

### process (rate limiter)

```
fn process(queryInfo):
    QUERY_WINDOW = expectedLedgerCloseTime *
        config.MAX_SLOTS_TO_REMEMBER
    QUERIES_PER_WINDOW =
        QUERY_WINDOW.seconds * QUERY_RESPONSE_MULTIPLIER

    if now - queryInfo.mLastTimeStamp >= QUERY_WINDOW:
        queryInfo.mLastTimeStamp = now
        queryInfo.mNumQueries = 0

    -> queryInfo.mNumQueries < QUERIES_PER_WINDOW
```

### recvGetTxSet

```
fn recvGetTxSet(msg):
    ASSERT: threadIsMain()
    GUARD !process(mTxSetQueryInfo)  -> (return)

    txSet = herder.getTxSet(msg.txSetHash)
    if txSet:
        if txSet.isGeneralizedTxSet():
            build GENERALIZED_TX_SET msg
        else:
            build TX_SET msg
        sendMessage(msg)
    else:
        "Technically we don't exactly know what is
         the kind of the tx set missing"
        messageType =
            @version(<SOROBAN): TX_SET
            @version(>=SOROBAN): GENERALIZED_TX_SET
        sendDontHave(messageType, msg.txSetHash)

    mTxSetQueryInfo.mNumQueries += 1
```

**Calls**: `process`, `Herder::getTxSet`, `sendDontHave`

### recvTxSet

```
fn recvTxSet(msg):
    ASSERT: threadIsMain()
    frame = TxSetXDRFrame.makeFromWire(msg.txSet)
    herder.recvTxSet(frame.contentsHash, frame)
```

### recvGeneralizedTxSet

```
fn recvGeneralizedTxSet(msg):
    ASSERT: threadIsMain()
    frame = TxSetXDRFrame.makeFromWire(
        msg.generalizedTxSet)
    herder.recvTxSet(frame.contentsHash, frame)
```

### recvTransaction

```
fn recvTransaction(msgTracker):
    ASSERT: threadIsMain()
    ASSERT: msgTracker.hash exists
    ASSERT: msgTracker.txMap.size == 1

    overlayManager.recvTransaction(
        msgTracker.txMap.first.tx, self,
        msgTracker.hash)
```

**Calls**: `OverlayManagerImpl::recvTransaction`

### pingIDfromTimePoint

```
fn pingIDfromTimePoint(tp):
    ASSERT: threadIsMain()
    sh = shortHash(xdr_to_opaque(tp.count))
    copy sh into Hash result
    -> result
```

### pingPeer

```
fn pingPeer():
    ASSERT: threadIsMain()
    lock mStateMutex
    if isAuthenticated() and mPingSentTime == PING_NOT_SENT:
        mPingSentTime = now
        h = pingIDfromTimePoint(mPingSentTime)
        sendGetQuorumSet(h)
```

**Calls**: `pingIDfromTimePoint`, `sendGetQuorumSet`

### maybeProcessPingResponse

```
fn maybeProcessPingResponse(id):
    ASSERT: threadIsMain()
    if mPingSentTime != PING_NOT_SENT:
        h = pingIDfromTimePoint(mPingSentTime)
        if h == id:
            mLastPing = now - mPingSentTime
            mPingSentTime = PING_NOT_SENT
            mark connectionLatencyTimer(mLastPing)
            surveyManager.modifyPeerData(self,
                fn(peerData):
                    peerData.mLatencyMsHistogram
                        .Update(mLastPing.count))
```

**Calls**: `pingIDfromTimePoint`, `SurveyManager::modifyPeerData`

### recvGetSCPQuorumSet

```
fn recvGetSCPQuorumSet(msg):
    ASSERT: threadIsMain()
    GUARD !process(mQSetQueryInfo)  -> (return)

    qset = herder.getQSet(msg.qSetHash)
    if qset:
        sendSCPQuorumSet(qset)
    else:
        sendDontHave(SCP_QUORUMSET, msg.qSetHash)
        "do we want to ask other people for it?"

    mQSetQueryInfo.mNumQueries += 1
```

**Calls**: `process`, `Herder::getQSet`, `sendSCPQuorumSet`, `sendDontHave`

### recvSCPQuorumSet

```
fn recvSCPQuorumSet(msg):
    ASSERT: threadIsMain()
    hash = xdrSha256(msg.qSet)
    maybeProcessPingResponse(hash)
    herder.recvSCPQuorumSet(hash, msg.qSet)
```

**Calls**: `maybeProcessPingResponse`, `Herder::recvSCPQuorumSet`

### recvSCPMessage

```
fn recvSCPMessage(msgTracker):
    ASSERT: threadIsMain()
    envelope = msg.envelope

    "add it to the floodmap so that this peer
     gets credit for it"
    ASSERT: msgTracker.hash exists
    overlayManager.recvFloodedMsgID(self, hash)

    res = herder.recvSCPEnvelope(envelope)
    if res == ENVELOPE_STATUS_DISCARDED:
        "the message was discarded, remove it
         from the floodmap as well"
        overlayManager.forgetFloodedMsg(hash)
```

**Calls**: `OverlayManager::recvFloodedMsgID`, `Herder::recvSCPEnvelope`, `OverlayManager::forgetFloodedMsg`

### recvGetSCPState

```
fn recvGetSCPState(msg):
    ASSERT: threadIsMain()
    seq = msg.getSCPLedgerSeq
    herder.sendSCPStateToPeer(seq, self)
```

### recvError

```
fn recvError(msg):
    ASSERT: threadIsMain()
    codeStr = error code name (ERR_MISC/DATA/CONF/
        AUTH/LOAD or "UNKNOWN")
    msgStr = sanitize msg.error.msg
        (only alphanumeric and space)
    drop("codeStr (msgStr)", REMOTE_DROPPED_US)
```

### updatePeerRecordAfterEcho

```
fn updatePeerRecordAfterEcho():
    ASSERT: threadIsMain()
    ASSERT: !getAddress().isEmpty()

    if overlayManager.isPreferred(self):
        type = PREFERRED
    else if mRole == WE_CALLED_REMOTE:
        type = OUTBOUND
    else:
        type = INBOUND

    "Now that we've done authentication, we know
     whether this peer is preferred or not"
    peerManager.update(address, type,
        preferredTypeKnown=true)
```

### updatePeerRecordAfterAuthentication

```
fn updatePeerRecordAfterAuthentication():
    ASSERT: threadIsMain()
    ASSERT: !getAddress().isEmpty()

    if mRole == WE_CALLED_REMOTE:
        peerManager.update(address,
            BackOffUpdate.RESET)
```

### recvHello

```
fn recvHello(elo):
    ASSERT: threadIsMain()
    lock mStateMutex

    GUARD state >= GOT_HELLO:
        drop("received unexpected HELLO")
        return

    GUARD !peerAuth.verifyRemoteAuthCert(
        elo.peerID, elo.cert):
        drop("failed to verify auth cert")
        return

    GUARD banManager.isBanned(elo.peerID):
        drop("node is banned")
        return

    mRemoteOverlayMinVersion = elo.overlayMinVersion
    mRemoteOverlayVersion = elo.overlayVersion
    mRemoteVersion = elo.versionStr
    mPeerID = elo.peerID
    mFlowControl.setPeerID(mPeerID)
    mRecvNonce = elo.nonce
    mHmac.setSendMackey(peerAuth.getSendingMacKey(
        elo.cert.pubkey, mSendNonce, mRecvNonce, mRole))
    mHmac.setRecvMackey(peerAuth.getReceivingMacKey(
        elo.cert.pubkey, mSendNonce, mRecvNonce, mRole))

    setState(GOT_HELLO)

    "mAddress should contain valid IP but not
     necessarily port yet"
    ip = mAddress.getIP()
    GUARD ip is empty:
        drop("failed to determine remote address")
        return
    mAddress = PeerBareAddress(ip, elo.listeningPort)

    if mRole == REMOTE_CALLED_US:
        "Send HELLO back, even if followed by ERROR,
         because ERROR is authenticated and caller
         won't decode it without HELLO first"
        sendHello()

    GUARD mRemoteOverlayMinVersion >
        mRemoteOverlayVersion
        or mRemoteOverlayVersion <
            config.OVERLAY_PROTOCOL_MIN_VERSION
        or mRemoteOverlayMinVersion >
            config.OVERLAY_PROTOCOL_VERSION:
        sendErrorAndDrop(ERR_CONF,
            "wrong protocol version")
        return

    GUARD elo.peerID == config.NODE_SEED.publicKey:
        sendErrorAndDrop(ERR_CONF,
            "connecting to self")
        return

    GUARD elo.networkID != mNetworkID:
        sendErrorAndDrop(ERR_CONF,
            "wrong network passphrase")
        return

    GUARD elo.listeningPort <= 0
        or elo.listeningPort > UINT16_MAX
        or ip is empty:
        sendErrorAndDrop(ERR_CONF, "bad address")
        return

    updatePeerRecordAfterEcho()

    "no need to self-check as this one cannot be
     in authenticated yet"
    authenticated = overlayManager
        .getAuthenticatedPeers()
    if mPeerID in authenticated
        and it's a different peer object:
        sendErrorAndDrop(ERR_CONF,
            "already-connected peer")
        return

    for each p in overlayManager.getPendingPeers():
        if p is different object and p.peerID == mPeerID:
            sendErrorAndDrop(ERR_CONF,
                "already-connected peer")
            return

    if mRole == WE_CALLED_REMOTE:
        sendAuth()
```

**Calls**: `PeerAuth::verifyRemoteAuthCert`, `BanManager::isBanned`, `sendHello`, `sendErrorAndDrop`, `updatePeerRecordAfterEcho`, `sendAuth`

### recvAuth

```
fn recvAuth(msg):
    ASSERT: threadIsMain()
    lock mStateMutex

    GUARD state != GOT_HELLO:
        sendErrorAndDrop(ERR_MISC,
            "out-of-order AUTH message")
        return

    GUARD isAuthenticated():
        sendErrorAndDrop(ERR_MISC,
            "out-of-order AUTH message")
        return

    setState(GOT_AUTH)

    if mRole == REMOTE_CALLED_US:
        sendAuth()
        sendPeers()

    updatePeerRecordAfterAuthentication()

    if !overlayManager.acceptAuthenticatedPeer(self):
        sendErrorAndDrop(ERR_LOAD, "peer rejected")
        return

    GUARD msg.auth.flags !=
        AUTH_MSG_FLAG_FLOW_CONTROL_BYTES_REQUESTED:
        sendErrorAndDrop(ERR_CONF,
            "flow control bytes disabled")
        return

    fcBytes = overlayManager.getFlowControlBytesTotal()

    "Subtle: after successful auth, must send
     sendMore message first to tell the other peer
     about the local node's reading capacity"
    sendSendMore(
        config.PEER_FLOOD_READING_CAPACITY, fcBytes)

    mTxAdverts.start(fn(msg):
        self.sendMessage(msg))

    "Ask for SCP data _after_ flow control message"
    low = herder.getMinLedgerSeqToAskPeers()
    sendGetScpState(low)
```

**Calls**: `sendAuth`, `sendPeers`, `updatePeerRecordAfterAuthentication`, `OverlayManager::acceptAuthenticatedPeer`, `sendSendMore`, `TxAdverts::start`, `sendGetScpState`

### recvPeers

```
fn recvPeers(msg):
    ASSERT: threadIsMain()
    GUARD mPeersReceived:
        drop("too many PEERS msgs")
        return
    mPeersReceived = true

    for each peer in msg.peers:
        if peer.port == 0 or peer.port > UINT16_MAX:
            ignore "bad port"
            continue
        if peer.ip.type == IPv6:
            ignore "IPv6 not yet supported"
            continue

        ASSERT: peer.ip.type == IPv4
        address = PeerBareAddress(peer)

        if address.isPrivate():
            ignore "private address"
        else if address == self address:
            ignore "self-address"
        else if address.isLocalhost()
            and !config.ALLOW_LOCALHOST_FOR_TESTING:
            ignore "localhost"
        else:
            "don't use peer.numFailures here as we
             may have better luck"
            peerManager.ensureExists(address)
```

### recvSurveyRequestMessage

```
fn recvSurveyRequestMessage(msg):
    ASSERT: threadIsMain()
    surveyManager.relayOrProcessRequest(msg, self)
```

### recvSurveyResponseMessage

```
fn recvSurveyResponseMessage(msg):
    ASSERT: threadIsMain()
    surveyManager.relayOrProcessResponse(msg, self)
```

### recvSurveyStartCollectingMessage

```
fn recvSurveyStartCollectingMessage(msg):
    surveyManager.relayStartSurveyCollecting(msg, self)
```

### recvSurveyStopCollectingMessage

```
fn recvSurveyStopCollectingMessage(msg):
    surveyManager.relayStopSurveyCollecting(msg, self)
```

### recvFloodAdvert

```
fn recvFloodAdvert(msg):
    ASSERT: threadIsMain()
    ASSERT: mTxAdverts exists
    seq = herder.trackingConsensusLedgerIndex()
    mTxAdverts.queueIncomingAdvert(
        msg.floodAdvert.txHashes, seq)
```

### recvFloodDemand

```
fn recvFloodDemand(msg):
    ASSERT: threadIsMain()
    overlayManager.recvTxDemand(
        msg.floodDemand, self)
```

### sendTxDemand

```
fn sendTxDemand(demands):
    ASSERT: threadIsMain()
    if demands.size > 0:
        build FLOOD_DEMAND msg with demands
        mark messagesDemanded meter
        post sendMessage(msg) to main thread
        mPeerMetrics.mTxDemandSent += 1
```

### handleMaxTxSizeIncrease

```
fn handleMaxTxSizeIncrease(increase):
    ASSERT: threadIsMain()
    if increase > 0:
        mFlowControl.handleTxSizeIncrease(increase)
        "Send additional SEND_MORE to let the other
         peer know we have more capacity available"
        sendSendMore(0, increase)
```

**Calls**: `FlowControl::handleTxSizeIncrease`, `sendSendMore`

### sendAdvert

```
fn sendAdvert(hash):
    ASSERT: threadIsMain()
    ASSERT: mTxAdverts exists

    "No-op if peer already knows about the hash"
    if mTxAdverts.seenAdvert(hash):
        -> false

    "Otherwise, queue up advert to broadcast"
    mTxAdverts.queueOutgoingAdvert(hash)
    -> true
```

### retryAdvert

```
fn retryAdvert(hashes):
    ASSERT: threadIsMain()
    ASSERT: mTxAdverts exists
    mTxAdverts.retryIncomingAdvert(hashes)
```

### hasAdvert

```
fn hasAdvert():
    ASSERT: threadIsMain()
    ASSERT: mTxAdverts exists
    -> mTxAdverts.size > 0
```

### popAdvert

```
fn popAdvert():
    ASSERT: threadIsMain()
    ASSERT: mTxAdverts exists
    -> mTxAdverts.popIncomingAdvert()
```

### getJsonInfo

```
fn getJsonInfo(compact):
    ASSERT: threadIsMain()
    res = {
        address, elapsed, latency, ver, olver,
        flow_control (if available)
    }
    if !compact:
        add pull_latency_p75, demand_timeouts,
            message_read/write, byte_read/write,
            async_read/write, message_drop,
            write_queue_delay_p75,
            async_write_delay_p75,
            unique/duplicate flood/fetch message recv
    -> res
```

### cancelTimers

```
fn cancelTimers():
    ASSERT: threadIsMain()
    mRecurringTimer.cancel()
    mDelayedExecutionTimer.cancel()
    if mTxAdverts:
        mTxAdverts.shutdown()
```

### clearBelow

```
fn clearBelow(seq):
    ASSERT: threadIsMain()
    if mTxAdverts:
        mTxAdverts.clearBelow(seq)
```

### getLifeTime

```
fn getLifeTime():
    ASSERT: threadIsMain()
    -> now - mCreationTime (as seconds)
```

### canRead

```
fn canRead():
    ASSERT: mFlowControl exists
    -> mFlowControl.canRead()
```

### getPing

```
fn getPing():
    ASSERT: threadIsMain()
    -> mLastPing
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~2160  | ~780       |
| Functions     | 56     | 56         |
