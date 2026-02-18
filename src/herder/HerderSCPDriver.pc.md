## Pseudocode: stellar-core/src/herder/HerderSCPDriver.cpp

SCP driver implementation bridging the Herder to the SCP consensus engine.
Handles value validation, candidate combination, envelope signing/emission,
timer management, externalization events, and nomination leader weighting.

CONST TXSETVALID_CACHE_SIZE = 1000
CONST MAX_TIMEOUT_MS = 30 * 60 * 1000  // 30 minutes

---

### getHashOf

```
getHashOf(vals):
  hasher = SHA256()
  for each v in vals:
    hasher.add(v)
  → hasher.finish()
```

---

### HerderSCPDriver (constructor)

```
HerderSCPDriver(app, herder, upgrades,
                pendingEnvelopes):
  scp = new SCP(this, config.NODE_SEED.publicKey,
    config.NODE_IS_VALIDATOR, config.QUORUM_SET)
  scpMetrics = new SCPMetrics(app)
  ledgerSeqNominating = 0
  txSetValidCache = LRU(TXSETVALID_CACHE_SIZE)
```

---

### stateChanged

```
stateChanged():
  app.syncOwnMetrics()
```

---

### bootstrap

```
bootstrap():
  stateChanged()
  clearSCPExecutionEvents()
```

---

### SCPHerderEnvelopeWrapper (constructor)

"attach everything we can to the wrapper"

```
SCPHerderEnvelopeWrapper(envelope, herder):
  qSetHash = Slot.getCompanionQuorumSetHash(
    envelope.statement)
  qSet = herder.getQSet(qSetHash)
  GUARD qSet is null → error "unknown qset"

  txSetHashes = getTxSetHashes(envelope)
  for each txSetH in txSetHashes:
    txSet = herder.getTxSet(txSetH)
    GUARD txSet is null → error "unknown tx set"
    txSets.append(txSet)
```

REF: HerderUtils::getTxSetHashes

---

### wrapEnvelope

```
wrapEnvelope(envelope):
  → new SCPHerderEnvelopeWrapper(envelope, herder)
```

---

### signEnvelope

```
signEnvelope(envelope):
  increment envelopeSign metric
  herder.signEnvelope(config.NODE_SEED, envelope)
```

REF: HerderImpl::signEnvelope

---

### emitEnvelope

```
emitEnvelope(envelope):
  herder.emitEnvelope(envelope)
```

REF: HerderImpl::emitEnvelope

---

### checkCloseTime

```
checkCloseTime(slotIndex, lastCloseTime, b):
  "Check closeTime (not too old)"
  GUARD b.closeTime <= lastCloseTime → false

  "Check closeTime (not too far in future)"
  timeNow = app.timeNow()
  GUARD b.closeTime > timeNow + MAX_TIME_SLIP_SECONDS
    → false

  → true
```

---

### validatePastOrFutureValue

```
validatePastOrFutureValue(slotIndex, b, lcl):
  ASSERT: slotIndex != lcl.ledgerSeq + 1

  if slotIndex == lcl.ledgerSeq:
    "previous ledger"
    GUARD b.closeTime != lcl.scpValue.closeTime
      → kInvalidValue
  else if slotIndex < lcl.ledgerSeq:
    "basic sanity check on older value"
    GUARD b.closeTime >= lcl.scpValue.closeTime
      → kInvalidValue
  else:
    "future messages must be valid compared
     to lastCloseTime"
    GUARD NOT checkCloseTime(
      slotIndex, lcl.scpValue.closeTime, b)
      → kInvalidValue

  if NOT herder.isTracking:
    "if we're not tracking, not much more
     we can do to validate"
    → kMaybeValidValue

  "Check slotIndex"
  if herder.nextConsensusLedgerIndex > slotIndex:
    "we already moved on from this slot"
    → kMaybeValidValue
  if herder.nextConsensusLedgerIndex < slotIndex:
    "bug: processing future message while tracking"
    → kInvalidValue

  "when tracking, use the tracked time for
   last close time"
  lastCloseTime = herder.trackingConsensusCloseTime
  GUARD NOT checkCloseTime(
    slotIndex, lastCloseTime, b)
    → kInvalidValue

  "this is as far as we can go if we don't
   have the state"
  → kMaybeValidValue
```

**Calls**: `checkCloseTime`

---

### validateValueAgainstLocalState

```
validateValueAgainstLocalState(slotIndex, b,
                               nomination):
  ASSERT: threadIsMain()
  lcl = lastClosedLedgerHeader

  "We can only fully validate values for LCL+1"
  isCurrentLedger = (slotIndex == lcl.ledgerSeq + 1)

  if isCurrentLedger:
    "The value is for LCL+1, perform all checks"
    GUARD NOT checkCloseTime(
      slotIndex, lcl.scpValue.closeTime, b)
      → kInvalidValue

    txSet = pendingEnvelopes.getTxSet(b.txSetHash)
    closeTimeOffset = b.closeTime - lcl.scpValue.closeTime

    if txSet is null:
      → kInvalidValue
    else if NOT checkAndCacheTxSetValid(
               txSet, lcl, closeTimeOffset):
      → kInvalidValue
    else:
      → kFullyValidatedValue
  else:
    → validatePastOrFutureValue(slotIndex, b, lcl)
```

**Calls**: `checkCloseTime`, `checkAndCacheTxSetValid`, `validatePastOrFutureValue`

---

### validateValue

```
validateValue(slotIndex, value, nomination):
  ASSERT: threadIsMain()

  b = deserialize StellarValue from value
  GUARD deserialization fails → kInvalidValue

  GUARD b.ext.v != STELLAR_VALUE_SIGNED
    → kInvalidValue

  GUARD NOT herder.verifyStellarValueSignature(b)
    → kInvalidValue

  res = validateValueAgainstLocalState(
    slotIndex, b, nomination)

  if res != kInvalidValue:
    "check upgrades"
    lastUpgradeType = LEDGER_UPGRADE_VERSION
    for i = 0 to b.upgrades.size - 1:
      GUARD res == kInvalidValue → break
      GUARD NOT upgrades.isValid(
        b.upgrades[i], thisUpgradeType, nomination)
        → res = kInvalidValue
      GUARD i != 0 AND lastUpgradeType >= thisUpgradeType
        → res = kInvalidValue
        NOTE: "upgrades must be in strictly increasing
               type order"
      lastUpgradeType = thisUpgradeType

  if res: increment valueValid
  else: increment valueInvalid
  → res
```

**Calls**: `validateValueAgainstLocalState`, `Upgrades::isValid`
REF: Upgrades::isValid

---

### extractValidValue

```
extractValidValue(slotIndex, value):
  b = deserialize StellarValue from value
  GUARD deserialization fails → null

  if validateValueAgainstLocalState(
       slotIndex, b, true) == kFullyValidatedValue:
    "remove the upgrade steps we don't like"
    for each upgrade in b.upgrades:
      if NOT upgrades.isValid(
           upgrade, thisUpgradeType, true):
        remove upgrade from b.upgrades

    → wrapStellarValue(b)

  → null
```

**Calls**: `validateValueAgainstLocalState`, `Upgrades::isValid`, `wrapStellarValue`

---

### Helper: compareTxSets

"returns true if l < r"

```
compareTxSets(l, r, lh, rh, lEncodedSize,
              rEncodedSize, header, s):
  lSize = l.size(header)
  rSize = r.size(header)
  if lSize != rSize:
    → lSize < rSize

  @version(>= SOROBAN_PROTOCOL_VERSION):
    lBids = l.getTotalInclusionFees()
    rBids = r.getTotalInclusionFees()
    if lBids != rBids:
      → lBids < rBids

  @version(>= 11):
    lFee = l.getTotalFees(header)
    rFee = r.getTotalFees(header)
    if lFee != rFee:
      → lFee < rFee

  @version(>= SOROBAN_PROTOCOL_VERSION):
    if lEncodedSize != rEncodedSize:
      "Look for the smallest encoded size"
      → lEncodedSize > rEncodedSize

  → lessThanXored(lh, rh, s)
```

---

### combineCandidates

```
combineCandidates(slotIndex, candidates):
  increment combinedCandidates metric

  upgrades = {}  // type → LedgerUpgrade
  ASSERT: NOT ledgerManager.isApplying
  ASSERT: threadIsMain()
  lcl = lastClosedLedgerHeader
  candidatesHash = zero

  candidateValues = []
  for each c in candidates:
    sv = deserialize StellarValue from c.value
    candidatesHash ^= sha256(c.value)

    for each upgrade in sv.upgrades:
      lupgrade = deserialize LedgerUpgrade
      if lupgrade.type not in upgrades:
        upgrades[lupgrade.type] = lupgrade
      else:
        "merge by type, picking max/largest"
        switch lupgrade.type:
          VERSION:
            pick highest newLedgerVersion
          BASE_FEE:
            pick max newBaseFee
          MAX_TX_SET_SIZE:
            pick max newMaxTxSetSize
          BASE_RESERVE:
            pick max newBaseReserve
          FLAGS:
            pick max newFlags
          CONFIG:
            pick largest contractID,
            then largest contentHash
          MAX_SOROBAN_TX_SET_SIZE:
            pick max newMaxSorobanTxSetSize

  "take the txSet with biggest size, highest
   xored hash that we have"
  highest = null
  for each sv in candidateValues:
    cTxSet = pendingEnvelopes.getTxSet(sv.txSetHash)
    ASSERT: cTxSet exists
    cApplicable = cTxSet.prepareForApply(app, lcl)
    ASSERT: cApplicable exists
    if cTxSet.previousLedgerHash == lcl.hash:
      if highest is null
         OR compareTxSets(highestApplicable,
              cApplicable, highest.txSetHash,
              sv.txSetHash, highestTxSet.encodedSize,
              cTxSet.encodedSize, lcl.header,
              candidatesHash):
        highest = sv
        highestTxSet = cTxSet
        highestApplicable = cApplicable

  GUARD highest is null → error "No highest candidate"

  comp = highest
  comp.upgrades = []
  for each (type, upgrade) in upgrades:
    comp.upgrades.append(serialize(upgrade))

  → wrapStellarValue(comp)
```

**Calls**: `compareTxSets`, `PendingEnvelopes::getTxSet`, `TxSetXDRFrame::prepareForApply`, `wrapStellarValue`

---

### toStellarValue

```
toStellarValue(v, out sv):
  sv = deserialize StellarValue from v
  GUARD deserialization fails → false
  → true
```

---

### valueExternalized

```
valueExternalized(slotIndex, value):
  "cancel all timers below this slot"
  erase all scpTimers where slot <= slotIndex

  b = deserialize StellarValue from value
  GUARD deserialization fails → abort()

  "externalize may trigger on older slots:
   when instance starts up or getting back in sync"
  isLatestSlot =
    slotIndex > herder.trackingConsensusLedgerIndex

  if isLatestSlot:
    "log information from older ledger"
    if slotIndex > 2:
      logQuorumInformationAndUpdateMetrics(
        slotIndex - 2)

    if currentValue exists:
      "stop nomination"
      scp.stopNomination(ledgerSeqNominating)
      currentValue = null

    if NOT herder.isTracking:
      stateChanged()

    herder.setTrackingSCPState(slotIndex, b, true)

    "record lag"
    recordSCPExternalizeEvent(
      slotIndex, scp.localNodeID, false)
    recordSCPExecutionMetrics(slotIndex)
    herder.valueExternalized(
      slotIndex, b, isLatestSlot)

    "update externalize time so that we don't include
     time spent in herder.valueExternalized"
    recordSCPExternalizeEvent(
      slotIndex, scp.localNodeID, true)
  else:
    herder.valueExternalized(
      slotIndex, b, isLatestSlot)
```

**Calls**: `logQuorumInformationAndUpdateMetrics`, `SCP::stopNomination`, `stateChanged`, `recordSCPExternalizeEvent`, `recordSCPExecutionMetrics`, `HerderImpl::valueExternalized`
REF: HerderImpl::valueExternalized

---

### logQuorumInformationAndUpdateMetrics

```
logQuorumInformationAndUpdateMetrics(index):
  v = herder.getJsonQuorumInfo(
    scp.localNodeID, true, false, index)

  referencedValues = {}
  collectReferencedHashes = fn(envelope):
    for each hash in getTxSetHashes(envelope):
      referencedValues.insert(hash)
    → true

  scp.processCurrentState(
    index, collectReferencedHashes, forceSelf=true)
  if referencedValues not empty:
    update uniqueValues histogram

  "Set mMissingNodes to the intersection of itself
   and the set of any nodes missing in latest slots"
  missing = scp.getMissingNodes(
    scp.localNodeID, index)
  prevMissing = move(missingNodes)
  missingNodes = intersection(missing, prevMissing)
```

**Calls**: `SCP::processCurrentState`, `SCP::getMissingNodes`

---

### nominate

```
nominate(slotIndex, value, proposedSet,
         previousValue):
  currentValue = wrapStellarValue(value)
  ledgerSeqNominating = slotIndex

  prevValue = serialize(previousValue)
  scp.nominate(slotIndex, currentValue, prevValue)
```

**Calls**: `SCP::nominate`, `wrapStellarValue`

---

### getQSet

```
getQSet(qSetHash):
  → pendingEnvelopes.getQSet(qSetHash)
```

---

### timerCallbackWrapper

```
timerCallbackWrapper(slotIndex, timerID, cb):
  "reschedule timers for future slots when tracking"
  if herder.isTracking
     AND herder.nextConsensusLedgerIndex != slotIndex:
    setupTimer(slotIndex, timerID, 1 second,
      bind(timerCallbackWrapper,
           slotIndex, timerID, cb))
  else:
    timing = scpExecutionTimes[slotIndex]
    if timing exists:
      if timerID == BALLOT_PROTOCOL_TIMER:
        "Timeout between first prepare and externalize"
        timing.prepareTimeoutCount++
      else:
        if NOT timing.prepareStart:
          "Timeout between nominate and first prepare"
          timing.nominationTimeoutCount++
    cb()
```

**Calls**: `setupTimer`

---

### setupTimer

```
setupTimer(slotIndex, timerID, timeout, cb):
  "don't setup timers for old slots"
  GUARD slotIndex
    <= herder.trackingConsensusLedgerIndex
    → erase scpTimers[slotIndex], return

  timer = scpTimers[slotIndex][timerID]
  if timer not exists:
    timer = new VirtualTimer

  timer.cancel()
  if cb exists:
    timer.expiresFromNow(timeout)
    timer.asyncWait(
      bind(timerCallbackWrapper,
           slotIndex, timerID, cb))
```

---

### stopTimer

```
stopTimer(slotIndex, timerID):
  timers = scpTimers[slotIndex]
  GUARD timers not found → return
  timer = timers[timerID]
  if timer exists:
    timer.cancel()
```

---

### computeTimeout

```
computeTimeout(roundNumber, isNomination):
  ASSERT: roundNumber > 0

  "Before p23, straight linear timeout
   starting at 1 second, capping at MAX_TIMEOUT_MS"
  initialTimeoutMS = 1000
  incrementMS = 1000

  @version(>= 23):
    networkConfig = lastClosedSorobanNetworkConfig
    if isNomination:
      initialTimeoutMS =
        networkConfig.nominationTimeoutInitialMs
      incrementMS =
        networkConfig.nominationTimeoutIncrementMs
    else:
      initialTimeoutMS =
        networkConfig.ballotTimeoutInitialMs
      incrementMS =
        networkConfig.ballotTimeoutIncrementMs

  timeoutMS = initialTimeoutMS
              + (roundNumber - 1) * incrementMS
  if timeoutMS > MAX_TIMEOUT_MS:
    timeoutMS = MAX_TIMEOUT_MS
  → timeoutMS milliseconds
```

---

### startedBallotProtocol

```
startedBallotProtocol(slotIndex, ballot):
  recordSCPEvent(slotIndex, isNomination=false)
```

---

### recordSCPEvent

```
recordSCPEvent(slotIndex, isNomination):
  timing = scpExecutionTimes[slotIndex]
  start = clock.now

  if isNomination:
    timing.nominationStart = start
  else:
    timing.prepareStart = start
```

---

### recordSCPExternalizeEvent

```
recordSCPExternalizeEvent(slotIndex, id,
                          forceUpdateSelf):
  timing = scpExecutionTimes[slotIndex]
  now = clock.now

  if NOT timing.firstExternalize:
    timing.firstExternalize = now

  if id == scp.localNodeID:
    if NOT timing.selfExternalize:
      recordLogTiming(timing.firstExternalize, now,
        firstToSelfExternalizeLag,
        "first to self externalize lag",
        threshold=0, slotIndex)
      update survey SCP first-to-self histogram

    if NOT timing.selfExternalize
       OR forceUpdateSelf:
      timing.selfExternalize = now
  else:
    "Record externalize delay"
    if timing.selfExternalize:
      recordLogTiming(timing.selfExternalize, now,
        selfToOthersExternalizeLag,
        "self to {id} externalize lag",
        threshold=0, slotIndex)
      update survey SCP self-to-other histogram

    "Record lag for other nodes"
    recordLogTiming(timing.firstExternalize, now,
      qSetLag[id],
      "first to {id} externalize lag",
      threshold=0, slotIndex)
```

**Calls**: `recordLogTiming`

---

### recordLogTiming

```
recordLogTiming(start, end, timer, logStr,
                threshold, slotIndex):
  delta = end - start (nanoseconds)
  if delta >= threshold:
    timer.update(delta)
```

---

### recordSCPExecutionMetrics

```
recordSCPExecutionMetrics(slotIndex):
  externalizeStart = clock.now

  "Use threshold of 0 for single node"
  isSingleNode = qset.innerSets is empty
    AND qset.validators.size == 1
    AND qset.validators[0] == scp.localNodeID
  threshold = 0 if isSingleNode
              else TIMERS_THRESHOLD_NANOSEC

  timing = scpExecutionTimes[slotIndex]
  GUARD timing not found → return

  update nominateTimeout histogram
  update prepareTimeout histogram

  "Compute nomination time"
  if timing.nominationStart AND timing.prepareStart:
    recordLogTiming(timing.nominationStart,
      timing.prepareStart,
      nominateToPrepare, "Nominate",
      threshold, slotIndex)

  "Compute prepare time"
  "The threshold here acts as a filter to coarsely
   exclude from metric-recording events that occur
   too close together. This happens when the current
   node is not actually keeping up with consensus"
  if timing.prepareStart:
    recordLogTiming(timing.prepareStart,
      externalizeStart,
      prepareToExternalize, "Prepare",
      threshold, slotIndex)
```

**Calls**: `recordLogTiming`

---

### purgeSlots

```
purgeSlots(maxSlotIndex, slotToKeep):
  "Clean up timings map"
  for each (slot, timing) in scpExecutionTimes:
    if slot < maxSlotIndex AND slot != slotToKeep:
      erase timing

  scp.purgeSlots(maxSlotIndex, slotToKeep)
```

**Calls**: `SCP::purgeSlots`

---

### clearSCPExecutionEvents

```
clearSCPExecutionEvents():
  scpExecutionTimes.clear()
```

---

### getPrepareStart

```
getPrepareStart(slotIndex):
  timing = scpExecutionTimes[slotIndex]
  if timing exists:
    → timing.prepareStart
  → null
```

---

### getQsetLagInfo

```
getQsetLagInfo(summary, fullKeys):
  totalLag = 0
  numNodes = 0

  qSet = scp.getLocalQuorumSet
  for each node in qSet (all nodes):
    lag = getExternalizeLag(node)
    if lag > 0:
      if NOT summary:
        ret[toStrKey(node)] = lag
      else:
        totalLag += lag
        numNodes++

  if summary AND numNodes > 0:
    ret = totalLag / numNodes

  → ret
```

**Calls**: `getExternalizeLag`

---

### getMaybeDeadNodes

```
getMaybeDeadNodes(fullKeys):
  result = []
  for each node in deadNodes:
    result.append(config.toStrKey(node, fullKeys))
  → result
```

---

### startCheckForDeadNodesInterval

```
startCheckForDeadNodesInterval():
  deadNodes = move(missingNodes)
  missingNodes = all nodes in local quorum set
```

---

### getExternalizeLag

```
getExternalizeLag(id):
  n = qSetLag[id]
  GUARD n not found → 0.0
  → n.snapshot.75thPercentile
```

---

### wrapValue

```
wrapValue(val):
  sv = toStellarValue(val)
  GUARD failed → error "invalid value"
  → new SCPHerderValueWrapper(sv, val, herder)
```

---

### wrapStellarValue

```
wrapStellarValue(sv):
  val = serialize(sv)
  → new SCPHerderValueWrapper(sv, val, herder)
```

---

### cacheValidTxSet

```
cacheValidTxSet(txSet, lcl, closeTimeOffset):
  key = (lcl.hash, txSet.contentsHash,
         closeTimeOffset, closeTimeOffset)
  cached = txSetValidCache.get(key)
  if cached is null:
    txSetValidCache.put(key, true)
  else:
    GUARD NOT cached
      → error "Inconsistent txSet validity"
```

---

### checkAndCacheTxSetValid

```
checkAndCacheTxSetValid(txSet, lcl,
                        closeTimeOffset):
  key = (lcl.hash, txSet.contentsHash,
         closeTimeOffset, closeTimeOffset)

  cached = txSetValidCache.get(key)
  if cached is null:
    "Only validate tx sets nominated for current
     ledger state"
    applicableTxSet = null
    if txSet.previousLedgerHash == lcl.hash:
      applicableTxSet = txSet.prepareForApply(
        app, lcl.header)

    res = true
    if applicableTxSet is null:
      res = false
    else:
      res = applicableTxSet.checkValid(
        app, closeTimeOffset, closeTimeOffset)

    txSetValidCache.put(key, res)
    → res
  else:
    → cached
```

**Calls**: `TxSetXDRFrame::prepareForApply`, `ApplicableTxSetFrame::checkValid`

---

### getNodeWeight

```
getNodeWeight(nodeID, qset, isLocalNode):
  ASSERT: NOT ledgerManager.isApplying

  unsupportedProtocol = @version(
    < APPLICATION_SPECIFIC_NOMINATION_LEADER_ELECTION)

  "Fall back on old weight algorithm if:
   1. Network has not upgraded
   2. Node uses manual quorum set configuration
   3. FORCE_OLD_STYLE_LEADER_ELECTION flag set"
  if unsupportedProtocol
     OR NOT config.VALIDATOR_WEIGHT_CONFIG
     OR config.FORCE_OLD_STYLE_LEADER_ELECTION:
    → SCPDriver.getNodeWeight(nodeID, qset,
                              isLocalNode)

  vwc = config.VALIDATOR_WEIGHT_CONFIG
  entry = vwc.validatorEntries[nodeID]
  GUARD entry not found
    → error "Validator entry not found"

  homeDomainSize =
    vwc.homeDomainSizes[entry.homeDomain]
  GUARD homeDomainSize not found
    → error "Home domain size not found"

  qualityWeight =
    vwc.qualityWeights[entry.quality]
  GUARD qualityWeight not found
    → error "Quality weight not found"

  "Node's weight is its quality's weight divided
   by the number of nodes in its home domain"
  ASSERT: homeDomainSize > 0
  → qualityWeight / homeDomainSize
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1300  | ~480       |
| Functions     | 33     | 33         |
