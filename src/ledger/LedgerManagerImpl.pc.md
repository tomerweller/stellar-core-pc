## Pseudocode: ledger/LedgerManagerImpl.cpp

"The ledger module:
  1) gets the externalized tx set
  2) applies this set to the last closed ledger
  3) sends the changed entries to the BucketList
  4) saves the changed entries to SQL
  5) saves the ledger hash and header to SQL
  6) sends the new ledger hash and the tx set to the history
  7) sends the new ledger hash and header to the Herder

  catching up to network:
  1) Wait for SCP to tell us what the network is on now
  2) Pull history log or static deltas from history archive
  3) Replay or force-apply deltas, depending on catchup mode"

### Constants

```
CONST GENESIS_LEDGER_SEQ = 1
CONST GENESIS_LEDGER_VERSION = 0
CONST GENESIS_LEDGER_BASE_FEE = 100
CONST GENESIS_LEDGER_BASE_RESERVE = 100_000_000
CONST GENESIS_LEDGER_MAX_TX_SIZE = 100
CONST GENESIS_LEDGER_TOTAL_COINS = 1_000_000_000_000_000_000
```

---

### Helper: getModuleCacheProtocols

```
fn getModuleCacheProtocols() -> list<uint32>:
    versions = []
    for i in REUSABLE_SOROBAN_MODULE_CACHE_PROTOCOL_VERSION .. CURRENT_LEDGER_PROTOCOL_VERSION:
        versions.append(i)

    if env("SOROBAN_TEST_EXTRA_PROTOCOL") is set:
        proto = parse_int(env value)
        if proto > 0:
            versions.append(proto)

    return versions
```

### Helper: setLedgerTxnHeader

```
fn setLedgerTxnHeader(lh, app):
    ltx = LedgerTxn(app.getLedgerTxnRoot())
    ltx.loadHeader().current() = lh
    ltx.commit()
```

### Helper: mergeOpInTx

```
fn mergeOpInTx(ops) -> bool:
    for op in ops:
        if op.type == ACCOUNT_MERGE:
            return true
    return false
```

---

### genesisLedger

```
fn genesisLedger() -> LedgerHeader:
    result = LedgerHeader{}  "all fields initialized to 0"
    result.ledgerVersion = GENESIS_LEDGER_VERSION
    result.baseFee = GENESIS_LEDGER_BASE_FEE
    result.baseReserve = GENESIS_LEDGER_BASE_RESERVE
    result.maxTxSetSize = GENESIS_LEDGER_MAX_TX_SIZE
    result.totalCoins = GENESIS_LEDGER_TOTAL_COINS
    result.ledgerSeq = GENESIS_LEDGER_SEQ
    return result
```

---

### startNewLedger (with header)

```
fn startNewLedger(genesisLedger):
    ASSERT: applyState is in SETTING_UP_STATE phase

    skey = SecretKey.fromSeed(app.getNetworkID())

    ltx = LedgerTxn(root, readWrite=false)
    MUTATE ltx.header = genesisLedger

    if config.USE_CONFIG_FOR_GENESIS:
        SorobanNetworkConfig.initializeGenesisLedgerForTesting(
            config.TESTING_UPGRADE_LEDGER_PROTOCOL_VERSION, ltx, app)

    rootEntry = LedgerEntry{
        lastModifiedLedgerSeq: 1,
        type: ACCOUNT,
        accountID: skey.getPublicKey(),
        thresholds[0]: 1,
        balance: genesisLedger.totalCoins,
    }

    ltx.create(rootEntry)

    output = sealLedgerTxnAndStoreInBucketsAndDB(
        liveSnapshot, hotArchiveSnapshot, ltx,
        ledgerCloseMeta=null, initialLedgerVers=0)
    advanceLastClosedLedgerState(output)
    ltx.commit()

    NOTE: "Still not done with LedgerManager initialization — must still
           call setLastClosedLedger to properly initialize after genesis"
```

**Calls**: [sealLedgerTxnAndStoreInBucketsAndDB](#sealledgertxnandstoreinbucketsanddb) | [advanceLastClosedLedgerState](#advancelastclosedledgerstate)

### startNewLedger (no args)

```
fn startNewLedger():
    ledger = genesisLedger()
    if config.USE_CONFIG_FOR_GENESIS:
        ledger.ledgerVersion = config.TESTING_UPGRADE_LEDGER_PROTOCOL_VERSION
        ledger.baseFee = config.TESTING_UPGRADE_DESIRED_FEE
        ledger.baseReserve = config.TESTING_UPGRADE_RESERVE
        ledger.maxTxSetSize = config.TESTING_UPGRADE_MAX_TX_SET_SIZE

    startNewLedger(ledger)
```

**Calls**: [genesisLedger](#genesisLedger) | [startNewLedger](#startnewledger-with-header)

---

### loadLastKnownLedgerInternal

```
fn loadLastKnownLedgerInternal(skipBuildingFullState):
    ASSERT: applyState is in SETTING_UP_STATE phase

    "Step 1: Load LCL state from DB"
    lastLedger = persistentState.getState(kLastClosedLedger)
    GUARD lastLedger is empty → error("No reference in DB to any last closed ledger")

    lastLedgerHash = hexToBin256(lastLedger)

    has = HistoryArchiveState from persistentState(kHistoryArchiveState)

    "Step 2: Restore LedgerHeader from DB"
    currentLedger = LedgerHeaderUtils.loadByHash(db, lastLedgerHash)
    GUARD currentLedger is null → error("Could not load ledger from database")
    GUARD currentLedger.ledgerSeq != has.currentLedger →
        error("Invalid database state: last known ledger does not agree with HAS")

    setLedgerTxnHeader(currentLedger, app)
    latestLedgerHeader = currentLedger
    ASSERT: latestLedgerHeader has value

    "Check for missing buckets"
    missing = bucketManager.checkForMissingBucketsFiles(has)
    pubmissing = historyManager.getMissingBucketsReferencedByPublishQueue()
    missing.extend(pubmissing)
    GUARD missing is not empty → error("Bucket directory is corrupt")

    "Only restart merges in full startup mode"
    assumeStateWork = executeWork<AssumeStateWork>(
        has, latestLedgerHeader.ledgerVersion,
        restartMerges = !skipBuildingFullState)
    if assumeStateWork.state != SUCCESS:
        ASSERT: app.isStopping()

    "Step 4: Restore LCL state"
    advanceLastClosedLedgerState(
        advanceBucketListSnapshotAndMakeLedgerState(latestLedgerHeader, has))

    historyManager.restoreCheckpoint(latestLedgerHeader.ledgerSeq)

    if !skipBuildingFullState:
        applyState.compileAllContractsInLedger(snapshot, latestLedgerHeader.ledgerVersion)
        applyState.populateInMemorySorobanState(snapshot, latestLedgerHeader.ledgerVersion)

    if !skipBuildingFullState:
        maybeRunSnapshotInvariantFromLedgerState(
            lastClosedLedgerState, maybeCopySorobanStateForInvariant(),
            runInParallel=false)

    applyState.markEndOfSetupPhase()
```

**Calls**: [setLedgerTxnHeader](#helper-setledgertxnheader) | [advanceBucketListSnapshotAndMakeLedgerState](#advancebucketlistsnapshotandmakeledgerstate) | [advanceLastClosedLedgerState](#advancelastclosedledgerstate) | [compileAllContractsInLedger](#compileallcontractsinledger) | [populateInMemorySorobanState](#populateinmemorysorobanstate) | [maybeRunSnapshotInvariantFromLedgerState](#mayberunsnapshotinvariantfromledgerstate)

### loadLastKnownLedger

```
fn loadLastKnownLedger():
    loadLastKnownLedgerInternal(skipBuildingFullState=false)
```

### partiallyLoadLastKnownLedgerForUtils

```
fn partiallyLoadLastKnownLedgerForUtils():
    loadLastKnownLedgerInternal(skipBuildingFullState=true)
```

---

### getLastMaxTxSetSizeOps

```
fn getLastMaxTxSetSizeOps() -> uint32:
    ASSERT: thread is main
    n = lastClosedLedgerHeader.maxTxSetSize

    @version(≥11):
        return n
    @version(<11):
        return n * MAX_OPS_PER_TX
```

### maxLedgerResources

```
fn maxLedgerResources(isSoroban) -> Resource:
    if isSoroban:
        return sorobanNetworkConfig.maxLedgerResources()
    else:
        maxOpsLedger = getLastMaxTxSetSizeOps()
        return Resource(maxOpsLedger)
```

**Calls**: [getLastMaxTxSetSizeOps](#getlastmaxtxsetsizeops)

### maxSorobanTransactionResources

```
fn maxSorobanTransactionResources() -> Resource:
    conf = sorobanNetworkConfig
    limits = [
        1,                            "opCount"
        conf.txMaxInstructions(),
        conf.txMaxSizeBytes(),
        conf.txMaxDiskReadBytes(),
        conf.txMaxWriteBytes(),
        conf.txMaxDiskReadEntries(),
        conf.txMaxWriteLedgerEntries(),
    ]
    return Resource(limits)
```

### getLastMinBalance

```
fn getLastMinBalance(ownerCount) -> int64:
    ASSERT: thread is main
    lh = lastClosedLedgerHeader

    @version(<9):
        return (2 + ownerCount) * lh.baseReserve
    @version(≥9):
        return (2 + ownerCount) * int64(lh.baseReserve)
```

### getExpectedLedgerCloseTime

```
fn getExpectedLedgerCloseTime() -> milliseconds:
    ASSERT: thread is main
    if config has testing override:
        return override value

    @version(≥23):
        return sorobanNetworkConfig.ledgerTargetCloseTimeMilliseconds()
    @version(<23):
        return TARGET_LEDGER_CLOSE_TIME_BEFORE_PROTOCOL_VERSION_23_MS
```

---

### ApplyState: Phase Transitions

```
STATE_MACHINE: ApplyState.Phase
    SETTING_UP_STATE → READY_TO_APPLY    via markEndOfSetupPhase
    READY_TO_APPLY   → APPLYING          via markStartOfApplying
    APPLYING         → COMMITTING        via markStartOfCommitting
    COMMITTING       → READY_TO_APPLY    via markEndOfCommitting
    READY_TO_APPLY   → SETTING_UP_STATE  via resetToSetupPhase

    writablePhase = SETTING_UP_STATE | COMMITTING
```

### ApplyState: threadInvariant

```
fn threadInvariant():
    if config.parallelLedgerClose():
        ASSERT: thread is main OR thread is APPLY type
    else:
        ASSERT: thread is main
```

### ApplyState: getInMemorySorobanState

```
fn getInMemorySorobanState() -> InMemorySorobanState:
    ASSERT: phase in {APPLYING, SETTING_UP_STATE, READY_TO_APPLY}
    return mInMemorySorobanState
```

### ApplyState: getModuleCache

```
fn getModuleCache() -> ModuleCache:
    ASSERT: phase == APPLYING
    return mModuleCache
```

### ApplyState: updateInMemorySorobanState

```
fn updateInMemorySorobanState(initEntries, liveEntries, deadEntries, lh, sorobanConfig):
    ASSERT: writable phase
    mInMemorySorobanState.updateState(initEntries, liveEntries, deadEntries,
                                       lh, sorobanConfig, sorobanMetrics)
```

### ApplyState: handleUpgradeAffectingSorobanInMemoryStateSize

```
fn handleUpgradeAffectingSorobanInMemoryStateSize(upgradeLtx):
    ASSERT: phase == COMMITTING

    "Load network config from ledger — may be in intermediate state"
    currentConfig = SorobanNetworkConfig.loadFromLedger(upgradeLtx)
    upgradeLedgerVersion = upgradeLtx.loadHeader().current().ledgerVersion
    mInMemorySorobanState.recomputeContractCodeSize(currentConfig, upgradeLedgerVersion)

    @version(≥23):
        "Record updated size only in p23+"
        SorobanNetworkConfig.updateRecomputedSorobanStateSize(
            mInMemorySorobanState.getSize(), upgradeLtx)
```

### ApplyState: finishPendingCompilation

```
fn finishPendingCompilation():
    ASSERT: writable phase
    ASSERT: compiler exists
    newCache = compiler.wait()
    mModuleCache.swap(newCache)
    compiler = null
```

### ApplyState: compileAllContractsInLedger

```
fn compileAllContractsInLedger(snapshot, minLedgerVersion):
    ASSERT: phase == SETTING_UP_STATE
    startCompilingAllContracts(snapshot, minLedgerVersion)
    finishPendingCompilation()
```

**Calls**: [startCompilingAllContracts](#applystate-startcompilingallcontracts) | [finishPendingCompilation](#applystate-finishpendingcompilation)

### ApplyState: populateInMemorySorobanState

```
fn populateInMemorySorobanState(snapshot, ledgerVersion):
    ASSERT: phase == SETTING_UP_STATE
    mInMemorySorobanState.initializeStateFromSnapshot(snapshot, ledgerVersion)
```

### ApplyState: startCompilingAllContracts

```
fn startCompilingAllContracts(snapshot, minLedgerVersion):
    ASSERT: no compiler currently running
    versions = [v for v in moduleCacheProtocols if v >= minLedgerVersion]
    compiler = new SharedModuleCacheCompiler(snapshot, numCompilationThreads, versions)
    compiler.start()
```

### ApplyState: maybeRebuildModuleCache

```
fn maybeRebuildModuleCache(snapshot, minLedgerVersion):
    ASSERT: phase == COMMITTING

    "There is a grow-only arena underlying the module cache.
     To cap growth, we periodically rebuild from scratch."

    "Compute memory limit:
       limit = 2 * lastBytesCompiled * linearTerm / scale
     where linearTerm comes from the VmInstantiation mem cost param
     (default 5000), scale = 128"
    linearTerm = 5000
    scale = 128
    sorobanConfig = SorobanNetworkConfig.loadFromLedger(snapshot)
    memParams = sorobanConfig.memCostParams()
    if memParams has entry for VmInstantiation:
        linearTerm = memParams[VmInstantiation].linearTerm

    lastBytesCompiled = metrics.moduleCacheRebuildBytes
    limit = 2 * lastBytesCompiled * linearTerm / scale

    for v in moduleCacheProtocols:
        bytesConsumed = moduleCache.get_mem_bytes_consumed(v)
        if bytesConsumed > limit:
            startCompilingAllContracts(snapshot, minLedgerVersion)
            break
```

**Calls**: [startCompilingAllContracts](#applystate-startcompilingallcontracts)

### ApplyState: evictFromModuleCache

```
fn evictFromModuleCache(ledgerVersion, evictedState):
    ASSERT: phase == COMMITTING
    keys = []
    for key in evictedState.deletedKeys:
        if key.type == CONTRACT_CODE:
            keys.append(key.contractCode.hash)
    for entry in evictedState.archivedEntries:
        if entry.data.type == CONTRACT_CODE:
            keys.append(entry.data.contractCode.hash)

    for hash in keys:
        moduleCache.evict_contract_code(hash)
```

### ApplyState: addAnyContractsToModuleCache

```
fn addAnyContractsToModuleCache(ledgerVersion, entries):
    ASSERT: writable phase
    for entry in entries:
        if entry.data.type == CONTRACT_CODE:
            for v in moduleCacheProtocols:
                if v >= ledgerVersion:
                    wasm = entry.data.contractCode.code
                    moduleCache.compile(v, wasm)
```

---

### maybeCopySorobanStateForInvariant

```
fn maybeCopySorobanStateForInvariant() -> maybe InMemorySorobanState:
    if invariantManager.shouldRunInvariantSnapshot():
        return copy of applyState.getInMemorySorobanState()
    return null
```

### maybeRunSnapshotInvariantFromLedgerState

```
fn maybeRunSnapshotInvariantFromLedgerState(
        ledgerState, inMemorySnapshot, runInParallel=true):
    ASSERT: thread is main
    GUARD inMemorySnapshot is null → return
    GUARD config.INVARIANT_EXTRA_CHECKS is false → return

    "Verify consistency of all snapshot state"
    ledgerSeq = ledgerState.header.ledgerSeq
    ASSERT: liveSnapshot.ledgerSeq == ledgerSeq
    ASSERT: hotArchiveSnapshot.ledgerSeq == ledgerSeq
    inMemorySnapshot.assertLastClosedLedger(ledgerSeq)

    cb = fn():
        invariantManager.runStateSnapshotInvariant(ledgerState, inMemorySnapshot)

    if runInParallel:
        postOnBackgroundThread(cb)
    else:
        cb()
```

---

### valueExternalized

```
fn valueExternalized(ledgerData, isLatestSlot):
    ASSERT: thread is main

    st = getState()
    ASSERT: st in {BOOTING, CATCHING_UP, SYNCED}

    res = ledgerApplyManager.processLedger(ledgerData, isLatestSlot)

    if res == WAIT_TO_APPLY_BUFFERED_OR_CATCHUP:
        if state != CATCHING_UP:
            "Lost sync"
        setState(LM_CATCHING_UP_STATE)
```

**Calls**: [setState](#setstate) | [processLedger](LedgerApplyManagerImpl.pc.md#processledger)

### setState

```
fn setState(s):
    ASSERT: thread is main
    if s != current state:
        mState = s
        app.syncOwnMetrics()
        if mState != CATCHING_UP:
            ledgerApplyManager.logAndUpdateCatchupStatus(true)
```

### startCatchup

```
fn startCatchup(configuration, archive):
    setState(LM_CATCHING_UP_STATE)
    ledgerApplyManager.startCatchup(configuration, archive)
```

### secondsSinceLastLedgerClose

```
fn secondsSinceLastLedgerClose() -> uint64:
    ct = lastClosedLedgerHeader.scpValue.closeTime
    if ct == 0: return 0
    now = app.timeNow()
    return max(0, now - ct)
```

---

### emitNextMeta

```
fn emitNextMeta():
    ASSERT: nextMetaToEmit exists
    ASSERT: metaStream or metaDebugStream exists

    if metaStream:
        metaStream.writeOne(nextMetaToEmit.getXDR())
        metaStream.flush()
    if metaDebugStream:
        metaDebugStream.writeOne(nextMetaToEmit.getXDR())
        metaDebugStream.flush()  "flush in case of crash"
    nextMetaToEmit = null
```

---

### ledgerCloseComplete

```
fn ledgerCloseComplete(lcl, calledViaExternalize, ledgerData,
                       upgradeApplied, inMemorySnapshotForInvariant):
    ASSERT: thread is main

    maybeRunSnapshotInvariantFromLedgerState(
        lastClosedLedgerState, inMemorySnapshotForInvariant)

    latestHeardFromNetwork = ledgerApplyManager.getLargestLedgerSeqHeard()
    latestQueuedToApply = ledgerApplyManager.getMaxQueuedToApply()

    if calledViaExternalize:
        ASSERT: lcl <= latestQueuedToApply
        ASSERT: latestQueuedToApply <= latestHeardFromNetwork

    doneApplying = (lcl == latestQueuedToApply)
    ASSERT: doneApplying OR config.parallelLedgerClose()
    if doneApplying:
        mCurrentlyApplyingLedger = false

    if latestHeardFromNetwork == lcl:
        moveToSynced()
        appliedLatest = true

    if calledViaExternalize:
        herder.lastClosedLedgerIncreased(appliedLatest, ledgerData.txSet, upgradeApplied)
```

**Calls**: [maybeRunSnapshotInvariantFromLedgerState](#mayberunsnapshotinvariantfromledgerstate)

### advanceLedgerStateAndPublish

```
fn advanceLedgerStateAndPublish(ledgerSeq, calledViaExternalize,
        ledgerData, newLedgerState, upgradeApplied, inMemorySnapshotForInvariant):
    ASSERT: thread is main

    db.clearPreparedStatementCache()

    advanceLastClosedLedgerState(newLedgerState)
    publishSorobanMetrics()

    historyManager.publishQueuedHistory()
    historyManager.logAndUpdatePublishStatus()

    "Clean up unreferenced buckets post-apply (under lock)"
    lock(ledgerStateMutex):
        bucketManager.forgetUnreferencedBuckets(getLastClosedLedgerHAS())

    ledgerCloseComplete(ledgerSeq, calledViaExternalize, ledgerData,
                        upgradeApplied, inMemorySnapshotForInvariant)
```

**Calls**: [advanceLastClosedLedgerState](#advancelastclosedledgerstate) | [ledgerCloseComplete](#ledgerclosecomplete)

---

### applyLedger

"This is the main entrypoint for the apply thread (and/or synchronous
 application happening on the main thread)."

```
fn applyLedger(ledgerData, calledViaExternalize):
    GUARD app.isStopping() → return

    "Complete any pending wasm-module-compilation"
    if applyState.isCompilationRunning():
        applyState.finishPendingCompilation()

    applyState.markStartOfApplying()

    ltx = LedgerTxn(root)
    header = ltx.loadHeader()
    prevHeader = header.current()
    prevHash = sha256(prevHeader)
    initialLedgerVers = header.current().ledgerVersion

    MUTATE header.ledgerSeq += 1
    MUTATE header.previousLedgerHash = prevHash

    txSet = ledgerData.getTxSet()

    "Fail if unsupported ledger version"
    GUARD header.ledgerVersion > config.LEDGER_PROTOCOL_VERSION →
        error("cannot apply ledger with not supported version")

    "Verify TxSet matches previous ledger"
    GUARD txSet.previousLedgerHash() != prevHash →
        error("txset mismatch")

    "Verify TxSet hash matches SCP value"
    GUARD txSet.getContentsHash() != ledgerData.value.txSetHash →
        error("corrupt transaction set")

    MUTATE header.scpValue = ledgerData.value

    applicableTxSet = txSet.prepareForApply(app, prevHeader)
    GUARD applicableTxSet is null → error("transaction set cannot be processed")

    "Maybe set up ledger close meta for streaming"
    ledgerCloseMeta = null
    if metaStream or metaDebugStream:
        if nextMetaToEmit exists:
            ASSERT: nextMetaToEmit.header.hash == prevHash
            emitNextMeta()
        ledgerCloseMeta = new LedgerCloseMetaFrame(header.ledgerVersion)
        ledgerCloseMeta.reserveTxProcessing(applicableTxSet.sizeTxTotal())
        ledgerCloseMeta.populateTxSet(txSet)

    "Process fees & seq nums, then apply transactions"
    prefetchTxSourceIds(root, applicableTxSet, config)
    mutableTxResults = processFeesSeqNums(applicableTxSet, ltx, ledgerCloseMeta, ledgerData)
        "NOTE: after this call, header is invalidated"
    txResultSet = applyTransactions(applicableTxSet, mutableTxResults, ltx, ledgerCloseMeta)

    "Append transaction set to history if configured"
    if config.MODE_STORES_HISTORY_MISC:
        historyManager.appendTransactionSet(ledgerSeq, txSet, txResultSet)

    MUTATE ltx.header.txSetResultHash = sha256(txResultSet)

    "Apply upgrades decided during consensus"
    "Must be done after applying transactions — txset was validated before upgrades"
    applyState.markStartOfCommitting()

    upgradeApplied = false
    for upgrade in sv.upgrades:
        lupgrade = deserialize(upgrade)
        valid = Upgrades.isValidForApply(upgrade, lupgrade, app, ltx)
        if valid == XDR_INVALID:
            continue  "unknown upgrade"
        if valid == INVALID:
            continue  "invalid upgrade"

        try:
            ltxUpgrade = LedgerTxn(ltx)
            Upgrades.applyTo(lupgrade, app, ltxUpgrade)
            changes = ltxUpgrade.getChanges()
            if ledgerCloseMeta:
                add UpgradeEntryMeta(lupgrade, changes) to meta
            ltxUpgrade.commit()
            upgradeApplied = true
        catch:
            "Exception during upgrade — continue"

    maybeNewVersion = ltx.header.ledgerVersion
    ledgerSeq = ltx.header.ledgerSeq

    appliedLedgerState = sealLedgerTxnAndStoreInBucketsAndDB(
        liveSnapshot, hotArchiveSnapshot, ltx, ledgerCloseMeta, initialLedgerVers)

    "NB: from now on ledger state may not change, but LCL still hasn't advanced"

    "Set network config on meta if already on soroban"
    if ledgerCloseMeta AND initialLedgerVers >= SOROBAN_PROTOCOL_VERSION:
        ledgerCloseMeta.setNetworkConfiguration(
            appliedLedgerState.getSorobanConfig(),
            config.EMIT_LEDGER_CLOSE_META_EXT_V1)

    "Verify expected hash if provided"
    if ledgerData.expectedHash exists:
        GUARD expectedHash != appliedLedgerState.header.hash →
            error("Local node's ledger corrupted during close")

    "Emit meta"
    if metaStream or metaDebugStream:
        ASSERT: ledgerCloseMeta exists
        ledgerCloseMeta.ledgerHeader() = appliedLedgerState.header
        nextMetaToEmit = ledgerCloseMeta
        emitNextMeta()

    "The next 8 steps happen in a subtle order:
     1) Queue history checkpoint (within current tx)
     2) Commit the current transaction
     3) Finalize checkpoint files (after commit)
     4) Start background eviction scan (after commit)
     5) Copy in-memory Soroban state for snapshot invariant
     6) Start queued checkpoint publishing
     7) GC unreferenced buckets
     8) Reflect newly closed ledger in LedgerManager/Herder state"

    "Step 1"
    historyManager.maybeQueueHistoryCheckpoint(ledgerSeq, maybeNewVersion)

    "Step 2"
    ltx.commit()

    "Step 3"
    historyManager.maybeCheckpointComplete(ledgerSeq)

    "Step 4"
    @version(≥20):  "SOROBAN_PROTOCOL_VERSION"
        bucketManager.startBackgroundEvictionScan(
            ledgerSeq + 1, initialLedgerVers, appliedLedgerState.sorobanConfig)

    applyState.markEndOfCommitting()

    "Step 5"
    inMemorySnapshotForInvariant = maybeCopySorobanStateForInvariant()

    "Steps 6, 7, 8"
    if threadIsMain():
        advanceLedgerStateAndPublish(ledgerSeq, calledViaExternalize,
            ledgerData, appliedLedgerState, upgradeApplied,
            inMemorySnapshotForInvariant)
    else:
        postOnMainThread(fn():
            advanceLedgerStateAndPublish(...))
```

**Calls**: [emitNextMeta](#emitnextmeta) | [processFeesSeqNums](#processfeesseqnums) | [applyTransactions](#applytransactions) | [sealLedgerTxnAndStoreInBucketsAndDB](#sealledgertxnandstoreinbucketsanddb) | [advanceLedgerStateAndPublish](#advanceledgerstateandpublish) | [maybeCopySorobanStateForInvariant](#maybecopySorobanstateforinvariant) | [Upgrades.applyTo](../herder/Upgrades.pc.md#applyto)

---

### setLastClosedLedger

"Half-apply that runs on main thread during bucket-apply phase of catchup.
 Updates LCL without having applied any txs."

```
fn setLastClosedLedger(lastClosed, rebuildInMemoryState):
    ASSERT: thread is main
    ASSERT: applyState is in SETTING_UP_STATE phase

    ltx = LedgerTxn(root)
    MUTATE ltx.header = lastClosed.header
    has = storePersistentStateAndLedgerHeaderInDB(header, appendToCheckpoint=false)
    ltx.commit()

    output = advanceBucketListSnapshotAndMakeLedgerState(lastClosed.header, has)
    advanceLastClosedLedgerState(output)

    @version(≥25):
        PubKeyUtils.enableRustDalekVerify()

    if rebuildInMemoryState:
        "Since we just got full bucket state during catchup,
         prime the tx-apply-state's module cache from LCL state"
        snapshot = lastClosedLedgerState.getBucketSnapshot()
        applyState.compileAllContractsInLedger(snapshot, ledgerVersion)
        applyState.populateInMemorySorobanState(snapshot, ledgerVersion)

    applyState.markEndOfSetupPhase()
```

**Calls**: [storePersistentStateAndLedgerHeaderInDB](#storepersistentstateandledgerheaderindb) | [advanceBucketListSnapshotAndMakeLedgerState](#advancebucketlistsnapshotandmakeledgerstate) | [advanceLastClosedLedgerState](#advancelastclosedledgerstate)

### manuallyAdvanceLedgerHeader

```
fn manuallyAdvanceLedgerHeader(header):
    GUARD !config.MANUAL_CLOSE OR !config.RUN_STANDALONE →
        error("May only manually advance with MANUAL_CLOSE and RUN_STANDALONE")

    has = HistoryArchiveState{ currentLedger: header.ledgerSeq }

    applyState.markStartOfApplying()
    applyState.markStartOfCommitting()
    applyState.manuallyAdvanceLedgerHeader(header)
    advanceLastClosedLedgerState(
        advanceBucketListSnapshotAndMakeLedgerState(header, has))
    applyState.markEndOfCommitting()
```

**Calls**: [advanceBucketListSnapshotAndMakeLedgerState](#advancebucketlistsnapshotandmakeledgerstate) | [advanceLastClosedLedgerState](#advancelastclosedledgerstate)

---

### processFeesSeqNums

```
fn processFeesSeqNums(txSet, ltxOuter, ledgerCloseMeta, ledgerData)
        -> list<MutableTxResult>:
    txResults = [] (reserve txSet.sizeTxTotal())
    index = 0

    ltx = LedgerTxn(ltxOuter)
    header = ltx.loadHeader().current()
    accToMaxSeq = {}  "map: AccountID → SequenceNumber"
    mergeSeen = false

    for phase in txSet.getPhasesInApplyOrder():
        for tx in phase:
            ltxTx = LedgerTxn(ltx)
            txResults.append(tx.processFeeSeqNum(ltxTx, txSet.getTxBaseFee(tx)))

            @version(≥19):
                accToMaxSeq[tx.sourceID] = max(existing, tx.seqNum)
                if mergeOpInTx(tx.rawOperations):
                    mergeSeen = true

            if ledgerCloseMeta:
                ledgerCloseMeta.pushTxFeeProcessing(ltxTx.getChanges())
            index += 1
            ltxTx.commit()

    @version(≥19):
        if mergeSeen:
            for (accountID, seqNum) in accToMaxSeq:
                ltxe = loadMaxSeqNumToApply(ltx, accountID)
                GUARD ltxe exists → error("found unexpected MAX_SEQ_NUM_TO_APPLY")
                gle = InternalLedgerEntry(MAX_SEQ_NUM_TO_APPLY)
                gle.sourceAccount = accountID
                gle.maxSeqNum = seqNum
                GUARD ltx.create(gle) fails → error("create failed")

    ltx.commit()
    return txResults
```

**Calls**: [mergeOpInTx](#helper-mergeopintx)

---

### prefetchTxSourceIds

```
fn prefetchTxSourceIds(ltx, txSet, config):
    if config.PREFETCH_BATCH_SIZE > 0 AND !config.allBucketsInMemory():
        keys = set()
        for phase in txSet.getPhases():
            for tx in phase:
                tx.insertKeysForFeeProcessing(keys)
        ltx.prefetch(keys)
```

### prefetchTransactionData

```
fn prefetchTransactionData(ltx, txSet, config):
    if config.PREFETCH_BATCH_SIZE > 0 AND !config.allBucketsInMemory():
        keys = set()
        for phase in txSet.getPhases():
            for tx in phase:
                tx.insertKeysForTxApply(keys)
        ltx.prefetch(keys)
```

---

### applyTransactions

```
fn applyTransactions(txSet, mutableTxResults, ltx, ledgerCloseMeta)
        -> TransactionResultSet:
    numTxs = txSet.sizeTxTotal()
    numOps = txSet.sizeOpTotal()
    ASSERT: numTxs == mutableTxResults.size()
    index = 0

    txResultSet = TransactionResultSet{results: [] (reserve numTxs)}

    prefetchTransactionData(root, txSet, config)
    phases = txSet.getPhasesInApplyOrder()
    sorobanBasePrngSeed = txSet.getContentsHash()

    enableTxMeta = (ledgerCloseMeta != null)

    sorobanConfig = null
    @version(≥20):  "SOROBAN_PROTOCOL_VERSION"
        sorobanConfig = SorobanNetworkConfig.loadFromLedger(ltx)

    applyStages = []

    for phase in phases:
        if phase.isParallel():
            ASSERT: sorobanConfig has value
            applyParallelPhase(phase, applyStages, mutableTxResults, index,
                               ltx, enableTxMeta, sorobanConfig, sorobanBasePrngSeed)
        else:
            applySequentialPhase(phase, mutableTxResults, index, ltx,
                                 enableTxMeta, sorobanConfig, sorobanBasePrngSeed,
                                 ledgerCloseMeta, txResultSet)

    processPostTxSetApply(phases, applyStages, ltx, ledgerCloseMeta, txResultSet)

    logTxApplyMetrics(ltx, numTxs, numOps)
    return txResultSet
```

**Calls**: [prefetchTransactionData](#prefetchtransactiondata) | [applyParallelPhase](#applyparallelphase) | [applySequentialPhase](#applysequentialphase) | [processPostTxSetApply](#processposttxsetapply) | [logTxApplyMetrics](#logtxapplymetrics)

---

### applyParallelPhase

```
fn applyParallelPhase(phase, applyStages, mutableTxResults, index,
                      ltx, enableTxMeta, sorobanConfig, sorobanBasePrngSeed):
    txSetStages = phase.getParallelStages()
    applyStages.reserve(txSetStages.size())

    for stage in txSetStages:
        applyClusters = []
        for cluster in stage:
            applyCluster = []
            for tx in cluster:
                mutableTxResult = mutableTxResults[index]
                applyCluster.append(TxBundle(
                    app, tx, mutableTxResult, ltx.header.ledgerVersion,
                    index, enableTxMeta))
                index += 1

                "Emit fee event before applying"
                applyCluster.last().effects.meta.txEventManager
                    .newFeeEvent(tx.feeSourceID, mutableTxResult.feeCharged,
                                 BEFORE_ALL_TXS)

            applyClusters.append(applyCluster)
        applyStages.append(applyClusters)

    applySorobanStages(app, ltx, applyStages, sorobanConfig, sorobanBasePrngSeed)
    "meta will be processed in processPostTxSetApply"
```

**Calls**: [applySorobanStages](#applysorobanstages)

### applySequentialPhase

```
fn applySequentialPhase(phase, mutableTxResults, index, ltx,
        enableTxMeta, sorobanConfig, sorobanBasePrngSeed,
        ledgerCloseMeta, txResultSet):

    for tx in phase:
        mutableTxResult = mutableTxResults[index]
        tm = TransactionMetaBuilder(enableTxMeta, tx, ltx.header.ledgerVersion, app)

        "Emit fee event before applying"
        tm.txEventManager.newFeeEvent(tx.feeSourceID, mutableTxResult.feeCharged,
                                       BEFORE_ALL_TXS)

        subSeed = sorobanBasePrngSeed
        if tx.isSoroban():
            subSeed = subSha256(sorobanBasePrngSeed, uint64(index))

        tx.apply(app, ltx, tm, mutableTxResult, sorobanConfig, subSeed)
        tx.processPostApply(app, ltx, tm, mutableTxResult)

        tm.maybeSetRefundableFeeMeta(mutableTxResult.getRefundableFeeTracker())

        processResultAndMeta(ledgerCloseMeta, index, tm, tx, mutableTxResult, txResultSet)
        index += 1
```

**Calls**: [processResultAndMeta](#processresultandmeta)

---

### applySorobanStages

```
fn applySorobanStages(app, ltx, stages, sorobanConfig, sorobanBasePrngSeed):
    globalParState = GlobalParallelApplyLedgerState(
        app, ltx, stages, applyState.inMemorySorobanState, sorobanConfig)

    "LedgerTxn is not passed into applySorobanStage, so header
     won't be updated while we apply"
    header = ltx.loadHeader().current()

    for stage in stages:
        applySorobanStage(app, header, globalParState, stage, sorobanBasePrngSeed)

    globalParState.commitChangesToLedgerTxn(ltx)
```

**Calls**: [applySorobanStage](#applysorobanstage)

### applySorobanStage

```
fn applySorobanStage(app, header, globalParState, stage, sorobanBasePrngSeed):
    config = app.getConfig()
    ledgerInfo = getParallelLedgerInfo(app, header)

    threadStates = applySorobanStageClustersInParallel(
        app, stage, globalParState, sorobanBasePrngSeed, config, ledgerInfo)

    checkAllTxBundleInvariants(app, stage, config, ledgerInfo, header)

    globalParState.commitChangesFromThreads(app, threadStates, stage)
```

**Calls**: [applySorobanStageClustersInParallel](#applysorobanstageclustersinparallel) | [checkAllTxBundleInvariants](#checkalltxbundleinvariants)

### applySorobanStageClustersInParallel

```
fn applySorobanStageClustersInParallel(app, stage, globalState,
        sorobanBasePrngSeed, config, ledgerInfo) -> list<ThreadState>:

    threadFutures = []
    for i in 0..stage.numClusters():
        cluster = stage.getCluster(i)
        threadState = new ThreadParallelApplyLedgerState(app, globalState, cluster)
        threadFutures.append(
            async(applyThread, app, threadState, cluster, config, ledgerInfo,
                  sorobanBasePrngSeed))

    threadStates = []
    for future in threadFutures:
        ASSERT: future is valid
        result = future.get()  "propagates exceptions"
        threadStates.append(result)

    return threadStates
```

**Calls**: [applyThread](#applythread)

### applyThread

```
fn applyThread(app, threadState, cluster, config, ledgerInfo,
               sorobanBasePrngSeed) -> ThreadState:

    for txBundle in cluster:
        txSubSeed = subSha256(sorobanBasePrngSeed, txBundle.txNum)
        threadState.flushRoTTLBumpsInTxWriteFootprint(txBundle)

        res = txBundle.tx.parallelApply(
            app, threadState, config, ledgerInfo, txBundle.resPayload,
            sorobanMetrics, txSubSeed, txBundle.effects)

        if res.success:
            threadState.commitChangesFromSuccessfulOp(res, txBundle)
        else:
            ASSERT: !txBundle.resPayload.isSuccess()

    threadState.flushRemainingRoTTLBumps()
    return threadState
```

### Helper: getParallelLedgerInfo

```
fn getParallelLedgerInfo(app, lh) -> ParallelLedgerInfo:
    return {lh.ledgerVersion, lh.ledgerSeq, lh.baseReserve,
            lh.scpValue.closeTime, app.getNetworkID()}
```

### checkAllTxBundleInvariants

```
fn checkAllTxBundleInvariants(app, stage, config, ledgerInfo, header):
    for txBundle in stage:
        if txBundle.resPayload.isSuccess():
            "Soroban txs don't modify header, so pass current as both"
            txBundle.effects.setDeltaHeader(header)
            app.checkOnOperationApply(
                txBundle.tx.rawOperations[0],
                txBundle.resPayload.getOpResultAt(0),
                txBundle.effects.getDelta(),
                txBundle.effects.meta.getOperationMetaBuilderAt(0)
                    .getEventManager().getEvents())
            "will abort on InvariantDoesNotHold"

        "We don't call processPostApply for post-v23 transactions because
         it is currently a no-op for those"

        txBundle.effects.meta.maybeSetRefundableFeeMeta(
            txBundle.resPayload.getRefundableFeeTracker())
```

---

### processResultAndMeta

```
fn processResultAndMeta(ledgerCloseMeta, txIndex, txMetaBuilder,
                         tx, result, txResultSet):
    resultPair = {
        transactionHash: tx.getContentsHash(),
        result: result.getXDR(),
    }

    if result.isSuccess():
        if tx.isSoroban(): metrics.sorobanTxApplySucceeded.inc()
        metrics.txApplySucceeded.inc()
    else:
        if tx.isSoroban(): metrics.sorobanTxApplyFailed.inc()
        metrics.txApplyFailed.inc()

    txResultSet.results.append(resultPair)

    if ledgerCloseMeta:
        metaXDR = txMetaBuilder.finalize(result.isSuccess())
        ledgerCloseMeta.setTxProcessingMetaAndResultPair(metaXDR, resultPair, txIndex)
```

### processPostTxSetApply

```
fn processPostTxSetApply(phases, applyStages, ltx, ledgerCloseMeta, txResultSet):
    for phase in phases:
        if phase.isParallel():
            for stage in applyStages:
                for txBundle in stage:
                    ltxInner = LedgerTxn(ltx)
                    txBundle.tx.processPostTxSetApply(
                        app, ltxInner, txBundle.resPayload,
                        txBundle.effects.meta.txEventManager)

                    if ledgerCloseMeta:
                        ledgerCloseMeta.setPostTxApplyFeeProcessing(
                            ltxInner.getChanges(), txBundle.txNum)
                    ltxInner.commit()

                    "setPostTxApplyFeeProcessing can update feeCharged"
                    processResultAndMeta(ledgerCloseMeta, txBundle.txNum,
                        txBundle.effects.meta, txBundle.tx,
                        txBundle.resPayload, txResultSet)
        "Non-parallel path does not use processPostTxSetApply currently"
```

**Calls**: [processResultAndMeta](#processresultandmeta)

---

### advanceLastClosedLedgerState

```
fn advanceLastClosedLedgerState(newLedgerState):
    ASSERT: thread is main
    ASSERT: newLedgerState is not null
    mLastClosedLedgerState = newLedgerState
```

### advanceBucketListSnapshotAndMakeLedgerState

```
fn advanceBucketListSnapshotAndMakeLedgerState(header, has) -> LedgerState:
    ledgerHash = sha256(header)
    lcl = { header: header, hash: ledgerHash }

    liveSnapshot = BucketListSnapshot(bucketManager.liveBucketList, header)
    hotArchiveSnapshot = BucketListSnapshot(bucketManager.hotArchiveBucketList, header)

    "Updating BL snapshot is thread-safe"
    bucketSnapshotManager.updateCurrentSnapshot(liveSnapshot, hotArchiveSnapshot)

    return CompleteConstLedgerState(
        copySearchableLiveBucketListSnapshot(),
        copySearchableHotArchiveBucketListSnapshot(),
        lcl, has)
```

---

### storePersistentStateAndLedgerHeaderInDB

```
fn storePersistentStateAndLedgerHeaderInDB(header, appendToCheckpoint) -> HAS:
    hash = sha256(header)
    ASSERT: hash is not zero

    persistentState.setState(kLastClosedLedger, hexEncode(hash))

    bl = bucketManager.getLiveBucketList()

    @version(≥FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
        hotBl = bucketManager.getHotArchiveBucketList()
        has = HistoryArchiveState(header.ledgerSeq, bl, hotBl, networkPassphrase)
    @version(<FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
        has = HistoryArchiveState(header.ledgerSeq, bl, networkPassphrase)

    persistentState.setState(kHistoryArchiveState, has.toString())
    LedgerHeaderUtils.storeInDatabase(db, header)

    if appendToCheckpoint:
        historyManager.appendLedgerHeader(header)

    return has
```

---

### finalizeLedgerTxnChanges

```
fn finalizeLedgerTxnChanges(lclSnapshot, lclHotArchiveSnapshot, ltx,
                             ledgerCloseMeta, lh, initialLedgerVers):
    "Protected by mutex from caller (sealLedgerTxnAndStoreInBucketsAndDB)"

    @version(≥20):  "SOROBAN_PROTOCOL_VERSION, based on initialLedgerVers"
        sorobanConfig = SorobanNetworkConfig.loadFromLedger(ltx)
        keys = ltx.getAllTTLKeysWithoutSealing()
        ltxEvictions = LedgerTxn(ltx)

        evictedState = bucketManager.resolveBackgroundEvictionScan(
            ltxEvictions, lh.ledgerSeq, keys, initialLedgerVers, sorobanConfig)

        @version(≥FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
            "based on initialLedgerVers"
            restoredHotArchiveKeys = []
            for (key, entry) in ltxEvictions.getRestoredHotArchiveKeys():
                if key.type in {CONTRACT_DATA, CONTRACT_CODE}:
                    restoredHotArchiveKeys.append(key)

            invariantManager.checkOnLedgerCommit(
                lclSnapshot, lclHotArchiveSnapshot,
                evictedState.archivedEntries, evictedState.deletedKeys,
                restoredHotArchiveKeyMap, restoredLiveBucketListKeys)

            isP24UpgradeLedger =
                initialLedgerVers < V_24 AND lh.ledgerVersion >= V_24
            if isP24UpgradeLedger AND isProductionNetwork:
                "Apply P23 hot archive bug fix"
                addHotArchiveBatchWithP23HotArchiveFix(
                    ltxEvictions, app, lh, evictedState.archivedEntries,
                    restoredHotArchiveKeys)
            else:
                bucketManager.addHotArchiveBatch(
                    app, lh, evictedState.archivedEntries, restoredHotArchiveKeys)
                "Validate evicted entries against P23 corruption data if configured"
                if protocol23CorruptionDataVerifier exists:
                    verifier.verifyArchivalOfCorruptedEntry(
                        evictedState, app, lh.ledgerSeq, lh.ledgerVersion)

        if ledgerCloseMeta:
            ledgerCloseMeta.populateEvictedEntries(evictedState)

        applyState.evictFromModuleCache(lh.ledgerVersion, evictedState)
        ltxEvictions.commit()

        "Snapshot state size *before* flushing updated entries.
         So snapshot at ledger N has state size for ledger N-1."
        SorobanNetworkConfig.maybeSnapshotSorobanStateSize(
            lh.ledgerSeq, applyState.getSorobanInMemoryStateSize(), ltx, app)

    "Load most up-to-date config (post-upgrade) for final state update"
    finalSorobanConfig = null
    if lh.ledgerVersion >= SOROBAN_PROTOCOL_VERSION:
        finalSorobanConfig = SorobanNetworkConfig.loadFromLedger(ltx)

    "NB: getAllEntries seals the ltx"
    (initEntries, liveEntries, deadEntries) = ltx.getAllEntries()

    applyState.addAnyContractsToModuleCache(lh.ledgerVersion, initEntries)
    applyState.addAnyContractsToModuleCache(lh.ledgerVersion, liveEntries)

    bucketManager.addLiveBatch(app, lh, initEntries, liveEntries, deadEntries)
    applyState.updateInMemorySorobanState(
        initEntries, liveEntries, deadEntries, lh, finalSorobanConfig)
```

**Calls**: [evictFromModuleCache](#applystate-evictfrommodulecache) | [addAnyContractsToModuleCache](#applystate-addanycontractstomodulecache) | [updateInMemorySorobanState](#applystate-updateinmemorysorobanstate) | [addHotArchiveBatch](../bucket/BucketManager.pc.md#addhotarchivebatch) | [addLiveBatch](../bucket/BucketManager.pc.md#addlivebatch)

---

### sealLedgerTxnAndStoreInBucketsAndDB

"Note: There is a subtle bug in the upgrade path where initial ledgerVers
 is used in some places during close, and the upgraded ledgerVers in others.
 Must use initialLedgerVers for checking feature availability vs upgraded
 version in the header."

```
fn sealLedgerTxnAndStoreInBucketsAndDB(lclSnapshot, lclHotArchiveSnapshot,
        ltx, ledgerCloseMeta, initialLedgerVers) -> LedgerState:
    lock(ledgerStateMutex)

    ledgerHeader = ltx.loadHeader().current()

    finalizeLedgerTxnChanges(lclSnapshot, lclHotArchiveSnapshot, ltx,
                              ledgerCloseMeta, ledgerHeader, initialLedgerVers)

    res = null
    ltx.unsealHeader(fn(lh):
        bucketManager.snapshotLedger(lh)
        has = storePersistentStateAndLedgerHeaderInDB(lh, appendToCheckpoint=true)
        res = advanceBucketListSnapshotAndMakeLedgerState(lh, has)
    )

    ASSERT: res is not null

    @version(≥REUSABLE_SOROBAN_MODULE_CACHE_PROTOCOL_VERSION):
        "based on initialLedgerVers"
        applyState.maybeRebuildModuleCache(res.getBucketSnapshot(), initialLedgerVers)

    return res
```

**Calls**: [finalizeLedgerTxnChanges](#finalizeledgertxnchanges) | [storePersistentStateAndLedgerHeaderInDB](#storepersistentstateandledgerheaderindb) | [advanceBucketListSnapshotAndMakeLedgerState](#advancebucketlistsnapshotandmakeledgerstate) | [maybeRebuildModuleCache](#applystate-mayberebuildmodulecache)

---

### logTxApplyMetrics

```
fn logTxApplyMetrics(ltx, numTxs, numOps):
    ledgerSeq = ltx.loadHeader().current().ledgerSeq
    hitRate = root.getPrefetchHitRate() * 100
```

---

## Summary

| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~3047 | ~680 |
| Functions | ~50 | 40 |
| Key areas | Ledger close, tx apply, genesis, catchup restore, BucketList commit, Soroban parallel apply, module cache management | All covered |
