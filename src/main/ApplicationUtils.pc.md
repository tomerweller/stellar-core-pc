## Pseudocode: stellar-core/src/main/ApplicationUtils.cpp

Utility functions for stellar-core CLI operations: database
initialization, catchup, publishing, self-check, ledger
dumping, bucket merging, and archival statistics. Most
functions create a temporary Application, perform their
task, then exit.

CONST MINIMAL_DB_NAME = "minimal.db"

### Helper: writeLedgerAggregationTable

```
writeLedgerAggregationTable(ofs, groupByExtractor,
                            accumulators):
  if groupByExtractor:
    keyFields = groupByExtractor.getColumnNames()
    for each field in keyFields:
      ofs << field << ","
  if accumulators not empty:
    accumulator = accumulators.first().value
    for each acc in accumulator.getAccumulators():
      ofs << acc.getName() << ","
  ofs << newline

  for each (key, accumulator) in accumulators:
    if key not empty:
      for each item in key:
        if item exists:
          ofs << resultToString(item)
        ofs << ","
    for each acc in accumulator.getAccumulators():
      ofs << toString(acc.getValue()) << ","
    ofs << newline
```

### canRebuildInMemoryLedgerFromBuckets

"Number of streaming ledgers ahead of LCL. Core will
rebuild the existing state if the difference between the
start ledger and LCL is within this window."

```
canRebuildInMemoryLedgerFromBuckets(startAtLedger, lcl):
  CONST RESTORE_STATE_LEDGER_WINDOW = 10
  "Do not rebuild genesis state"
  isGenesis = (lcl == GENESIS_LEDGER_SEQ)
  → not isGenesis
    AND startAtLedger >= lcl
    AND (startAtLedger - lcl) <= RESTORE_STATE_LEDGER_WINDOW
```

### minimalDbPath

```
minimalDbPath(cfg):
  dpath = cfg.BUCKET_DIR_PATH / MINIMAL_DB_NAME
  → dpath
```

### setupApp

```
setupApp(cfg, clock):
  app = Application::create(clock, cfg, newDB=false)
  GUARD not app.historyArchiveManager
              .checkSensibleConfig()   → null
  → app
```

**Calls**: `Application::create`, `HistoryArchiveManager::checkSensibleConfig`

### runApp

"Certain in-memory modes in core may start the app
before reaching this point, but since start is
idempotent, second call will just no-op"

```
runApp(app):
  app.start()

  "Perform additional startup procedures"
  if not app.config.MODE_AUTO_STARTS_OVERLAY:
    app.overlayManager.start()

  app.applyCfgCommands()

  io = app.clock.ioContext
  mainWork = io_context::work(io)
  while not io.stopped:
    app.clock.crank()
  → 0
```

**Calls**: `Application::start`, `OverlayManager::start`, `Application::applyCfgCommands`

### applyBucketsForLCL

```
applyBucketsForLCL(app):
  has = HistoryArchiveState from persistent state
  lclHash = persistent state last closed ledger

  maxProtocolVersion = app.config.LEDGER_PROTOCOL_VERSION
  currentLedger = loadByHash(db, hexToBin256(lclHash))
  if currentLedger:
    maxProtocolVersion = currentLedger.ledgerVersion

  buckets = {}
  work = scheduler.schedule(
    ApplyBucketsWork, buckets, has, maxProtocolVersion)

  while app.clock.crank(true) AND not work.isDone():
    pass

  → work.state == WORK_SUCCESS
```

**Calls**: `ApplyBucketsWork`, `LedgerHeaderUtils::loadByHash`

### httpCommand

```
httpCommand(command, port):
  path = "/"
  gotCommand = false
  for each char c in command:
    if gotCommand:
      if isAsciiAlphaNumeric(c):
        path << c
      else:
        path << '%' << hex(c)
    else:
      path << c
      if c == '?':
        gotCommand = true

  code = http_request("127.0.0.1", path, port)
  if code == 200:
    print response
```

### setAuthenticatedLedgerHashPair

```
setAuthenticatedLedgerHashPair(app, authPair,
                                startLedger, startHash):
  lm = app.ledgerManager

  tryCheckpoint(seq, h):
    if isLastLedgerInCheckpoint(seq, app.config):
      authPair.first = seq
      authPair.second = h
      → true
    else if authPair.first != seq:
      authPair.first = seq
      → false

  if startLedger != 0 AND startHash not empty:
    h = hexToBin256(startHash)
    if tryCheckpoint(startLedger, h):
      return

  if lm.isSynced():
    lhe = lm.lastClosedLedgerHeader
    tryCheckpoint(lhe.header.ledgerSeq, lhe.hash)
  else:
    lcd = app.ledgerApplyManager
              .maybeGetLargestBufferedLedger()
    if lcd:
      seq = lcd.ledgerSeq - 1
      hash = lcd.txSet.previousLedgerHash()
      tryCheckpoint(seq, hash)
```

**Calls**: `HistoryManager::isLastLedgerInCheckpoint`, `LedgerApplyManager::maybeGetLargestBufferedLedger`

### selfCheck

```
selfCheck(cfg):
  clock = VirtualClock()
  cfg.setNoListen()
  app = Application::create(clock, cfg, newDB=false)

  "loaded but dormant state"
  app.ledgerManager
     .partiallyLoadLastKnownLedgerForUtils()

  "Phase 1: fast online checks"
  seq1 = app.scheduleSelfCheck(false)
  while clock.crank(true) AND not seq1.isDone():
    pass

  "Phase 2: bucket hash verification"
  seq2 = app.bucketManager
    .scheduleVerifyReferencedBucketsWork(
      app, app.ledgerManager.lastClosedLedgerHAS)
  while clock.crank(true) AND not seq2.isDone():
    pass

  "Phase 3: ledger consistency checks"
  "register signal handler for ctrl-C"
  blc = BucketListIsConsistentWithDatabase(app)
  blcOk = true
  try:
    blc.checkEntireBucketlist()
  catch error:
    blcOk = false

  "Phase 4: crypto benchmarking"
  SecretKey::benchmarkOpsPerSecond(
    signPerSec, verifyPerSec, 10000)

  if seq1.state == WORK_SUCCESS
     AND seq2.state == WORK_SUCCESS
     AND blcOk:
    → 0
  else:
    → 1
```

**Calls**: `Application::scheduleSelfCheck`, `BucketManager::scheduleVerifyReferencedBucketsWork`, `BucketListIsConsistentWithDatabase::checkEntireBucketlist`

### mergeBucketList

```
mergeBucketList(cfg, outputDir):
  clock = VirtualClock()
  cfg.setNoListen()
  app = Application::create(clock, cfg, newDB=false)

  lm.partiallyLoadLastKnownLedgerForUtils()
  has = lm.lastClosedLedgerHAS
  bucket = bm.mergeBuckets(app.clock.ioContext, has)

  outpath = outputDir / bucket.filename
  if durableRename(bucket.path, outpath, outputDir):
    → 0
  else:
    → 1
```

**Calls**: `BucketManager::mergeBuckets`

### Helper: processArchivalMetrics

"Per-LedgerKey metrics used for dumping archival state"

```
processArchivalMetrics(bucket, ledgerEntries, ttls):
  for each entry in LiveBucketInputIterator(bucket):
    isDead = (entry.type == DEADENTRY)
    k = isDead ? entry.deadEntry
               : LedgerEntryKey(entry.liveEntry)
    isTTL = (k.type == TTL)

    GUARD not isTemporaryEntry(k) AND not isTTL
      → continue

    if isTTL:
      iter = ttls.find(k)
      if not found:
        metric = { isDead, newestBytes=xdr_size(entry) }
        liveUntil = isDead ? 0
          : entry.liveEntry.data.ttl.liveUntilLedgerSeq
        ttls[k] = (metric, liveUntil)
      else:
        iter.metric.outdatedBytes += xdr_size(entry)
    else:
      iter = ledgerEntries.find(k)
      if not found:
        metric = { isDead, newestBytes=xdr_size(entry) }
        ledgerEntries[k] = metric
      else:
        iter.outdatedBytes += xdr_size(entry)
```

### dumpStateArchivalStatistics

```
dumpStateArchivalStatistics(cfg):
  app = setup minimal app
  lm.partiallyLoadLastKnownLedgerForUtils()
  has = lm.lastClosedLedgerHAS

  hashes = []
  for i in 0..LiveBucketList::kNumLevels:
    hsb = has.currentBuckets[i]
    hashes.append(hexToBin256(hsb.curr))
    hashes.append(hexToBin256(hsb.snap))

  ledgerEntries = {}
  ttls = {}
  blSize = 0

  for each hash in hashes:
    if isZero(hash): continue
    b = bm.getBucketByHash<LiveBucket>(hash)
    GUARD not b → error "missing bucket"
    processArchivalMetrics(b, ledgerEntries, ttls)
    blSize += b.size

  liveBytesNewest = 0
  liveBytesOutdated = 0
  expiredBytesNewest = 0
  expiredBytesOutdated = 0
  evictedBytes = 0

  for each (k, leMetric) in ledgerEntries:
    ttlIter = ttls.find(getTTLKey(k))
    ASSERT: ttlIter exists
    (ttlMetric, liveUntilLedger) = ttlIter.value

    newestBytes = ttlMetric.newestBytes
                  + leMetric.newestBytes
    outdatedBytes = ttlMetric.outdatedBytes
                    + leMetric.outdatedBytes

    if ttlMetric.isDead:
      ASSERT: leMetric.isDead
      "All bytes considered outdated for evicted"
      evictedBytes += newestBytes + outdatedBytes
    else:
      ASSERT: not leMetric.isDead
      if liveUntilLedger >= lm.lastClosedLedgerNum:
        liveBytesNewest += newestBytes
        liveBytesOutdated += outdatedBytes
      else:
        expiredBytesNewest += newestBytes
        expiredBytesOutdated += outdatedBytes

  → 0
```

### dumpLedger

```
dumpLedger(cfg, outputFile, filterQuery,
           lastModifiedLedgerCount, limit,
           groupBy, aggregate, dumpHotArchive,
           includeAllStates):
  GUARD groupBy AND not aggregate
    → error "--group-by without --agg not allowed"

  app = setup minimal app
  lm.partiallyLoadLastKnownLedgerForUtils()
  liveSnapshot = app.copySearchableLiveBucketListSnapshot()

  ttlGetter(key):
    GUARD includeAllStates OR dumpHotArchive
      → error "TTL undefined with flags"
    entry = liveSnapshot.load(key)
    GUARD not entry
      → error "No TTL entry found for key"
    → entry.data.ttl.liveUntilLedgerSeq

  has = lm.lastClosedLedgerHAS
  if lastModifiedLedgerCount:
    lclNum = lm.lastClosedLedgerNum
    minLedger = max(0, lclNum - lastModifiedLedgerCount)

  if filterQuery:
    matcher = XDRMatcher(filterQuery, ttlGetter)
  if groupBy:
    groupByExtractor = XDRFieldExtractor(groupBy, ttlGetter)

  accumulators = {}
  entryCount = 0

  bm.visitLedgerEntries(
    not dumpHotArchive, has, minLedger,
    filter = (entry) →
      not matcher OR matcher.matchXDR(entry),
    visitor = (entry) →
      if aggregate:
        key = groupByExtractor
          ? groupByExtractor.extractFields(entry) : []
        if key not in accumulators:
          accumulators[key] =
            XDRAccumulator(aggregate, ttlGetter)
        accumulators[key].addEntry(entry)
      else:
        "When only live state, also output TTL
         for Soroban entries"
        addTTL = not includeAllStates
                 AND not dumpHotArchive
                 AND isSorobanEntry(entry.data)
        if addTTL:
          liveUntilLedger = ttlGetter(getTTLKey(entry))
          write entry with liveUntilLedgerSeq appended
        else:
          write entry as cereal string
      entryCount++
      → not limit OR entryCount < limit,
    includeAllStates)

  if aggregate:
    writeLedgerAggregationTable(
      ofs, groupByExtractor, accumulators)
  → 0
```

**Calls**: `BucketManager::visitLedgerEntries`, `XDRMatcher::matchXDR`, `XDRAccumulator::addEntry`

### dumpWasmBlob

```
dumpWasmBlob(cfg, hash, dir):
  app = setup minimal app
  lm.partiallyLoadLastKnownLedgerForUtils()

  writeBlob(codeEntry):
    filename = dir / "{codeEntry.hash}.wasm"
    write codeEntry.code to filename

  snap = bm.bucketSnapshotManager
           .copySearchableLiveBucketListSnapshot()

  if hash == "ALL":
    snap.scanForEntriesOfType(CONTRACT_CODE, (entry):
      if entry.type == INITENTRY
         OR entry.type == LIVEENTRY:
        writeBlob(entry.liveEntry.data.contractCode)
      → INCOMPLETE)
  else:
    key = LedgerKey(CONTRACT_CODE, hexToBin256(hash))
    entry = snap.load(key)
    if entry AND entry.type == CONTRACT_CODE:
      writeBlob(entry.data.contractCode)
```

### setForceSCPFlag

```
setForceSCPFlag():
  "Nothing to do: `force scp` command deprecated"
  "Refer to `--wait-for-consensus` run option"
```

### initializeDatabase

```
initializeDatabase(cfg):
  clock = VirtualClock()
  cfg.setNoListen()
  app = Application::create(clock, cfg)
  "The next launch will catchup from the network afresh"
```

### showOfflineInfo

```
showOfflineInfo(cfg, verbose):
  "needs real time to display proper stats"
  clock = VirtualClock(REAL_TIME)
  cfg.setNoListen()
  app = Application::create(clock, cfg, newDB=false)
  app.reportInfo(verbose)
```

### checkQuorumIntersectionFromJson

```
checkQuorumIntersectionFromJson(jsonPath, cfg):
  interrupt = false
  qic = QuorumIntersectionChecker::create(
    parseQuorumMapFromJson(jsonPath), cfg,
    interrupt, false)
  → qic.networkEnjoysQuorumIntersection()
```

**Calls**: `QuorumIntersectionChecker::create`, `parseQuorumMapFromJson`

### reportLastHistoryCheckpoint

```
reportLastHistoryCheckpoint(cfg, outputFile):
  clock = VirtualClock(REAL_TIME)
  cfg.setNoListen()
  app = Application::create(clock, cfg, newDB=false)

  work = wm.executeWork<GetHistoryArchiveStateWork>()
  ok = (work.state == WORK_SUCCESS)

  if ok:
    state = work.getHistoryArchiveState()
    filename = outputFile or "-"
    if filename == "-":
      print state.toString() to stdout
    else:
      state.save(filename)
  
  app.gracefulStop()
  while clock.crank(true): pass
  → ok ? 0 : 1
```

**Calls**: `GetHistoryArchiveStateWork`

### genSeed

```
genSeed():
  key = SecretKey::random()
  print "Secret seed: " + key.strKeySeed
  print "Public: " + key.strKeyPublic
```

### initializeHistories

```
initializeHistories(cfg, newHistories):
  app = setup minimal app
  for each arch in newHistories:
    GUARD not app.historyArchiveManager
              .initializeHistoryArchive(arch)   → 1
  → 0
```

### writeCatchupInfo

```
writeCatchupInfo(catchupInfo, outputFile):
  filename = outputFile or "-"
  content = catchupInfo.toStyledString()

  if filename == "-":
    print content to stdout
  else:
    write content to filename
```

### catchup

```
catchup(app, cc, catchupInfo, archive):
  app.start()

  try:
    app.ledgerManager.startCatchup(cc, archive)
  catch invalid_argument:
    "Target ledger is not newer than LCL"
    → 2

  synced = false
  done = false
  while not done AND clock.crank(true):
    switch app.ledgerApplyManager.catchupWorkState:
      WORK_ABORTED, WORK_FAILURE:
        done = true
      WORK_SUCCESS:
        done = true
        synced = true
      WORK_RUNNING, WORK_WAITING:
        pass

  catchupInfo = app.getJsonInfo(true)
  → synced ? 0 : 3
```

**Calls**: `LedgerManager::startCatchup`, `LedgerApplyManager::getCatchupWorkState`

### publish

```
publish(app):
  app.start()
  lcl = app.ledgerManager.lastClosedLedgerNum
  isCheckpoint = isLastLedgerInCheckpoint(lcl, cfg)
  expectedQueueSize = isCheckpoint ? 1 : 0

  app.historyManager.publishQueuedHistory()
  while publishQueueLength(cfg) != expectedQueueSize
        AND clock.crank(true):
    pass

  "Cleanup buckets not referenced by publish queue"
  app.bucketManager.forgetUnreferencedBuckets(
    app.ledgerManager.lastClosedLedgerHAS)
  → 0
```

**Calls**: `HistoryManager::publishQueuedHistory`, `BucketManager::forgetUnreferencedBuckets`

### minimalDBForInMemoryMode

```
minimalDBForInMemoryMode(cfg):
  → "sqlite3://{minimalDbPath(cfg)}"
```

### getStellarCoreMajorReleaseVersion

"Returns the major release version extracted from the
git tag if this is a release-tagged version (vNN.X.Y
or vNN.X.YrcZ or vNN.X.YHOTZ). Otherwise nullopt."

```
getStellarCoreMajorReleaseVersion(vstr):
  regex = "^v([0-9]+)\\.[0-9]+\\.[0-9]+"
          "(rc[0-9]+|HOT[0-9]+)?$"
  match = regex_match(vstr, regex)
  if match:
    vers = parseInt(match.group(1))
    → vers
  → null
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1040  | ~370       |
| Functions     | 23     | 23         |
