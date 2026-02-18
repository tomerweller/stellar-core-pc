## Pseudocode: stellar-core/src/herder/HerderImpl.cpp

Core Herder implementation: orchestrates SCP consensus, transaction queuing,
ledger triggering, envelope processing, upgrade management, quorum intersection
analysis, and state persistence/recovery. This is the central coordination
point between SCP, LedgerManager, TransactionQueue, and the overlay network.

---

CONST CLOSE_TIME_DRIFT_LEDGER_WINDOW_SIZE = 120
  // ~10 minutes of consensus
CONST CLOSE_TIME_DRIFT_SECONDS_THRESHOLD = 10
  // 10 seconds of drift threshold
CONST TRANSACTION_QUEUE_TIMEOUT_LEDGERS = 4
CONST TRANSACTION_QUEUE_BAN_LEDGERS = 10

STATE_MACHINE: Herder
  STATES: [HERDER_BOOTING_STATE, HERDER_SYNCING_STATE,
           HERDER_TRACKING_NETWORK_STATE]
  TRANSITIONS:
    BOOTING → SYNCING: setTrackingSCPState(!isTrackingNetwork)
    BOOTING → TRACKING: setTrackingSCPState(isTrackingNetwork)
    SYNCING → TRACKING: setTrackingSCPState(isTrackingNetwork)
    TRACKING → SYNCING: lostSync()
    TRACKING → BOOTING: FORBIDDEN (throws)
    SYNCING → BOOTING: FORBIDDEN (throws)

---

### Herder::create

```
→ new HerderImpl(app)
```

---

### HerderImpl::HerderImpl (constructor)

```
mTransactionQueue = ClassicTransactionQueue(
  app, TRANSACTION_QUEUE_TIMEOUT_LEDGERS,
  TRANSACTION_QUEUE_BAN_LEDGERS, QUEUE_SIZE_MULTIPLIER)
mPendingEnvelopes = PendingEnvelopes(app, this)
mHerderSCPDriver = HerderSCPDriver(
  app, this, mUpgrades, mPendingEnvelopes)
mState = HERDER_BOOTING_STATE

localNode = getSCP().getLocalNode()
mPendingEnvelopes.addSCPQuorumSet(
  localNode.quorumSetHash, localNode.quorumSet)
```

---

### HerderImpl::getState

```
→ mState
```

---

### HerderImpl::getMaxClassicTxSize

```
→ MAX_CLASSIC_TX_SIZE_BYTES
```

---

### HerderImpl::getFlowControlExtraBuffer

```
→ FLOW_CONTROL_BYTES_EXTRA_BUFFER
```

---

### HerderImpl::setTrackingSCPState

```
mTrackingSCP = ConsensusData(index, value.closeTime)
if isTrackingNetwork:
  setState(HERDER_TRACKING_NETWORK_STATE)
else:
  setState(HERDER_SYNCING_STATE)
```

---

### HerderImpl::trackingConsensusLedgerIndex

```
ASSERT: state != HERDER_BOOTING_STATE
ASSERT: mTrackingSCP.consensusIndex <= UINT32_MAX

lcl = lastClosedLedgerNum
if lcl > mTrackingSCP.consensusIndex:
  error "Inconsistent state: LCL is ahead of tracking"

→ mTrackingSCP.consensusIndex
```

---

### HerderImpl::trackingConsensusCloseTime

```
ASSERT: state != HERDER_BOOTING_STATE
→ mTrackingSCP.consensusCloseTime
```

---

### HerderImpl::setState

```
if st == HERDER_BOOTING_STATE
   and (mState == TRACKING or mState == SYNCING):
  error "Invalid state transition"
mState = st
```

---

### HerderImpl::lostSync

```
mHerderSCPDriver.stateChanged()
    REF: HerderSCPDriver::stateChanged
setState(HERDER_SYNCING_STATE)
```

---

### HerderImpl::bootstrap

```
ASSERT: getSCP().isValidator()
ASSERT: config.FORCE_SCP

mLedgerManager.moveToSynced()
mHerderSCPDriver.bootstrap()
    REF: HerderSCPDriver::bootstrap

setupTriggerNextLedger()
newSlotExternalized(synchronous=true, lcl.scpValue)
```

---

### HerderImpl::newSlotExternalized

```
"start timing next externalize from this point"
mLastExternalize = now

"Evict slots outside of our ledger validity bracket"
minSlot = getMinLedgerSeqToRemember()
if minSlot > GENESIS_LEDGER_SEQ:
  eraseBelow(minSlot)

mPendingEnvelopes.forceRebuildQuorum()
    REF: PendingEnvelopes::forceRebuildQuorum

"Process new ready messages for the next slot"
safelyProcessSCPQueue(synchronous)
```

---

### HerderImpl::shutdown

```
cancel mTrackingTimer
cancel mOutOfSyncTimer
cancel mTriggerTimer
mTransactionQueue.shutdown()
if mSorobanTransactionQueue:
  mSorobanTransactionQueue.shutdown()
cancel mTxSetGarbageCollectTimer
cancel mCheckForDeadNodesTimer
```

---

### HerderImpl::processExternalized

```
ASSERT: threadIsMain()

validated = getSCP().isSlotFullyValidated(slotIndex)

externalizedSet = mPendingEnvelopes.getTxSet(
  value.txSetHash)
    REF: PendingEnvelopes::getTxSet

"save the SCP messages in the database"
if MODE_STORES_HISTORY_MISC:
  if slotIndex != 0:
    saveSCPHistory(slotIndex - 1,
      getExternalizingState(slotIndex - 1),
      emptyQuorumMap)
        REF: HerderPersistence::saveSCPHistory
  saveSCPHistory(slotIndex,
    getExternalizingState(slotIndex),
    currentlyTrackedQuorum)

"reflect upgrades with the ones included in this SCP round"
newUpgrades = mUpgrades.removeUpgrades(
  value.upgrades, value.closeTime)
    REF: Upgrades::removeUpgrades
if updated:
  setUpgrades(newUpgrades)

"tell the LedgerManager that this value got externalized"
ledgerData = LedgerCloseData(slotIndex,
  externalizedSet, value)

if isLatestSlot and METADATA_DEBUG_LEDGERS != 0:
  writeDebugTxSet(ledgerData)

mLedgerManager.valueExternalized(ledgerData, isLatestSlot)
    REF: LedgerManager::valueExternalized
```

---

### HerderImpl::writeDebugTxSet

```
path = getLatestTxSetFilePath(BUCKET_DIR_PATH)
try:
  mkpath(path.parent)
  remove old file at path
  stream.writeOne(lcd.toXDR())
catch:
  warn "Failed to dump debug tx set"
```

---

### recordExternalizeAndCheckCloseTimeDrift

```
record value.closeTime for slotIndex in ctMap

if ctMap.size() >= CLOSE_TIME_DRIFT_LEDGER_WINDOW_SIZE:
  build histogram of (externalizedCT - localCT)
  drift = 75th percentile
  if abs(drift) > CLOSE_TIME_DRIFT_SECONDS_THRESHOLD:
    warn POSSIBLY_BAD_LOCAL_CLOCK
  ctMap.clear()
```

---

### HerderImpl::valueExternalized

```
CONST DUMP_SCP_TIMEOUT_SECONDS = 20

recordExternalizeAndCheckCloseTimeDrift(
  slotIndex, value, mDriftCTSlidingWindow)

if isLatestSlot:
  trackingHeartBeat()

  "dump SCP information if this ledger took a long time"
  gap = now - mLastExternalize
  if gap > DUMP_SCP_TIMEOUT_SECONDS:
    dump quorum info to log

  mTriggerTimer.cancel()

  processExternalized(slotIndex, value, isLatestSlot)
  newSlotExternalized(synchronous=false, value)

  "Check to see if quorums have changed"
  if USE_QUORUM_INTERSECTION_CHECKER_V2:
    checkAndMaybeReanalyzeQuorumMapV2()
  else:
    checkAndMaybeReanalyzeQuorumMap()

  "heart beat *after* doing all the work"
  if !config.parallelLedgerClose():
    trackingHeartBeat()
else:
  processExternalized(slotIndex, value, isLatestSlot)
```

---

### HerderImpl::outOfSyncRecovery

```
if isTracking():
  → return (early exit)

"see if we can shed some data to speed up recovery"
maxSlotsAhead = LEDGER_VALIDITY_BRACKET
purgeSlot = 0
processSlots descending:
  if gotVBlocking(seq):
    if --maxSlotsAhead == 0:
      purgeSlot = seq
if purgeSlot:
  eraseBelow(purgeSlot)

"re-broadcast latest messages for lcl+1"
for each envelope in getLatestMessagesSend(lcl.ledgerSeq + 1):
  broadcast(envelope)

getMoreSCPState()
```

---

### HerderImpl::broadcast

```
if !MANUAL_CLOSE:
  m = StellarMessage(SCP_MESSAGE, envelope)
  mSCPMetrics.mEnvelopeEmit.Mark()
  mApp.getOverlayManager().broadcastMessage(m)
      REF: OverlayManager::broadcastMessage
```

---

### HerderImpl::startOutOfSyncTimer

```
if MANUAL_CLOSE and RUN_STANDALONE:
  → return

mOutOfSyncTimer.expires_from_now(OUT_OF_SYNC_RECOVERY_TIMER)
on timer:
  outOfSyncRecovery()
  startOutOfSyncTimer()
```

---

### HerderImpl::emitEnvelope

```
persistSCPState(slotIndex)
broadcast(envelope)
```

---

### HerderImpl::recvTransaction

```
"Allow txs of the same kind to reach the tx queue in case
it can be replaced by fee"
hasSoroban = sorobanQueue has pending for sourceID
  and tx is NOT Soroban
hasClassic = classicQueue has pending for sourceID
  and tx IS Soroban

if hasSoroban or hasClassic:
  "1 tx per source account per ledger limit"
  result.code = TRY_AGAIN_LATER
else if !tx.isSoroban():
  result = mTransactionQueue.tryAdd(tx, submittedFromSelf)
      REF: TransactionQueue::tryAdd
else if mSorobanTransactionQueue exists:
  result = mSorobanTransactionQueue.tryAdd(
    tx, submittedFromSelf)
else:
  "Received Soroban transaction before protocol 20"
  result = ERROR(txNOT_SUPPORTED)

→ result
```

---

### HerderImpl::checkCloseTime

```
ctCutoff = 0
if enforceRecent:
  ctCutoff = now - MAXIMUM_LEDGER_CLOSETIME_DRIFT

lastCloseIndex = lcl.ledgerSeq
lastCloseTime = lcl.scpValue.closeTime

"see if we can get a better estimate using consensus data"
if state != HERDER_BOOTING_STATE:
  trackingIndex = trackingConsensusLedgerIndex()
  if envLedgerIndex >= trackingIndex
     and trackingIndex > lastCloseIndex:
    lastCloseIndex = trackingIndex
    lastCloseTime = trackingConsensusCloseTime()

checkCTHelper(values):
  "performs the most conservative check:
  returns true if one of the values is valid"
  for each value:
    parse to StellarValue sv
    GUARD sv.closeTime < ctCutoff → skip
    accept if:
      - same slot, same closeTime (already externalized)
      - older slot, earlier closeTime
      - future slot, passes scpD.checkCloseTime()

switch envelope.pledges.type():
  NOMINATE: check accepted + votes
  PREPARE: check ballot, prepared, preparedPrime
  CONFIRM: check ballot
  EXTERNALIZE: check commit

→ b (true if any value passed)
```

---

### HerderImpl::getMinLedgerSeqToRemember

```
currSlot = trackingConsensusLedgerIndex()
if currSlot > MAX_SLOTS_TO_REMEMBER:
  → currSlot - MAX_SLOTS_TO_REMEMBER + 1
→ GENESIS_LEDGER_SEQ
```

---

### HerderImpl::recvSCPEnvelope

```
GUARD MANUAL_CLOSE → DISCARDED

mSCPMetrics.mEnvelopeReceive.Mark()

"first perform checks that do NOT require signature
verification to fast fail"
minLedgerSeq = getMinLedgerSeqToRemember()
maxLedgerSeq = UINT32_MAX

GUARD !checkCloseTime(envelope, enforceRecent=false)
  "invalid close time incompatible with state"
                                         → DISCARDED

checkpoint = getMostRecentCheckpointSeq()
index = envelope.slotIndex

if isTracking():
  maxLedgerSeq = nextConsensusLedgerIndex()
    + LEDGER_VALIDITY_BRACKET
"Allow message with drift larger than
MAXIMUM_LEDGER_CLOSETIME_DRIFT if checkpoint message"
else if !checkCloseTime(envelope, enforceRecent=true)
        and index != checkpoint:
  → DISCARDED

GUARD (index > maxLedgerSeq or index < minLedgerSeq)
  and index != checkpoint
  "out of range"                         → DISCARDED

"from this point, we have to check signatures"
GUARD !verifyEnvelope(envelope)          → DISCARDED

GUARD envelope.nodeID == localNodeID
                                   → SKIPPED_SELF

status = mPendingEnvelopes.recvSCPEnvelope(envelope)
    REF: PendingEnvelopes::recvSCPEnvelope
if status == ENVELOPE_STATUS_READY:
  processSCPQueue()

→ status
```

---

### HerderImpl::sendSCPStateToPeer

```
maxSlots = LEDGER_VALIDITY_BRACKET

checkpoint = getMostRecentCheckpointSeq()
firstSequentialLedgerSeq =
  consensusIndex - MAX_SLOTS_TO_REMEMBER (or GENESIS)

"If there is a gap between the latest completed checkpoint
and the next saved message, delay sending checkpoint ledger"
delayCheckpoint = (checkpoint < firstSequentialLedgerSeq)

processSlots ascending from ledgerSeq:
  skip checkpoint slot if delaying
  send all envelopes for slot via peer
  if slot had data: --maxSlots
  continue while maxSlots > 0

if delayCheckpoint:
  "Out of sync node needs to receive latest messages first"
  peer.startExecutionDelayedTimer(
    SEND_LATEST_CHECKPOINT_DELAY,
    send checkpoint slot envelopes)
```

---

### HerderImpl::processSCPQueue

```
if isTracking():
  processSCPQueueUpToIndex(nextConsensusLedgerIndex())
else:
  "we don't know which ledger we're in;
  try to consume from the smallest slot"
  for each slot in mPendingEnvelopes.readySlots():
    processSCPQueueUpToIndex(slot)
    if isTracking():
      "one of the slots externalized,
      go back to regular flow"
      break
```

---

### HerderImpl::processSCPQueueUpToIndex

```
loop:
  envW = mPendingEnvelopes.pop(slotIndex)
  if envW is null: return

  r = getSCP().receiveEnvelope(envW)
      REF: SCP::receiveEnvelope
  if r == VALID:
    if envelope is EXTERNALIZE:
      mHerderSCPDriver.recordSCPExternalizeEvent(
        slotIndex, nodeID, false)
          REF: HerderSCPDriver::recordSCPExternalizeEvent
    mPendingEnvelopes.envelopeProcessed(env)
```

---

### HerderImpl::ctValidityOffset

```
maxCandidateCt = system_now + maxCtOffset
  + MAX_TIME_SLIP_SECONDS
minCandidateCt = from_time_t(ct)

if minCandidateCt > maxCandidateCt:
  → (minCandidateCt - maxCandidateCt) + 1ms

→ 0ms
```

---

### HerderImpl::safelyProcessSCPQueue

```
nextIndex = nextConsensusLedgerIndex()
if synchronous:
  processSCPQueueUpToIndex(nextIndex)
else:
  postOnMainThread(processSCPQueueUpToIndex(nextIndex))
```

---

### HerderImpl::lastClosedLedgerIncreased

```
ASSERT: threadIsMain()

maybeSetupSorobanQueue(lcl.ledgerVersion)
maybeHandleUpgrade()

"update transaction queue with applied transactions"
updateTransactionQueue(txSet, upgradeApplied)

if latest:
  trackingHeartBeat()
  ASSERT: isTracking()
  ASSERT: trackingConsensusLedgerIndex() == lastClosedLedgerNum
  ASSERT: mLedgerManager.isSynced()
  setupTriggerNextLedger()
```

---

### HerderImpl::setupTriggerNextLedger

```
"core proceeds to vote for the next ledger only when
it's NOT applying"
ASSERT: !mLedgerManager.isApplying()
ASSERT: isTracking()
ASSERT: trackingConsensusLedgerIndex() == lcl.ledgerSeq
ASSERT: mLedgerManager.isSynced()

mTriggerTimer.cancel()

"bootstrap with a pessimistic estimate of when
the ballot protocol started last"
lastBallotStart = now - expectedLedgerCloseTime
if mHerderSCPDriver.getPrepareStart(lastIndex):
  lastBallotStart = that start time

triggerTime = lastBallotStart + expectedLedgerCloseTime
if triggerTime < now:
  triggerTime = now

"Adjust trigger time in case node's clock has drifted"
minCandidateCt = lcl.scpValue.closeTime + 1
ctOffset = ctValidityOffset(minCandidateCt, triggerOffset)
if ctOffset > 0:
  triggerTime += ctOffset

mTriggerTimer.expires_at(triggerTime)
if !MANUAL_CLOSE:
  schedule triggerNextLedger(nextIndex, checkTracking=true)
```

---

### HerderImpl::eraseBelow

```
lastCheckpointSeq = getMostRecentCheckpointSeq()
getHerderSCPDriver().purgeSlots(
  ledgerSeq, lastCheckpointSeq)
    REF: HerderSCPDriver::purgeSlots
mPendingEnvelopes.eraseBelow(
  ledgerSeq, lastCheckpointSeq)
    REF: PendingEnvelopes::eraseBelow
mApp.getOverlayManager().clearLedgersBelow(
  ledgerSeq, lastIndex)
    REF: OverlayManager::clearLedgersBelow
```

---

### HerderImpl::recvSCPQuorumSet / recvTxSet

```
recvSCPQuorumSet(hash, qset):
  → mPendingEnvelopes.recvSCPQuorumSet(hash, qset)

recvTxSet(hash, txset):
  → mPendingEnvelopes.recvTxSet(hash, txset)
```

---

### HerderImpl::peerDoesntHave

```
→ mPendingEnvelopes.peerDoesntHave(type, itemID, peer)
```

---

### HerderImpl::getTxSet / getQSet

```
getTxSet(hash) → mPendingEnvelopes.getTxSet(hash)
getQSet(hash)  → mHerderSCPDriver.getQSet(hash)
```

---

### HerderImpl::getMinLedgerSeqToAskPeers

```
"computes the smallest ledger for which we *think*
we need more SCP messages"
low = lastClosedLedgerNum + 1
maxSlots = min(MAX_SLOTS_TO_REMEMBER,
               SCP_EXTRA_LOOKBACK_LEDGERS)
if low > maxSlots:
  low -= maxSlots
else:
  low = GENESIS_LEDGER_SEQ

"do not ask for slots we'd be dropping anyways"
low = max(low, getMinLedgerSeqToRemember())
→ low
```

---

### HerderImpl::getMostRecentCheckpointSeq

```
→ firstLedgerInCheckpointContaining(
    trackingConsensusLedgerIndex(), config)
    REF: HistoryManager::firstLedgerInCheckpointContaining
```

---

### HerderImpl::setInSyncAndTriggerNextLedger

```
"skip if trigger timer already set (consensus in progress)"
if mTriggerTimer.seq() > 0:
  → return

if LedgerManager is BOOTING:
  mLedgerManager.moveToSynced()

triggerNextLedger(lcl + 1, checkTrackingSCP=false)
```

---

### HerderImpl::triggerNextLedger

"called to take a position during the next round;
uses the state in LedgerManager to derive a starting position"

```
isTrackingValid = isTracking() or !checkTrackingSCP
GUARD !isTrackingValid or !isSynced()    → return

"If applying, the next ledger will trigger voting"
if mLedgerManager.isApplying():
  ASSERT: config.parallelLedgerClose()
  → return

"our first choice for this round's set is all the tx
we have collected during last few ledger closes"
txPhases = [mTransactionQueue.getTransactions(lcl.header)]
@version(≥SOROBAN_PROTOCOL_VERSION):
  ASSERT: mSorobanTransactionQueue exists
  txPhases += [mSorobanTransactionQueue.getTransactions(
    lcl.header)]

"pick next close time as current time unless it's before
the last close time"
nextCloseTime = now
"Record local close time for drift tracking"
if ledgerSeqToTrigger == lcl.ledgerSeq + 1:
  record in mDriftCTSlidingWindow (if not already)
  trim sliding window to CLOSE_TIME_DRIFT_LEDGER_WINDOW_SIZE

if nextCloseTime <= lcl.scpValue.closeTime:
  nextCloseTime = lcl.scpValue.closeTime + 1

GUARD ctValidityOffset(nextCloseTime) != 0
  "Invalid close time, skipping nomination" → return

"Protocols including CAP-0034 externalize the exact closeTime"
upperBoundCloseTimeOffset =
  nextCloseTime - lcl.scpValue.closeTime
lowerBoundCloseTimeOffset = upperBoundCloseTimeOffset

(proposedSet, applicableProposedSet) =
  makeTxSetFromTransactions(txPhases, app,
    lowerBoundCloseTimeOffset, upperBoundCloseTimeOffset,
    invalidTxPhases)
    REF: makeTxSetFromTransactions

mHerderSCPDriver.cacheValidTxSet(
  applicableProposedSet, lcl, upperBoundCloseTimeOffset)
    REF: HerderSCPDriver::cacheValidTxSet

"ban invalid transactions"
@version(≥SOROBAN_PROTOCOL_VERSION):
  mSorobanTransactionQueue.ban(invalidTxPhases[SOROBAN])
mTransactionQueue.ban(invalidTxPhases[CLASSIC])

"Inform the item fetcher"
mPendingEnvelopes.addTxSet(
  txSetHash, lcl.ledgerSeq + 1, proposedSet)

slotIndex = lcl.ledgerSeq + 1
GUARD ledgerSeqToTrigger != slotIndex
  or mLedgerManager.isApplying()         → return

"see if we need to include some upgrades"
upgrades = mUpgrades.createUpgradesFor(lcl.header, ls)
    REF: Upgrades::createUpgradesFor
for each upgrade:
  GUARD serialized size >= UpgradeType.max_size()
    → log error, skip
  newUpgrades.append(serialized upgrade)

getHerderSCPDriver().recordSCPEvent(slotIndex, true)

GUARD !getSCP().isValidator()
  "Non-validating node, skipping nomination" → return

newProposedValue = makeStellarValue(
  txSetHash, nextCloseTime, newUpgrades, NODE_SEED)
mHerderSCPDriver.nominate(
  slotIndex, newProposedValue, proposedSet,
  lcl.scpValue)
    REF: HerderSCPDriver::nominate
```

---

### HerderImpl::setUpgrades

```
mUpgrades.setParameters(upgrades, config)
    REF: Upgrades::setParameters
persistUpgrades()

if upgrades description not empty:
  update StatusManager with armed upgrades
else:
  remove REQUIRES_UPGRADES status
```

---

### HerderImpl::getUpgradesJson

```
→ mUpgrades.getParameters().toDebugJson(ls)
```

---

### HerderImpl::forceSCPStateIntoSyncWithLastClosedLedger

```
setTrackingSCPState(lcl.ledgerSeq, lcl.scpValue,
  isTrackingNetwork=true)
```

---

### HerderImpl::resolveNodeID

```
r = config.resolveNodeID(s, retKey)
if !r and s starts with '@':
  search SCP state descending for node
  whose strKey starts with s[1..]
→ r
```

---

### HerderImpl::getJsonInfo

```
ret["you"] = NODE_SEED public key
ret["scp"] = getSCP().getJsonInfo(limit, fullKeys)
ret["queue"] = mPendingEnvelopes.getJsonInfo(limit)
→ ret
```

---

### HerderImpl::getJsonTransitiveQuorumIntersectionInfo

```
ret["intersection"] = enjoysQuorumIntersection
ret["node_count"] = mNumNodes
ret["last_check_ledger"] = mLastCheckLedger

if enjoys intersection:
  ret["critical"] = list of critical node groups
else:
  ret["last_good_ledger"] = mLastGoodLedger
  ret["potential_split"] = [groupA, groupB]
→ ret
```

---

### HerderImpl::getJsonQuorumInfo

```
ret["node"] = id
ret["qset"] = getSCP().getJsonQuorumInfo(id, ...)
if isSelf:
  if hasIntersectionResults:
    ret["transitive"] = transitiveQuorumIntersectionInfo
  ret["qset"]["lag_ms"] = qsetLagInfo
  ret["qset"]["cost"] = validatorCost
  ret["maybe_dead_nodes"] = maybeDeadNodes
→ ret
```

---

### HerderImpl::getJsonTransitiveQuorumInfo

```
"walk the quorum graph starting at rootID"
visited = {rootID}
queue = [rootID]
distance = 0

while queue not empty:
  frontier = queue
  queue = []
  for each id in frontier:
    get quorumSet from tracked quorum
    if qSet:
      add unvisited members to queue
    get latest SCP message
    compute status: behind/ahead/tracking/missing/unknown
    append node info to ret["nodes"]
  distance++

ret["maybe_dead_nodes"] = maybeDeadNodes
→ ret
```

---

### Helper: getQmapHash

```
ordered_map = sort qmap by NodeID
hasher = SHA256
for each (nodeID, nodeInfo) in ordered_map:
  hasher.add(nodeID)
  if nodeInfo.quorumSet exists:
    hasher.add(quorumSet)
  else:
    hasher.add("\0")
→ hasher.finish()
```

---

### HerderImpl::checkAndMaybeReanalyzeQuorumMapV2

```
GUARD !QUORUM_INTERSECTION_CHECKER → return

curr = getQmapHash(currentlyTrackedQuorum)
GUARD curr == mLastCheckQuorumMapHash
  "Everything's stable"                  → return

if mRecalculating:
  if mCheckingQuorumMapHash == curr:
    "already analyzing new configuration"
  else:
    "new analysis will start after previous finishes"
  → return

mRecalculating = true
mCheckingQuorumMapHash = curr
runQuorumIntersectionCheckAsync(
  app, curr, trackingLedger, tmpDir, qmap,
  state, processManager, timeLimit, memLimit,
  analyzeCriticalGroups=true)
    REF: quorum_checker::runQuorumIntersectionCheckAsync
```

---

### HerderImpl::checkAndMaybeReanalyzeQuorumMap

```
GUARD !QUORUM_INTERSECTION_CHECKER → return

curr = getQmapHash(currentlyTrackedQuorum)
GUARD curr == mLastCheckQuorumMapHash
  "Everything's stable"                  → return

if mRecalculating:
  if mCheckingQuorumMapHash == curr:
    "already analyzing"
  else:
    "interrupt existing analysis"
    mInterruptFlag = true
  → return

"Not currently recalculating: start doing so"
mRecalculating = true
mInterruptFlag = false
mCheckingQuorumMapHash = curr

"run on background thread"
worker:
  qic = QuorumIntersectionChecker::create(
    qmap, cfg, mInterruptFlag, seed)
      REF: QuorumIntersectionChecker::create
  ok = qic.networkEnjoysQuorumIntersection()
  split = qic.getPotentialSplit()
  if ok:
    "Only bother calculating critical groups if
    we're intersecting"
    critical = getIntersectionCriticalGroups(qmap, cfg)
        REF: QuorumIntersectionChecker::
             getIntersectionCriticalGroups
  postOnMainThread:
    update hState with results

catch InterruptedException:
  reset state
catch RustQuorumCheckerError:
  reset state

postOnBackgroundThread(worker)
```

---

### HerderImpl::persistSCPState

```
GUARD slot < mLastSlotSaved → return

mLastSlotSaved = slot
scpState.v(1)

for each envelope in getLatestMessagesSend(slot):
  latestEnvs.append(envelope)
  "saves transaction sets referred by the statement"
  for each txSetHash in getTxSetHashes(envelope):
    if txSet exists and not already persisted:
      txSets[hash] = txSet
  qsHash = getCompanionQuorumSetHashFromStatement()
  if qSet exists:
    quorumSets[hash] = qSet

encode scpState and txSets to base64
mApp.getPersistentState().setSCPStateV1ForSlot(
  slot, encodedScpState, txSetsToPersist)
```

---

### HerderImpl::restoreSCPState

```
"Delete any old tx sets"
purgeOldPersistedTxSets()

"Load all known tx sets"
for each stored txSet:
  try:
    decode base64 → StoredTransactionSet
    cur = TxSetXDRFrame::makeFromStoredTxSet(storedSet)
    mPendingEnvelopes.addTxSet(cur.hash, 0, cur)
  catch:
    "Error while restoring old tx sets"

"Load saved SCP state from database"
for each stored scpState:
  try:
    decode base64 → PersistedSCPState
    for each qset in scpState.quorumSets:
      mPendingEnvelopes.addSCPQuorumSet(hash, qset)
    for each envelope in scpState.scpEnvelopes:
      envW = wrapEnvelope(envelope)
      getSCP().setStateFromEnvelope(slotIndex, envW)
      mLastSlotSaved = max(mLastSlotSaved, slotIndex)
  catch:
    "Error while restoring old scp messages"
  mPendingEnvelopes.rebuildQuorumTrackerState()
```

---

### HerderImpl::persistUpgrades / restoreUpgrades

```
persistUpgrades():
  ASSERT: threadIsMain()
  s = mUpgrades.getParameters().toJson()
  persist to database under kLedgerUpgrades

restoreUpgrades():
  ASSERT: threadIsMain()
  s = getState(kLedgerUpgrades)
  if s not empty:
    p.fromJson(s)
    try: setUpgrades(p)
    catch: log error
```

---

### HerderImpl::maybeHandleUpgrade

```
@version(<SOROBAN_PROTOCOL_VERSION):
  → return (no-op)

maybeNewMaxTxSize = saturatingAdd(
  conf.txMaxSizeBytes(), getFlowControlExtraBuffer())
diff = max(0, maybeNewMaxTxSize - mMaxTxSize)
"mMaxTxSize may decrease post-upgrade, always choose max"
mMaxTxSize = max(getMaxClassicTxSize(), maybeNewMaxTxSize)

"Maybe update capacity to reflect the upgrade"
for each authenticated peer:
  peer.handleMaxTxSizeIncrease(diff)
```

---

### HerderImpl::maybeSetupSorobanQueue

```
@version(≥SOROBAN_PROTOCOL_VERSION):
  if !mSorobanTransactionQueue:
    mSorobanTransactionQueue = new SorobanTransactionQueue(
      app, TRANSACTION_QUEUE_TIMEOUT_LEDGERS,
      TRANSACTION_QUEUE_BAN_LEDGERS,
      SOROBAN_TRANSACTION_QUEUE_SIZE_MULTIPLIER,
      recomputeKeysToFilter(protocolVersion))

@version(<SOROBAN_PROTOCOL_VERSION):
  if mSorobanTransactionQueue:
    error "Invalid state: Soroban queue before v20"
```

---

### HerderImpl::start

```
mMaxTxSize = getMaxClassicTxSize()

@version(≥SOROBAN_PROTOCOL_VERSION):
  mMaxTxSize = max(mMaxTxSize,
    saturatingAdd(conf.txMaxSizeBytes(),
                  getFlowControlExtraBuffer()))
maybeSetupSorobanQueue(version)

"validate flow control configuration"
if custom flow control config and
   READING_CAPACITY - SEND_MORE_BATCH < mMaxTxSize:
  error "Invalid configuration"

if !FORCE_SCP and lcl.ledgerSeq == GENESIS:
  setTrackingSCPState(lcl.ledgerSeq, lcl.scpValue,
    isTrackingNetwork=false)
else:
  setTrackingSCPState(lcl.ledgerSeq, lcl.scpValue,
    isTrackingNetwork=true)
  trackingHeartBeat()
  restoreSCPState()

restoreUpgrades()
startTxSetGCTimer()
startCheckForDeadNodesInterval()
```

---

### HerderImpl::startTxSetGCTimer

```
mTxSetGarbageCollectTimer.expires_from_now(TX_SET_GC_DELAY)
on timer: purgeOldPersistedTxSets()
```

---

### HerderImpl::purgeOldPersistedTxSets

```
hashesToDelete = getTxSetHashesForAllSlots()
for each persisted SCP state:
  for each envelope:
    for each txSetHash in getTxSetHashes(envelope):
      remove from hashesToDelete
deleteTxSets(hashesToDelete)
startTxSetGCTimer()
```

---

### HerderImpl::startCheckForDeadNodesInterval

```
mCheckForDeadNodesTimer.expires_from_now(
  CHECK_FOR_DEAD_NODES_MINUTES)
on timer:
  mHerderSCPDriver.startCheckForDeadNodesInterval()
  startCheckForDeadNodesInterval()
```

---

### HerderImpl::trackingHeartBeat

```
ASSERT: threadIsMain()
if MANUAL_CLOSE: → return

mOutOfSyncTimer.cancel()
ASSERT: isTracking()

mTrackingTimer.expires_from_now(
  CONSENSUS_STUCK_TIMEOUT_SECONDS)
on timer:
  if mLedgerManager.isApplying():
    "possibly slow, reset timer and wait"
    trackingHeartBeat()
  else:
    herderOutOfSync()
```

---

### HerderImpl::recomputeKeysToFilter

```
if !gIsProductionNetwork:
  → empty set

→ decode KEYS_TO_FILTER_P24 from opaque base64
```

---

### HerderImpl::updateTransactionQueue

```
if externalizedTxSet is null:
  → return (expected during bootstrap)

txsPerPhase = externalizedTxSet.createTransactionFrames(
  networkID)
    REF: TxSetXDRFrame::createTransactionFrames

updateQueue(queue, applied, isSoroban):
  queue.removeApplied(applied)
  queue.shift()
  if isSoroban and queueRebuildNeeded:
    keys = recomputeKeysToFilter(ledgerVersion)
    mSorobanTransactionQueue.resetAndRebuild(keys)
  txs = queue.getTransactions(lclHeader)
  invalidTxs = TxSetUtils::getInvalidTxList(txs, app, ...)
      REF: TxSetUtils::getInvalidTxList
  queue.ban(invalidTxs)
  queue.rebroadcast()

if has CLASSIC phase:
  updateQueue(mTransactionQueue, classicTxs, false)

if mSorobanTransactionQueue and has SOROBAN phase:
  updateQueue(mSorobanTransactionQueue, sorobanTxs, true)
```

---

### HerderImpl::herderOutOfSync

```
"State switch from 'tracking' to 'out of sync'"
ASSERT: threadIsMain()
ASSERT: !mLedgerManager.isApplying()

mSCPMetrics.mLostSync.Mark()
lostSync()

ASSERT: state == HERDER_SYNCING_STATE
mPendingEnvelopes.reportCostOutliersForSlot(
  trackingConsensusLedgerIndex(), false)

startOutOfSyncTimer()
processSCPQueue()
```

---

### HerderImpl::getMoreSCPState

```
CONST NB_PEERS_TO_ASK = 2

low = getMinLedgerSeqToAskPeers()
r = getRandomAuthenticatedPeers()
for i in 0..min(NB_PEERS_TO_ASK, r.size()):
  r[i].sendGetScpState(low)
```

---

### HerderImpl::verifyEnvelope

```
(b, _) = verifySig(
  envelope.nodeID, envelope.signature,
  opaque(networkID, ENVELOPE_TYPE_SCP, statement))
if b: mEnvelopeValidSig.Mark()
else: mEnvelopeInvalidSig.Mark()
→ b
```

---

### HerderImpl::signEnvelope

```
envelope.signature = s.sign(
  opaque(networkID, ENVELOPE_TYPE_SCP, statement))
```

---

### HerderImpl::verifyStellarValueSignature

```
→ verifySig(
  sv.lcValueSignature.nodeID,
  sv.lcValueSignature.signature,
  opaque(networkID, ENVELOPE_TYPE_SCPVALUE,
         sv.txSetHash, sv.closeTime))
```

---

### HerderImpl::makeStellarValue

```
sv.ext.v(STELLAR_VALUE_SIGNED)
sv.txSetHash = txSetHash
sv.closeTime = closeTime
sv.upgrades = upgrades
sv.lcValueSignature.nodeID = s.getPublicKey()
sv.lcValueSignature.signature = s.sign(
  opaque(networkID, ENVELOPE_TYPE_SCPVALUE,
         sv.txSetHash, sv.closeTime))
→ sv
```

---

### HerderImpl::isNewerNominationOrBallotSt

```
→ getSCP().isNewerNominationOrBallotSt(oldSt, newSt)
```

---

### HerderImpl::getMaxQueueSizeOps / getMaxQueueSizeSorobanOps

```
getMaxQueueSizeOps():
  → mTransactionQueue.getMaxQueueSizeOps()

getMaxQueueSizeSorobanOps():
  if mSorobanTransactionQueue:
    → mSorobanTransactionQueue.getMaxQueueSizeOps()
  → 0
```

---

### HerderImpl::isBannedTx

```
banned = mTransactionQueue.isBanned(hash)
if mSorobanTransactionQueue:
  banned = banned or mSorobanTransactionQueue.isBanned(hash)
→ banned
```

---

### HerderImpl::getTx

```
classic = mTransactionQueue.getTx(hash)
if !classic and mSorobanTransactionQueue:
  → mSorobanTransactionQueue.getTx(hash)
→ classic
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~2400  | ~650       |
| Functions     | 55     | 55         |
