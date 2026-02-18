## Pseudocode: stellar-core/src/herder/PendingEnvelopes.cpp

Manages the lifecycle of SCP envelopes as they are received, fetched,
validated, and processed. Tracks fetching state for quorum sets and
transaction sets referenced by envelopes. Maintains LRU caches for
known qsets and txsets, a quorum tracker for filtering non-quorum
nodes, and per-slot cost accounting for validator bandwidth usage.

CONST QSET_CACHE_SIZE = 10000
CONST TXSET_CACHE_SIZE = 10000

STATE_MACHINE: Envelope Lifecycle
  STATES: [Fetching, Ready, Processed, Discarded]
  TRANSITIONS:
    (new)     -> Fetching:  on recvSCPEnvelope, deps missing
    Fetching  -> Ready:     on recvSCPEnvelope, fully fetched
    Ready     -> Processed: after SCP processes it
    (any)     -> Discarded: on discardSCPEnvelope

---

### PendingEnvelopes (constructor)

```
PendingEnvelopes(app, herder):
  mApp = app
  mHerder = herder
  mQsetCache = LRU cache of QSET_CACHE_SIZE
  mTxSetFetcher = ItemFetcher(app,
    fetch_fn = peer.sendGetTxSet(hash))
  mQuorumSetFetcher = ItemFetcher(app,
    fetch_fn = peer.sendGetQuorumSet(hash))
  mTxSetCache = LRU cache of TXSET_CACHE_SIZE
  mValueSizeCache = LRU cache of
    TXSET_CACHE_SIZE + QSET_CACHE_SIZE
  mRebuildQuorum = true
  mQuorumTracker = QuorumTracker(
    local node public key)
```

### peerDoesntHave

```
peerDoesntHave(type, itemID, peer):
  "Treat TX_SET and GENERALIZED_TX_SET the same:
   sending node may have the type wrong depending
   on protocol version"
  if type is TX_SET or GENERALIZED_TX_SET:
    mTxSetFetcher.doesntHave(itemID, peer)
  else if type is SCP_QUORUMSET:
    mQuorumSetFetcher.doesntHave(itemID, peer)
```

### getKnownQSet

```
getKnownQSet(hash, touch):
  res = mKnownQSets[hash] (weak ref lookup)

  "Refresh the cache for this key"
  if res exists and touch:
    mQsetCache.put(hash, res)
  -> res
```

### putQSet

```
putQSet(qSetHash, qSet):
  ASSERT: isQuorumSetSane(qSet)
  res = getKnownQSet(qSetHash, true)
  if res is null:
    res = new SCPQuorumSet(qSet)
    mKnownQSets[qSetHash] = res
    mQsetCache.put(qSetHash, res)
  -> res
```

**Calls**: `getKnownQSet`, `isQuorumSetSane`  
REF: QuorumSetUtils::isQuorumSetSane

### addSCPQuorumSet

```
addSCPQuorumSet(hash, q):
  putQSet(hash, q)
  mQuorumSetFetcher.recv(hash, mFetchQsetTimer)
```

**Calls**: `putQSet`

### recvSCPQuorumSet

```
recvSCPQuorumSet(hash, q):
  lastSeenSlotIndex =
    mQuorumSetFetcher.getLastSeenSlotIndex(hash)
  GUARD lastSeenSlotIndex == 0    -> false

  if isQuorumSetSane(q):
    addSCPQuorumSet(hash, q)
  else:
    discardSCPEnvelopesWithQSet(hash)
  -> result of sanity check
```

**Calls**: `addSCPQuorumSet`, `discardSCPEnvelopesWithQSet`, `isQuorumSetSane`

### discardSCPEnvelopesWithQSet

```
discardSCPEnvelopesWithQSet(hash):
  envelopes = mQuorumSetFetcher.fetchingFor(hash)
  for each envelope in envelopes:
    discardSCPEnvelope(envelope)
```

**Calls**: `discardSCPEnvelope`

### updateMetrics

```
updateMetrics():
  processed = 0, discarded = 0
  fetching = 0, ready = 0

  for each slot in mEnvelopes:
    processed += slot.mProcessedEnvelopes.size()
    discarded += slot.mDiscardedEnvelopes.size()
    fetching  += slot.mFetchingEnvelopes.size()
    ready     += slot.mReadyEnvelopes.size()

  MUTATE mProcessedCount = processed
  MUTATE mDiscardedCount = discarded
  MUTATE mFetchingCount  = fetching
  MUTATE mReadyCount     = ready
```

### putTxSet

```
putTxSet(hash, slot, txset):
  res = getKnownTxSet(hash, slot, true)
  if res is null:
    res = txset
    mKnownTxSets[hash] = res
    mTxSetCache.put(hash, (slot, res))
  -> res
```

**Calls**: `getKnownTxSet`

### getKnownTxSet

"Tries to find a txset in memory; setting touch
 also touches the LRU, extending lifetime and
 updating slot number to a greater value if needed."

```
getKnownTxSet(hash, slot, touch):
  ASSERT: touch or slot == 0
  res = mKnownTxSets[hash] (weak ref lookup)

  "Refresh cache for this key"
  if res exists and touch:
    update = true
    if mTxSetCache.exists(hash):
      update = (slot > cached slot)
    if update:
      mTxSetCache.put(hash, (slot, res))
  -> res
```

### addTxSet

```
addTxSet(hash, lastSeenSlotIndex, txset):
  putTxSet(hash, lastSeenSlotIndex, txset)
  mTxSetFetcher.recv(hash, mFetchTxSetTimer)
```

**Calls**: `putTxSet`

### recvTxSet

```
recvTxSet(hash, txset):
  lastSeenSlotIndex =
    mTxSetFetcher.getLastSeenSlotIndex(hash)
  GUARD lastSeenSlotIndex == 0    -> false

  addTxSet(hash, lastSeenSlotIndex, txset)
  -> true
```

**Calls**: `addTxSet`

### isNodeDefinitelyInQuorum

```
isNodeDefinitelyInQuorum(node):
  if mRebuildQuorum:
    rebuildQuorumTrackerState()
    mRebuildQuorum = false
  -> mQuorumTracker.isNodeDefinitelyInQuorum(node)
```

**Calls**: `rebuildQuorumTrackerState`  
REF: QuorumTracker::isNodeDefinitelyInQuorum

---

### recvSCPEnvelope

"Called from Peer and when an ItemTracker completes."

```
recvSCPEnvelope(envelope):
  nodeID = envelope.statement.nodeID

  GUARD not isNodeDefinitelyInQuorum(nodeID)
    -> ENVELOPE_STATUS_DISCARDED

  values = getStellarValues(envelope.statement)
  GUARD any value not STELLAR_VALUE_SIGNED
    -> ENVELOPE_STATUS_DISCARDED

  GUARD isDiscarded(envelope)
    -> ENVELOPE_STATUS_DISCARDED

  touchFetchCache(envelope)

  envs = mEnvelopes[envelope.slotIndex]
  fetchIt = envs.mFetchingEnvelopes.find(envelope)

  if fetchIt not found:
    if envelope in envs.mProcessedEnvelopes:
      -> ENVELOPE_STATUS_PROCESSED
    else:
      "New envelope: insert into fetching set"
      fetchIt = envs.mFetchingEnvelopes.insert(
        (envelope, now))
      startFetch(envelope)
      updateMetrics()

  "Check if we are done fetching"
  if isFullyFetched(envelope):
    duration = now - fetchIt.timestamp
    MUTATE mFetchDuration.Update(duration)

    "Move from fetching to processed"
    envs.mProcessedEnvelopes.insert(envelope)
    envs.mFetchingEnvelopes.erase(fetchIt)

    envelopeReady(envelope)
    updateMetrics()
    -> ENVELOPE_STATUS_READY
  else:
    "Keep waiting, refresh fetchers"
    startFetch(envelope)

  -> ENVELOPE_STATUS_FETCHING
```

**Calls**: `isNodeDefinitelyInQuorum`, `isDiscarded`, `touchFetchCache`, `startFetch`, `isFullyFetched`, `envelopeReady`, `updateMetrics`

### discardSCPEnvelope

```
discardSCPEnvelope(envelope):
  envs = mEnvelopes[envelope.slotIndex]
  inserted = envs.mDiscardedEnvelopes.insert(
    envelope)
  GUARD not inserted (already discarded)  -> return

  envs.mFetchingEnvelopes.erase(envelope)
  stopFetch(envelope)
  updateMetrics()
```

**Calls**: `stopFetch`, `updateMetrics`

### isDiscarded

```
isDiscarded(envelope):
  envs = mEnvelopes.find(envelope.slotIndex)
  GUARD envs not found    -> false
  -> envelope in envs.mDiscardedEnvelopes
```

### cleanKnownData

```
cleanKnownData():
  "Remove expired weak references from known qsets"
  for each entry in mKnownQSets:
    if entry.expired():
      erase entry

  "Remove expired weak references from known txsets"
  for each entry in mKnownTxSets:
    if entry.expired():
      erase entry
```

### recordReceivedCost

```
recordReceivedCost(env):
  GUARD not mQuorumTracker
    .isNodeDefinitelyInQuorum(env.nodeID)
    -> return

  totalReceivedBytes = xdr_size(env)

  "Sum up tx set sizes for all values"
  for each value in getStellarValues(env):
    txSetSize = 0
    if mValueSizeCache.exists(value.txSetHash):
      txSetSize = mValueSizeCache.get(
        value.txSetHash)
    else:
      txSetPtr = getTxSet(value.txSetHash)
      if txSetPtr exists:
        txSetSize = txSetPtr.encodedSize()
        mValueSizeCache.put(
          value.txSetHash, txSetSize)
    totalReceivedBytes += txSetSize

  "Add quorum set size"
  qSetHash = getCompanionQuorumSetHash(env)
  qSetSize = 0
  if mValueSizeCache.exists(qSetHash):
    qSetSize = mValueSizeCache.get(qSetHash)
  else:
    qSetPtr = getQSet(qSetHash)
    if qSetPtr exists:
      qSetSize = xdr_size(qSetPtr)
      mValueSizeCache.put(qSetHash, qSetSize)
  totalReceivedBytes += qSetSize

  "Attribute cost to closest validators"
  if totalReceivedBytes > 0:
    tracked = mQuorumTracker
      .findClosestValidators(env.nodeID)
    cost = mEnvelopes[env.slotIndex].mReceivedCost
    for each t in tracked:
      MUTATE cost[t] += totalReceivedBytes
```

**Calls**: `getTxSet`, `getQSet`, `findClosestValidators`  
REF: QuorumTracker::findClosestValidators

### envelopeReady

"Envelope has been fetched completely but SCP has
 not done any validation on values yet."

```
envelopeReady(envelope):
  slot = envelope.statement.slotIndex

  "Record cost regardless of validation status"
  recordReceivedCost(envelope)

  "Broadcast the envelope to overlay"
  msg = new StellarMessage(SCP_MESSAGE, envelope)
  mApp.getOverlayManager().broadcastMessage(msg)

  "Queue as ready for SCP processing"
  envW = mHerder.getHerderSCPDriver()
    .wrapEnvelope(envelope)
  mEnvelopes[slot].mReadyEnvelopes.append(envW)
```

**Calls**: `recordReceivedCost`, `broadcastMessage`, `wrapEnvelope`

### isFullyFetched

```
isFullyFetched(envelope):
  GUARD not getKnownQSet(
    getCompanionQuorumSetHash(envelope))
    -> false

  txSetHashes = getTxSetHashes(envelope)
  -> all txSetHashes have known txsets
```

**Calls**: `getKnownQSet`, `getKnownTxSet`

### startFetch

```
startFetch(envelope):
  h = getCompanionQuorumSetHash(envelope)
  needSomething = false

  if not getKnownQSet(h):
    mQuorumSetFetcher.fetch(h, envelope)
    needSomething = true

  for each txSetHash in getTxSetHashes(envelope):
    if not getKnownTxSet(txSetHash):
      mTxSetFetcher.fetch(txSetHash, envelope)
      needSomething = true
```

**Calls**: `getKnownQSet`, `getKnownTxSet`

### stopFetch

```
stopFetch(envelope):
  h = getCompanionQuorumSetHash(envelope)
  mQuorumSetFetcher.stopFetch(h, envelope)

  for each txSetHash in getTxSetHashes(envelope):
    mTxSetFetcher.stopFetch(txSetHash, envelope)
```

### touchFetchCache

```
touchFetchCache(envelope):
  qsetHash = getCompanionQuorumSetHash(envelope)
  getKnownQSet(qsetHash, touch=true)

  for each h in getTxSetHashes(envelope):
    getKnownTxSet(h, envelope.slotIndex, touch=true)
```

### pop

```
pop(slotIndex):
  for each slot in mEnvelopes
      where slot.index <= slotIndex:
    readyList = slot.mReadyEnvelopes
    if readyList is not empty:
      ret = readyList.pop_back()
      updateMetrics()
      -> ret
  -> null
```

### readySlots

```
readySlots():
  result = []
  for each (slotIndex, slotData) in mEnvelopes:
    if slotData.mReadyEnvelopes is not empty:
      result.append(slotIndex)
  -> result
```

### eraseBelow

```
eraseBelow(slotIndex, slotToKeep):
  stopAllBelow(slotIndex, slotToKeep)

  "Report cost only for highest purged slot"
  reportCostOutliersForSlot(slotIndex - 1, true)

  for each slot in mEnvelopes:
    if slot.index < slotIndex:
      if slot.index == slotToKeep:
        skip
      else:
        erase slot
    else:
      break

  "Purge txset cache entries below slotIndex"
  "0 is special: data loaded from database"
  mTxSetCache.erase_if(
    i.slot != 0 and i.slot < slotIndex
    and i.slot != slotToKeep)

  cleanKnownData()
  updateMetrics()
```

**Calls**: `stopAllBelow`, `reportCostOutliersForSlot`, `cleanKnownData`, `updateMetrics`

### stopAllBelow

```
stopAllBelow(slotIndex, slotToKeep):
  "Record cost for envelopes still fetching
   before purging slots"
  for each slot in mEnvelopes
      where slot.index < slotIndex:
    if slot.index == slotToKeep:
      continue
    for each env in slot.mFetchingEnvelopes:
      recordReceivedCost(env)

  mTxSetFetcher.stopFetchingBelow(
    slotIndex, slotToKeep)
  mQuorumSetFetcher.stopFetchingBelow(
    slotIndex, slotToKeep)
```

**Calls**: `recordReceivedCost`

### forceRebuildQuorum

```
forceRebuildQuorum():
  mRebuildQuorum = true
```

### getTxSet

```
getTxSet(hash):
  -> getKnownTxSet(hash, slot=0, touch=false)
```

### getQSet

```
getQSet(hash):
  qset = getKnownQSet(hash, touch=false)
  if qset exists:
    -> qset

  "Not known: try to find it elsewhere"
  if hash == local node quorum set hash:
    qset = local quorum set
  else:
    qset = HerderPersistence::getQuorumSet(
      db, hash)

  if qset exists:
    qset = putQSet(hash, qset)
  -> qset
```

**Calls**: `getKnownQSet`, `putQSet`  
REF: HerderPersistence::getQuorumSet

### rebuildQuorumTrackerState

"Rebuild quorum information using data sources
 starting with the freshest source."

```
rebuildQuorumTrackerState():
  mQuorumTracker.rebuild(lookup_fn):
    lookup_fn(id):
      if id == local node:
        -> getQSet(local node qset hash)
      else:
        msg = scp.getLatestMessage(id)
        if msg exists:
          h = getCompanionQuorumSetHash(msg)
          res = getQSet(h)
        if res is null:
          "Fall back to persisted data"
          h = HerderPersistence
            ::getNodeQuorumSet(db, id)
          if h exists:
            res = getQSet(h)
        -> res
```

**Calls**: `getQSet`  
REF: QuorumTracker::rebuild, HerderPersistence::getNodeQuorumSet

### getCurrentlyTrackedQuorum

```
getCurrentlyTrackedQuorum():
  -> mQuorumTracker.getQuorum()
```

### envelopeProcessed

```
envelopeProcessed(env):
  id = env.statement.nodeID
  h = getCompanionQuorumSetHash(env)
  qset = getQSet(h)

  if not mQuorumTracker.expand(id, qset):
    "Could not expand quorum, queue rebuild"
    mRebuildQuorum = true
```

**Calls**: `getQSet`  
REF: QuorumTracker::expand

### getCostPerValidator

```
getCostPerValidator(slotIndex):
  found = mEnvelopes.find(slotIndex)
  if found:
    -> found.mReceivedCost
  -> empty map
```

### Helper: shouldReportCostOutlier

```
shouldReportCostOutlier(possibleOutlierCost,
    expectedCost, ratioLimit):
  GUARD possibleOutlierCost <= 0
    or expectedCost <= 0    -> false
  -> possibleOutlierCost / expectedCost
     > ratioLimit
```

### reportCostOutliersForSlot

```
reportCostOutliersForSlot(slotIndex,
    updateMetricsFlag):
  CONST K_MEAN_NUM_CLUSTERS = 3
  CONST OUTLIER_COST_RATIO_LIMIT = 10

  tracked = getCostPerValidator(slotIndex)
  GUARD tracked is empty    -> return

  myValidatorsTrackedCost = []
  totalCost = 0

  for each (node, bytes) in tracked:
    if bytes > 0:
      myValidatorsTrackedCost.append(bytes)
      totalCost += bytes

  "Compare each node to others for this slot"
  NOTE: "do not include cost from self as it's
   much smaller and will likely skew the data"
  if myValidatorsTrackedCost.size() > 1:
    numClusters = min(
      myValidatorsTrackedCost.size(),
      K_MEAN_NUM_CLUSTERS)
    clusters = k_means(
      myValidatorsTrackedCost, numClusters)

    GUARD clusters empty or first <= 0
      -> return (with error log)

    smallestCluster = clusters.first()
    for each (node, bytes) in tracked:
      clusterToCompare = closest_cluster(
        bytes, clusters)
      if shouldReportCostOutlier(
          clusterToCompare, smallestCluster,
          OUTLIER_COST_RATIO_LIMIT):
        report node as outlier

  if updateMetricsFlag and totalCost > 0:
    mCostPerSlot.Update(totalCost)
```

**Calls**: `getCostPerValidator`, `k_means`, `closest_cluster`, `shouldReportCostOutlier`

### getJsonValidatorCost

```
getJsonValidatorCost(summary, fullKeys, index):
  res = empty json

  define computeTotalAndMaybeFillJson(res, slot):
    tracked = getCostPerValidator(slot)
    total = 0
    for each (node, bytes) in tracked:
      if not summary:
        res[slot][node_key] = bytes
      total += bytes
    -> total

  summaryTotal = 0
  if index == 0:
    "All slots"
    for each slot in mEnvelopes:
      summaryTotal += computeTotalAndMaybeFillJson(
        res, slot.index)
  else:
    summaryTotal = computeTotalAndMaybeFillJson(
      res, index)

  if summary:
    res = summaryTotal
  -> res
```

**Calls**: `getCostPerValidator`

### getJsonInfo

```
getJsonInfo(limit):
  res = empty json
  updateMetrics()

  iterate mEnvelopes in reverse, up to limit:
    if slot has fetching envelopes:
      add to res[slot]["fetching"]
    if slot has ready envelopes:
      add to res[slot]["pending"]
  -> res
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~997   | ~370       |
| Functions     | 30     | 30         |
