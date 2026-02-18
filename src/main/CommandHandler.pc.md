## Pseudocode: stellar-core/src/main/CommandHandler.cpp

HTTP command handler for stellar-core's admin interface.
Registers HTTP routes and dispatches to handler methods that
query or mutate application state. Includes test-only commands
guarded by BUILD_TESTS.

---

### Constructor

```
CommandHandler(app):
  if app.config.HTTP_PORT or
     app.config.HTTP_QUERY_PORT:
    if app.config.PUBLIC_HTTP_PORT:
      ipStr = "0.0.0.0"
    else:
      ipStr = "127.0.0.1"

    if app.config.HTTP_PORT:
      mServer = new http server(ipStr,
        HTTP_PORT, HTTP_MAX_CLIENT)

    if app.config.HTTP_QUERY_PORT:
      mQueryServer = new QueryServer(ipStr,
        HTTP_QUERY_PORT, HTTP_MAX_CLIENT,
        QUERY_THREAD_POOL_SIZE,
        bucketSnapshotManager)

  if not app.config.HTTP_PORT:
    "create server without listening"
    mServer = new http server(ioContext only)

  mServer.add404(fileNotFound)

  if config.MODE_STORES_HISTORY_MISC:
    addRoute("maintenance", maintenance)

  if not config.RUN_STANDALONE:
    addRoute("bans", bans)
    addRoute("connect", connect)
    addRoute("droppeer", dropPeer)
    addRoute("peers", peers)
    addRoute("quorum", quorum)
    addRoute("scp", scpInfo)
    addRoute("stopsurvey", stopSurvey)
    if not BUILD_TESTS:
      addRoute("getsurveyresult", getSurveyResult)
      addRoute("startsurveycollecting",
               startSurveyCollecting)
      addRoute("stopsurveycollecting",
               stopSurveyCollecting)
      addRoute("surveytopologytimesliced",
               surveyTopologyTimeSliced)
    addRoute("unban", unban)

  addRoute("clearmetrics", clearMetrics)
  addRoute("info", info)
  addRoute("ll", ll)
  addRoute("logrotate", logRotate)
  addRoute("manualclose", manualClose)
  addRoute("metrics", metrics)
  addRoute("tx", tx)
  addRoute("upgrades", upgrades)
  addRoute("dumpproposedsettings", dumpProposedSettings)
  addRoute("self-check", selfCheck)
  addRoute("sorobaninfo", sorobanInfo)

  if BUILD_TESTS:
    addRoute("generateload", generateLoad)
    addRoute("testacc", testAcc)
    addRoute("testtx", testTx)
    addRoute("toggleoverlayonlymode",
             toggleOverlayOnlyMode)
    addRoute("getsurveyresult", getSurveyResult)
    addRoute("startsurveycollecting",
             startSurveyCollecting)
    addRoute("stopsurveycollecting",
             stopSurveyCollecting)
    addRoute("surveytopologytimesliced",
             surveyTopologyTimeSliced)
```

---

### addRoute

```
addRoute(name, route):
  mServer.addRoute(name,
    → safeRouter(route, params, retStr))
```

---

### safeRouter

```
safeRouter(route, params, retStr):
  try:
    route(this, params, retStr)
  catch known exception:
    retStr = {"exception": e.message}
  catch unknown:
    retStr = {"exception": "generic"}
```

---

### ensureProtocolVersion (with args map)

```
ensureProtocolVersion(args, argName, minVer):
  if argName not in args:
    return
  ensureProtocolVersion(argName, minVer)
```

---

### ensureProtocolVersion (string variant)

```
ensureProtocolVersion(errString, minVer):
  lhhe = ledgerManager.lastClosedLedgerHeader
  @version(<minVer):
    ABORT "{errString} cannot be used before
           protocol v{minVer}"
```

---

### manualCmd

```
manualCmd(cmd):
  request.uri = cmd
  mServer.handle_request(request, reply)
  → reply.content
```

---

### fileNotFound

```
fileNotFound(params, retStr):
  retStr = HTML welcome page with link to docs
```

---

### Helper: parseOptionalParam

```
parseOptionalParam<T>(map, key):
  if key in map:
    parse map[key] into T
    GUARD parse fails → ABORT "Failed to parse"
    → Some(value)
  → None
```

---

### Helper: parseOptionalParamOrDefault

"If key exists and parses, return that value.
 If key doesn't exist, return defaultValue.
 Otherwise, throws an error."

```
parseOptionalParamOrDefault<T>(map, key, default):
  res = parseOptionalParam<T>(map, key)
  if res exists: → res
  → default
```

---

### Helper: parseOptionalParamOrDefault (bool specialization)

```
parseOptionalParamOrDefault<bool>(map, key, default):
  paramStr = parseOptionalParam<string>(map, key)
  if not paramStr: → default
  → paramStr == "true"
```

---

### Helper: parseRequiredParam

"Return a value only if the key exists and parses.
 Otherwise, throws an error."

```
parseRequiredParam<T>(map, key):
  res = parseOptionalParam<T>(map, key)
  GUARD res is None
    → ABORT "'{key}' argument is required!"
  → res
```

---

### manualClose

```
manualClose(params, retStr):
  parseParams(params, retMap)

  if retMap not empty and not RUN_STANDALONE:
    ABORT "manualclose accepts parameters only
           if RUN_STANDALONE=true"

  manualLedgerSeq = parseOptionalParam<u32>(
    retMap, "ledgerSeq")
  manualCloseTime = parseOptionalParam<TimePoint>(
    retMap, "closeTime")

  retStr = app.manualClose(
    manualLedgerSeq, manualCloseTime)
```

**Calls**: `Application::manualClose`

---

### peers

```
peers(params, retStr):
  parseParams(params, retMap)
  fullKeys = retMap["fullkeys"] == "true"
  compact = retMap["compact"] != "false"

  root["pending_peers"]["outbound"] =
    overlayManager.outboundPendingPeers
  root["pending_peers"]["inbound"] =
    overlayManager.inboundPendingPeers

  root["authenticated_peers"]["outbound"] =
    for each peer in outboundAuthenticatedPeers:
      peer.getJsonInfo(compact)
      peer["id"] = config.toStrKey(nodeID, fullKeys)
  root["authenticated_peers"]["inbound"] =
    (same for inbound)

  retStr = root.toStyledString()
```

**Calls**: `OverlayManager::getOutboundPendingPeers`, `OverlayManager::getInboundPendingPeers`, `OverlayManager::getOutboundAuthenticatedPeers`, `OverlayManager::getInboundAuthenticatedPeers`

---

### info

```
info(params, retStr):
  parseParams(params, retMap)
  retStr = app.getJsonInfo(
    retMap["compact"] == "false").toStyledString()
```

**Calls**: `Application::getJsonInfo`

---

### Helper: shouldEnable

```
shouldEnable(toEnable, name):
  "Enable individual metric name or a partition"
  if name.domain not in toEnable and
     name.ToString not in toEnable:
    → false
  → true
```

---

### metrics

```
metrics(params, retStr):
  parseParams(params, retMap)

  "Filter which metrics to report"
  if "enable" in retMap:
    split retMap["enable"] by comma into toEnable

  app.syncAllMetrics()

  if toEnable not empty:
    metricsToReport = {}
    for each m in app.metrics.getAllMetrics:
      if shouldEnable(toEnable, m.name):
        add m to metricsToReport
    retStr = JsonReporter(metricsToReport).Report()
  else:
    retStr = JsonReporter(allMetrics).Report()
```

**Calls**: `Application::syncAllMetrics`

---

### logRotate

```
logRotate(params, retStr):
  retStr = "Log rotate..."
  Logging.rotate()
```

---

### connect

```
connect(params, retStr):
  parseParams(params, retMap)
  peer = retMap["peer"]
  port = retMap["port"]
  if peer and port exist:
    addr = "{peer}:{port}"
    retStr = "Connect to: " + addr
    overlayManager.connectTo(
      PeerBareAddress.resolve(addr, app))
  else:
    retStr = "Must specify a peer and port:
              connect&peer=PEER&port=PORT"
```

**Calls**: `OverlayManager::connectTo`

---

### dropPeer

```
dropPeer(params, retStr):
  parseParams(params, retMap)
  peerId = retMap["node"]
  ban = retMap["ban"]

  if peerId exists:
    if herder.resolveNodeID(peerId, n):
      peers = overlayManager.authenticatedPeers
      if n in peers:
        peer.sendErrorAndDrop(ERR_MISC,
          "dropped by user")
        if ban == "1":
          retStr = "Drop and ban peer: "
          banManager.banNode(n)
        else:
          retStr = "Drop peer: "
        retStr += peerId
      else:
        retStr = "Peer {peerId} not found"
    else:
      retStr = "Peer {peerId} not found"
  else:
    retStr = "Must specify at least peer id:
              droppeer?node=NODE_ID"
```

**Calls**: `Herder::resolveNodeID`, `BanManager::banNode`

---

### bans

```
bans(params, retStr):
  root["bans"] = banManager.getBans()
  retStr = root.toStyledString()
```

---

### unban

```
unban(params, retStr):
  parseParams(params, retMap)
  peerId = retMap["node"]
  if peerId exists:
    if herder.resolveNodeID(peerId, n):
      retStr = "Unban peer: " + peerId
      banManager.unbanNode(n)
    else:
      retStr = "Peer {peerId} not found"
  else:
    retStr = "Must specify at least peer id:
              unban?node=NODE_ID"
```

**Calls**: `BanManager::unbanNode`

---

### upgrades

```
upgrades(params, retStr):
  parseParams(params, retMap)
  s = retMap["mode"]
  GUARD s empty → retStr = "mode required"

  if s == "get":
    retStr = herder.getUpgradesJson()

  else if s == "set":
    p = new UpgradeParameters
    parse upgradeTime from retMap["upgradetime"]
    GUARD parse fails
      → retStr = "could not parse upgradetime"
    p.mUpgradeTime = parsed time

    p.mBaseFee = parseOptional(retMap, "basefee")
    p.mBaseReserve = parseOptional(
      retMap, "basereserve")
    p.mMaxTxSetSize = parseOptional(
      retMap, "maxtxsetsize")
    p.mProtocolVersion = parseOptional(
      retMap, "protocolversion")
    p.mFlags = parseOptional(retMap, "flags")

    if "configupgradesetkey" in retMap:
      ensureProtocolVersion(retMap,
        "configupgradesetkey",
        SOROBAN_PROTOCOL_VERSION)
      decode base64, deserialize to
        ConfigUpgradeSetKey
      ptr = ConfigUpgradeSetFrame.makeFromKey(
        ledgerSnapshot, key)
      GUARD ptr null or invalid
        → retStr = "Error setting configUpgradeSet"
      p.mConfigUpgradeSetKey = key

    ensureProtocolVersion(retMap,
      "maxsorobantxsetsize",
      SOROBAN_PROTOCOL_VERSION)
    p.mMaxSorobanTxSetSize = parseOptional(
      retMap, "maxsorobantxsetsize")
    herder.setUpgrades(p)

  else if s == "clear":
    herder.setUpgrades(empty params)

  else:
    retStr = "Unknown mode: {s}"
```

**Calls**: `Herder::getUpgradesJson`, `Herder::setUpgrades`, `ConfigUpgradeSetFrame::makeFromKey`

---

### dumpProposedSettings

```
dumpProposedSettings(params, retStr):
  parseParams(params, retMap)
  blob = retMap["blob"]
  if blob not empty:
    ensureProtocolVersion("dumpproposedsettings",
      SOROBAN_PROTOCOL_VERSION)
    decode base64, deserialize to
      ConfigUpgradeSetKey
    ptr = ConfigUpgradeSetFrame.makeFromKey(
      ledgerSnapshot, key)
    GUARD ptr null or invalid
      → retStr = "configUpgradeSet is missing
                  or invalid"
    retStr = xdrToCerealString(
      ptr.toXDR().updatedEntry,
      "ConfigSettingsEntries")
  else:
    ABORT "Must specify a ConfigUpgradeSetKey blob"
```

**Calls**: `ConfigUpgradeSetFrame::makeFromKey`

---

### selfCheck

```
selfCheck(params, retStr):
  "NB: this only runs the online 'self-check'
   routine; running the offline 'self-check' from
   command-line will also do an expensive,
   synchronous database-vs-bucketlist consistency
   check. We can't do that online since it would
   block for so long that the node would lose sync."
  app.scheduleSelfCheck(true)
```

---

### quorum

```
quorum(params, retStr):
  parseParams(params, retMap)
  nID = retMap["node"]

  if nID empty:
    n = config.NODE_SEED.publicKey
  else:
    GUARD not herder.resolveNodeID(nID, n)
      → ABORT "unknown name"

  if retMap["transitive"] == "true":
    root = herder.getJsonTransitiveQuorumInfo(
      n, compact, fullkeys)
  else:
    root = herder.getJsonQuorumInfo(
      n, compact, fullkeys, 0)

  retStr = root.toStyledString()
```

**Calls**: `Herder::getJsonTransitiveQuorumInfo`, `Herder::getJsonQuorumInfo`

---

### scpInfo

```
scpInfo(params, retStr):
  parseParams(params, retMap)
  lim = parseOptionalParamOrDefault(
    retMap, "limit", 2)
  root = herder.getJsonInfo(
    lim, retMap["fullkeys"] == "true")
  retStr = root.toStyledString()
```

**Calls**: `Herder::getJsonInfo`

---

### sorobanInfo

```
sorobanInfo(params, retStr):
  if not lm.hasLastClosedSorobanNetworkConfig:
    retStr = "Soroban is not active in current
              ledger version"
    return

  parseParams(params, retMap)
  "Format is the only acceptable param"
  if retMap has non-format params:
    retStr = "Invalid param"
    return

  format = parseOptionalParamOrDefault(
    retMap, "format", "basic")

  if format == "basic":
    populate res JSON with:
      max_contract_size
      max_contract_data_key_size
      max_contract_data_entry_size
      tx/ledger max_instructions
      fee_rate_per_instructions_increment
      tx memory_limit
      ledger/tx read/write entries & bytes

      @version(>=23):
        tx.max_footprint_size

      fee settings (read, write, disk, rent,
        historical, events, transaction size)
      ledger max_tx_count, max_tx_size_bytes
      tx max_size_bytes

      state_archival settings:
        max_entry_ttl, min_temporary_ttl,
        min_persistent_ttl, rent_rate_denominators,
        max_entries_to_archive, eviction settings,
        average_bucket_list_size

      @version(>=23):
        max_dependent_tx_clusters
        scp timing settings:
          ledger_close_time_ms,
          nomination_timeout_ms,
          nomination_timeout_inc_ms,
          ballot_timeout_ms,
          ballot_timeout_inc_ms

    retStr = res.toStyledString()

  else if format == "detailed":
    entries = []
    for each ConfigSettingID:
      entry = ledgerSnapshot.load(configSettingKey)
      if entry: add to entries
    retStr = xdrToCerealString(entries,
      "ConfigSettingsEntries")

  else if format == "upgrade_xdr":
    upgradeSet = {}
    for each ConfigSettingID:
      skip non-upgradeable settings
      entry = ledgerSnapshot.load(configSettingKey)
      if entry: add to upgradeSet.updatedEntry
    retStr = encode_b64(xdr_to_opaque(upgradeSet))

  else:
    retStr = "Invalid format option"
```

---

### ll

"Must specify a log level: ll?level=<level>&partition=<name>"

```
ll(params, retStr):
  parseParams(params, retMap)
  levelStr = retMap["level"]
  partition = retMap["partition"]

  if levelStr is empty:
    "list all partition log levels"
    for each p in kPartitionNames:
      root[p] = Logging.getStringFromLL(
        Logging.getLogLevel(p))
  else:
    level = Logging.getLLfromString(levelStr)
    if partition not empty:
      partition = Logging.normalizePartition(partition)
      Logging.setLogLevel(level, partition)
      root[partition] = Logging.getStringFromLL(level)
    else:
      Logging.setLogLevel(level, null)
      root["Global"] = Logging.getStringFromLL(level)

  retStr = root.toStyledString()
```

---

### tx

```
tx(params, retStr):
  parseParams(params, paramMap)
  blob = paramMap["blob"]

  GUARD blob empty
    → ABORT "Must specify a tx blob:
             tx?blob=<tx in xdr format>"

  decode base64 blob
  deserialize into TransactionEnvelope

  @version(>=13):
    envelope = txbridge.convertForV13(envelope)

  transaction = TransactionFrameBase
    .makeTransactionFromWire(networkID, envelope)

  if transaction:
    "Add it to our current set and make sure
     it is valid."
    addResult = herder.recvTransaction(
      transaction, true)
    root["status"] = TX_STATUS_STRING[addResult.code]
    if addResult.code == ADD_STATUS_ERROR:
      ASSERT: addResult.txResult exists
      root["error"] = encode_b64(
        xdr_to_opaque(addResult.txResult.XDR))
      if config.ENABLE_DIAGNOSTICS_FOR_TX_SUBMISSION
         and transaction.isSoroban
         and diagnosticEvents not empty:
        root["diagnostic_events"] = encode_b64(
          xdr_to_opaque(diagnosticEvents))

  retStr = Json.FastWriter.write(root)
```

**Calls**: `TransactionFrameBase::makeTransactionFromWire`, `Herder::recvTransaction`

---

### maintenance

```
maintenance(params, retStr):
  parseParams(params, map)
  if map["queue"] == "true":
    count = parseOptionalParamOrDefault(
      map, "count", 50000)
    app.maintainer.performMaintenance(count)
    retStr = "Done"
  else:
    retStr = "No work performed"
```

**Calls**: `Maintainer::performMaintenance`

---

### clearMetrics

```
clearMetrics(params, retStr):
  parseParams(params, map)
  domain = parseOptionalParamOrDefault(
    map, "domain", "")
  app.clearMetrics(domain)
  retStr = "Cleared {domain} metrics!"
```

---

### checkBooted

```
checkBooted():
  if app.state == APP_CREATED_STATE or
     herder.state == HERDER_BOOTING_STATE:
    ABORT "Application is not fully booted,
           try again later"
```

---

### stopSurvey

```
stopSurvey(params, retStr):
  surveyManager.stopSurveyReporting()
  retStr = "survey stopped"
```

---

### getSurveyResult

```
getSurveyResult(params, retStr):
  retStr = surveyManager.getJsonResults()
    .toStyledString()
```

---

### startSurveyCollecting

```
startSurveyCollecting(params, retStr):
  checkBooted()
  parseParams(params, map)
  nonce = parseRequiredParam<u32>(map, "nonce")
  if surveyManager.broadcastStartSurveyCollecting(
       nonce):
    retStr = "Requested network to start
              survey collecting."
  else:
    retStr = "Failed to start survey collecting.
              Another survey is active."
```

**Calls**: `checkBooted`, `SurveyManager::broadcastStartSurveyCollecting`

---

### stopSurveyCollecting

```
stopSurveyCollecting(params, retStr):
  checkBooted()
  if surveyManager.broadcastStopSurveyCollecting():
    retStr = "Requested network to stop
              survey collecting."
  else:
    retStr = "Failed to stop survey collecting.
              No survey is active."
```

**Calls**: `checkBooted`, `SurveyManager::broadcastStopSurveyCollecting`

---

### surveyTopologyTimeSliced

```
surveyTopologyTimeSliced(params, retStr):
  checkBooted()
  parseParams(params, map)
  id = parseRequiredParam<string>(map, "node")
    → convert to NodeID
  inboundPeerIndex = parseRequiredParam<u32>(
    map, "inboundpeerindex")
  outboundPeerIndex = parseRequiredParam<u32>(
    map, "outboundpeerindex")

  success = surveyManager.startSurveyReporting()
  surveyManager.addNodeToRunningSurveyBacklog(
    id, inboundPeerIndex, outboundPeerIndex)
  retStr = "Adding node."
  retStr += success
    ? "Survey started "
    : "Survey already running!"
```

**Calls**: `checkBooted`, `SurveyManager::startSurveyReporting`, `SurveyManager::addNodeToRunningSurveyBacklog`

---

### generateLoad (BUILD_TESTS only)

```
generateLoad(params, retStr):
  GUARD not config
    .ARTIFICIALLY_GENERATE_LOAD_FOR_TESTING
    → retStr = "Set ARTIFICIALLY_GENERATE_LOAD
                _FOR_TESTING=true"

  parseParams(params, map)
  modeStr = parseOptionalParamOrDefault(
    map, "mode", "pay")

  if modeStr == "stop":
    loadGenerator.stop()
    retStr = "Stopped load generation"
    return

  if modeStr == "create":
    retStr = "DEPRECATED: CREATE mode has been
              removed..."
    return

  cfg.mode = LoadGenerator.getMode(modeStr)
  cfg.nAccounts = parseOrDefault("accounts", 1000)
  cfg.nTxs = parseOrDefault("txs", 0)
  cfg.txRate = parseOrDefault("txrate", 10)
  cfg.offset = parseOrDefault("offset", 0)
  cfg.spikeInterval = seconds(
    parseOrDefault("spikeinterval", 0))
  cfg.spikeSize = parseOrDefault("spikesize", 0)
  cfg.maxGeneratedFeeRate =
    parseOptional("maxfeerate")
  cfg.skipLowFeeTxs =
    parseOrDefault("skiplowfeetxs", false)

  if cfg.isSoroban:
    cfg.setMinSorobanPercentSuccess(
      parseOrDefault("minpercentsuccess", 0))
    if mode != SOROBAN_UPLOAD:
      sorobanCfg.nInstances =
        parseOrDefault("instances", 0)
      sorobanCfg.nWasms =
        parseOrDefault("wasms", 0)

  if mode == SOROBAN_CREATE_UPGRADE:
    parse many upgrade config params from map
    (contract size, data sizes, instructions,
     memory, read/write limits, fees, tx sizes,
     archival settings, SCP timing, etc.)

  if mode == MIXED_CLASSIC_SOROBAN:
    mixCfg.payWeight = parseOrDefault(
      "payweight", 0)
    mixCfg.sorobanUploadWeight = parseOrDefault(
      "sorobanuploadweight", 0)
    mixCfg.sorobanInvokeWeight = parseOrDefault(
      "sorobaninvokeweight", 0)
    GUARD all weights zero
      → retStr = "At least one mix weight
                  must be non-zero"

  if mode == PAY_PREGENERATED:
    cfg.preloadedTransactionsFile =
      config.LOADGEN_PREGENERATED_TRANSACTIONS_FILE

  if cfg.maxGeneratedFeeRate:
    baseFee = ledgerManager.getLastTxFee()
    GUARD baseFee > maxGeneratedFeeRate
      → retStr = "maxfeerate is smaller than
                  minimum base fee"

  res["status"] = cfg.getStatus()
  app.generateLoad(cfg)

  if mode == SOROBAN_CREATE_UPGRADE:
    configUpgradeKey =
      loadGenerator.getConfigUpgradeSetKey(
        cfg.sorobanUpgradeConfig)
    res["config_upgrade_set_key"] =
      encode_b64(xdr_to_opaque(configUpgradeKey))

  retStr = res.toStyledString()
```

**Calls**: `LoadGenerator::stop`, `LoadGenerator::getMode`, `Application::generateLoad`, `LoadGenerator::getConfigUpgradeSetKey`

---

### testAcc (BUILD_TESTS only)

```
testAcc(params, retStr):
  parseParams(params, retMap)
  accName = retMap["name"]
  GUARD accName missing
    → root["status"] = "error",
      root["detail"] = "try testacc?name=bob"

  if accName == "root":
    key = getRoot(networkID)
  else:
    key = getAccount(accName)

  acc = ledgerSnapshot.load(
    accountKey(key.publicKey))
  if acc:
    root["name"] = accName
    root["id"] = toStrKey(acc.accountID)
    root["balance"] = acc.balance
    root["seqnum"] = acc.seqNum
  retStr = root.toStyledString()
```

---

### testTx (BUILD_TESTS only)

```
testTx(params, retStr):
  parseParams(params, retMap)
  to = retMap["to"]
  from = retMap["from"]
  amount = retMap["amount"]
  create = retMap["create"]

  GUARD to or from or amount missing
    → root["status"] = "error",
      root["detail"] = "try testtx?from=root
        &to=bob&amount=1000000000"

  toAccount = resolve("root" or name)
  fromAccount = resolve("root" or name)
  paymentAmount = parse amount

  root["from_name"] = from
  root["to_name"] = to
  root["from_id"] = toStrKey(fromAccount.pubkey)
  root["to_id"] = toStrKey(toAccount.pubkey)
  root["amount"] = paymentAmount

  if create == "true":
    txFrame = fromAccount.tx(
      createAccount(toAccount, paymentAmount))
  else:
    txFrame = fromAccount.tx(
      payment(toAccount, paymentAmount))

  addResult = herder.recvTransaction(txFrame, true)
  root["status"] = TX_STATUS_STRING[addResult.code]
  if addResult.code == ADD_STATUS_ERROR:
    ASSERT: addResult.txResult exists
    root["detail"] = xdrToCerealString(
      addResult.txResult.resultCode,
      "TransactionResultCode")

  retStr = root.toStyledString()
```

**Calls**: `Herder::recvTransaction`

---

### toggleOverlayOnlyMode (BUILD_TESTS only)

```
toggleOverlayOnlyMode(params, retStr):
  currentMode = app.getRunInOverlayOnlyMode()
  app.setRunInOverlayOnlyMode(not currentMode)

  root["overlay_only_mode"] = not currentMode
  retStr = root.toStyledString()
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1440  | ~480       |
| Functions     | 32     | 32         |
