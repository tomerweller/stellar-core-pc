## Pseudocode: stellar-core/src/simulation/Simulation.cpp

Multi-node simulation framework for testing consensus and
overlay behavior. Supports three modes: virtual-clock
loopback, real-clock loopback, and TCP. Manages node
lifecycles, inter-node connections, and time advancement.

### Constructor

```
Simulation(mode, networkID, confGen, qSetAdjust):
  mVirtualClockMode = (mode != OVER_TCP)
  clock_type = mVirtualClockMode
    ? VIRTUAL_TIME : REAL_TIME
  mClock = VirtualClock(clock_type)
  mMode = mode
  mConfigCount = 0
  mConfigGen = confGen
  mQuorumSetAdjuster = qSetAdjust

  cfg = newConfig()
  "disable background overlay in virtual mode"
  cfg.BACKGROUND_OVERLAY_PROCESSING =
    cfg.BACKGROUND_OVERLAY_PROCESSING
    AND (mVirtualClockMode == REAL_TIME)

  mIdleApp = Application::create(mClock, cfg)
  mPeerMap[mIdleApp.config.PEER_PORT] = mIdleApp
```

### Destructor

```
~Simulation():
  "kills all connections"
  clear mLoopbackConnections

  for each (key, node) in mNodes:
    node.app.gracefulStop()
    crankUntil(node.app.clock.isStopped,
               timeout=20s)

  "destroy all nodes first"
  clear mNodes

  mIdleApp.gracefulStop()
  crankUntil(mIdleApp.clock.isStopped,
             timeout=20s)
```

### setCurrentVirtualTime

```
setCurrentVirtualTime(t):
  mClock.setCurrentVirtualTime(t)
  for each (key, node) in mNodes:
    node.clock.setCurrentVirtualTime(t)
```

### addNode

```
addNode(nodeKey, qSet, cfg2, newDB):
  cfg = cfg2 ? copy(cfg2) : newConfig()
  cfg.adjust()
  cfg.NODE_SEED = nodeKey
  cfg.MANUAL_CLOSE = false
  cfg.BACKGROUND_OVERLAY_PROCESSING =
    cfg.BACKGROUND_OVERLAY_PROCESSING
    AND (mVirtualClockMode == REAL_TIME)

  if mQuorumSetAdjuster:
    cfg.QUORUM_SET = mQuorumSetAdjuster(qSet)
  else:
    cfg.QUORUM_SET = qSet

  if mMode == OVER_TCP:
    cfg.RUN_STANDALONE = false

  clock = new VirtualClock(
    mVirtualClockMode ? VIRTUAL_TIME : REAL_TIME)
  if mVirtualClockMode:
    clock.setCurrentVirtualTime(mClock.now())

  if mMode == OVER_LOOPBACK:
    app = createTestApplication<Loopback>(
      clock, cfg, this, newDB)
  else:
    app = createTestApplication(clock, cfg, newDB)

  mNodes[nodeKey.publicKey] = Node{clock, app}
  mPeerMap[app.config.PEER_PORT] = weak(app)
  → app
```

### getNode

```
getNode(nodeID):
  → mNodes[nodeID].app
```

### getNodes

```
getNodes():
  result = []
  for each (key, node) in mNodes:
    result.append(node.app)
  → result
```

### getNodeIDs

```
getNodeIDs():
  result = []
  for each (key, node) in mNodes:
    result.append(key)
  → result
```

### removeNode

```
removeNode(id):
  it = mNodes.find(id)
  GUARD it == end         → (no-op)

  node = it.value
  mPeerMap.erase(node.app.config.PEER_PORT)
  mNodes.erase(it)
  node.app.gracefulStop()
  while node.clock.crank(false) > 0:
    pass
  if mMode == OVER_LOOPBACK:
    dropAllConnections(id)
```

### getAppFromPeerMap

```
getAppFromPeerMap(peerPort):
  ASSERT: mMode == OVER_LOOPBACK
  it = mPeerMap.find(peerPort)
  GUARD it == end         → null

  app = it.value.lock()
  → app or null
```

### dropAllConnections

```
dropAllConnections(id):
  if mMode == OVER_LOOPBACK:
    ASSERT: mPendingConnections is empty
    remove from mLoopbackConnections all c where
      c.acceptor.config.NODE_SEED.publicKey == id
      OR c.initiator.config.NODE_SEED.publicKey == id
  else:
    error "can only drop connections over loopback"
```

### addPendingConnection

```
addPendingConnection(initiator, acceptor):
  mPendingConnections.append((initiator, acceptor))
```

### addConnection

```
addConnection(initiator, acceptor):
  if mMode == OVER_LOOPBACK:
    addLoopbackConnection(initiator, acceptor)
  else:
    addTCPConnection(initiator, acceptor)
```

### dropConnection

```
dropConnection(initiator, acceptor):
  if mMode == OVER_LOOPBACK:
    dropLoopbackConnection(initiator, acceptor)
  else:
    iApp = mNodes[initiator].app
    if iApp:
      cAcceptor = mNodes[acceptor].app.config
      peer = iApp.overlayManager.getConnectedPeer(
        "127.0.0.1", cAcceptor.PEER_PORT)
      if peer:
        peer.drop("drop", WE_DROPPED_REMOTE)
```

### addLoopbackConnection

```
addLoopbackConnection(initiator, acceptor):
  if mNodes[initiator].app AND mNodes[acceptor].app:
    conn = new LoopbackPeerConnection(
      getNode(initiator), getNode(acceptor))
    mLoopbackConnections.append(conn)
```

### getLoopbackConnection

```
getLoopbackConnection(initiator, acceptor):
  find conn in mLoopbackConnections where
    conn.initiator.config.NODE_SEED.publicKey
      == initiator
    AND conn.acceptor.config.NODE_SEED.publicKey
      == acceptor
  → conn or null
```

### dropLoopbackConnection

```
dropLoopbackConnection(initiator, acceptor):
  find conn in mLoopbackConnections where
    conn.initiator.config.NODE_SEED.publicKey
      == initiator
    AND conn.acceptor.config.NODE_SEED.publicKey
      == acceptor
  if found:
    erase conn from mLoopbackConnections
```

### addTCPConnection

```
addTCPConnection(initiator, acceptor):
  GUARD mMode != OVER_TCP
    → error "Cannot add a TCP connection"
  from = getNode(initiator)
  to = getNode(acceptor)
  GUARD to.config.PEER_PORT == 0
    → error "PEER_PORT cannot be set to 0"
  address = ("127.0.0.1", to.config.PEER_PORT)
  from.overlayManager.connectTo(address)
```

### stopOverlayTick

```
stopOverlayTick():
  cancel(app):
    app.overlayManager.mTimer.cancel()

  cancel(mIdleApp)
  for each (key, node) in mNodes:
    cancel(node.app)
```

### getExpectedLedgerCloseTime

```
getExpectedLedgerCloseTime():
  if mNodes is empty:
    → TARGET_LEDGER_CLOSE_TIME_BEFORE_PROTOCOL_23

  "Pick arbitrary app"
  node = mNodes.first().app
  → node.ledgerManager.getExpectedLedgerCloseTime()
```

### startAllNodes

```
startAllNodes():
  for each (key, node) in mNodes:
    app = node.app
    if app.state == APP_CREATED_STATE:
      app.start()

  for each (initiator, acceptor) in mPendingConnections:
    addConnection(initiator, acceptor)
  clear mPendingConnections
```

### stopAllNodes

```
stopAllNodes():
  for each (key, node) in mNodes:
    node.app.gracefulStop()

  while crankAllNodes() > 0:
    pass
```

### crankNode

```
crankNode(id, timeout):
  p = mNodes[id]
  clock = p.clock
  app = p.app
  GUARD app.state == APP_CREATED_STATE
    → error "Can't crank node that is not started"

  quantumClicks = 0
  doneWithQuantum = false

  if mVirtualClockMode:
    "in virtual mode give at most a quantum timeslice"
    tp = min(clock.now() + quantum, timeout)
    quantumTimer.expires_at(tp)
  else:
    "real time: trigger what we missed"
    quantumTimer.expires_at(clock.now())

  quantumTimer.async_wait():
    doneWithQuantum = true
    quantumClicks++

  count = 0
  while not doneWithQuantum:
    count += clock.crank(false)

  "Update network survey phase"
  om = app.overlayManager
  om.surveyManager.updateSurveyPhase(
    om.inboundAuthenticatedPeers,
    om.outboundAuthenticatedPeers,
    app.config)

  → count - quantumClicks
```

### crankAllNodes

```
crankAllNodes(nbTicks):
  count = 0
  i = 0

  do:
    if mClock.ioContext.stopped:
      → 0

    hasNext = (mClock.next() != max_time)
    quantumClicks = 0

    if mVirtualClockMode:
      "advance main clock by quantum"
      mainQuantumTimer.expires_from_now(quantum)
      mainQuantumTimer.async_wait():
        quantumClicks++

    "run clock on all nodes until caught up"
    nextTime = mVirtualClockMode
      ? mClock.next() : mClock.now()

    do:
      appBehind = false
      for each (key, node) in mNodes:
        clock = node.clock
        if clock.ioContext.stopped:
          continue

        hasNext = hasNext
          OR (clock.next() != max_time)

        if mVirtualClockMode:
          appNow = clock.now()
          if appNow < nextTime:
            appBehind = true
          else if appNow >= nextTime:
            "node caught up, skip"
            continue

        crankNode(key, nextTime)
    while appBehind

    "let the main clock do its job"
    count += mClock.crank(false)

    "don't count quantum slices"
    count -= quantumClicks

    "a tick = work done, or real clock, or no event"
    if count OR not mVirtualClockMode OR not hasNext:
      i++
  while i < nbTicks

  → count
```

### haveAllExternalized

```
haveAllExternalized(num, maxSpread, validatorsOnly):
  min = UINT32_MAX
  max = 0
  for each (key, node) in mNodes:
    app = node.app
    if validatorsOnly
       AND not app.config.NODE_IS_VALIDATOR:
      continue
    n = app.ledgerManager.lastClosedLedgerNum
    if n < min: min = n
    if n > max: max = n

  if max - min > maxSpread:
    error "Too wide spread between nodes:
           {max}-{min} > {maxSpread}"

  → num <= min
```

### crankForAtMost

```
crankForAtMost(seconds, finalCrank):
  stop = false
  checkTimer.expires_from_now(seconds)
  checkTimer.async_wait():
    stop = true

  while not stop AND crankAllNodes() > 0:
    pass

  if finalCrank:
    stopAllNodes()
```

### crankForAtLeast

```
crankForAtLeast(seconds, finalCrank):
  stop = false
  checkTimer.expires_from_now(seconds)
  checkTimer.async_wait():
    stop = true

  while not stop:
    if crankAllNodes() == 0:
      "real time only"
      sleep(50ms)

  if finalCrank:
    stopAllNodes()
```

### crankUntil (predicate)

```
crankUntil(predicate, timeout, finalCrank):
  timedOut = false
  timeoutTimer.expires_from_now(timeout)

  done = false

  checkDone():
    if predicate():
      done = true
    else:
      checkTimer.expires_from_now(1s)
      checkTimer.async_wait(checkDone)

  timeoutTimer.async_wait():
    checkDone()
    timedOut = true

  "initial check, pre crank"
  "offset by 100us to avoid being too
   synchronized with apps"
  checkTimer.expires_from_now(100us)
  checkTimer.async_wait(checkDone)

  loop:
    if crankAllNodes() == 0:
      checkDone()
      sleep(1ms)
    if done:
      if finalCrank: stopAllNodes()
      return
    if timedOut:
      error "Simulation timed out"
```

### crankUntil (time_point)

```
crankUntil(timePoint, finalCrank):
  stop = false
  checkTimer.expires_at(timePoint)
  checkTimer.async_wait():
    stop = true

  while not stop:
    if crankAllNodes() == 0:
      sleep(50ms)

  if finalCrank:
    stopAllNodes()
```

### crankUntil (system_time_point)

```
crankUntil(systemTimePoint, finalCrank):
  → crankUntil(
      time_point(systemTimePoint.time_since_epoch),
      finalCrank)
```

### newConfig

```
newConfig():
  if mConfigGen:
    cfg = mConfigGen(mConfigCount++)
  else:
    cfg = getTestConfig(mConfigCount++)
    cfg.ARTIFICIALLY_ACCELERATE_TIME_FOR_TESTING = true
    cfg.TESTING_UPGRADE_LEDGER_PROTOCOL_VERSION =
      CURRENT_LEDGER_PROTOCOL_VERSION
  → cfg
```

### metricsSummary

```
metricsSummary(domain):
  registry = getNodes().first().metrics
  metrics = registry.getAllMetrics()
  out = stringstream

  reporter = ConsoleReporterWithSum(registry, out)
  for each (key, metric) in metrics:
    if domain == "" OR metric.domain() == domain:
      out << "Metric " << metric.domain << "."
           << metric.type << "." << metric.name
      metric.Process(reporter)

  → out.string()
```

### LoopbackOverlayManager::connectToImpl

```
connectToImpl(address, forceoutbound):
  currentConn = getConnectedPeer(address)
  if not currentConn
     OR (forceoutbound
         AND currentConn.role == REMOTE_CALLED_US):
    GUARD availableOutboundPendingSlots() <= 0
      → false
    peerManager.update(address, INCREASE)
    otherApp = app.sim.getAppFromPeerMap(
      address.port)
    GUARD not otherApp     → false
    res = LoopbackPeer::initiate(mApp, otherApp)
    → res.first.isConnectedForTesting()
  else:
    → false
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~780   | ~310       |
| Functions     | 27     | 27         |
