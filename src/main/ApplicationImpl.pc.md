## Pseudocode: main/ApplicationImpl.cpp

### Constants

```
CONST SHUTDOWN_DELAY_SECONDS = 1 // delay before final IO context shutdown
```

---

### ApplicationImpl (constructor)

```
fn ApplicationImpl(clock, config):
    "Allocate one worker to eviction when background eviction enabled"
    store clock reference
    store config
    create worker IO context with (config.WORKER_THREADS - 1) threads
    create eviction IO context with 1 thread
    create work guards for worker and eviction IO contexts

    if config.BACKGROUND_OVERLAY_PROCESSING:
        create overlay IO context with 1 thread
        create overlay work guard

    if config.parallelLedgerClose():
        create ledger-close IO context with 1 thread
        create ledger-close work guard

    set mStarted = false
    set mStopping = false
    register signal handlers for SIGINT, SIGQUIT, SIGTERM

    seed random from clock
    mNetworkID = sha256(config.NETWORK_PASSPHRASE)

    on signal received:
        call gracefulStop()

    ASSERT: config.WORKER_THREADS > 0
    ASSERT: eviction IO context exists

    register current thread as MAIN type

    "Allocate one thread for Eviction scan"
    spawn eviction thread (medium priority) → runs eviction IO context
    register eviction thread as EVICTION type
    decrement remaining thread count

    for each remaining worker thread:
        spawn thread (low priority) → runs worker IO context
        register thread as WORKER type

    if config.BACKGROUND_OVERLAY_PROCESSING:
        "Keep priority unchanged as overlay processes time-sensitive tasks"
        spawn overlay thread → runs overlay IO context
        register thread as OVERLAY type

    if config.parallelLedgerClose():
        spawn ledger-close thread → runs ledger-close IO context
        register thread as APPLY type
```

**Calls**: [gracefulStop](#gracefulstop)

---

### Helper: maybeRebuildLedger

```
fn maybeRebuildLedger(app, applyBuckets):
    ps = app.getPersistentState()
    if ps.shouldRebuildForOfferTable():
        clear prepared statement cache
        begin database transaction
        drop offers from ledger txn root
        commit transaction

        "No transaction is needed. ApplyBucketsWork breaks the apply into many
         small chunks, each of which has its own transaction. If it fails at
         some point in the middle, then rebuildledger will not be cleared so
         this will run again on next start up."
        if applyBuckets:
            if not applyBucketsForLCL(app):
                FAIL "Could not rebuild ledger tables"

    ps.clearRebuildForOfferTable()
```

**Calls**: [applyBucketsForLCL](ApplicationUtils.pc.md#applybucketsforlcl)

---

### initialize

```
fn initialize(createNewDB, forceRebuild):
    "Subtle: initialize the bucket manager first before initializing the
     database. This is needed as some modes in core (such as in-memory) use a
     small database inside the bucket directory."
    create AppConnector
    create BucketManager

    initNewDB = createNewDB OR (database URL is ":memory:")
    if initNewDB:
        bucketManager.dropAll()

    create Database
    create PersistentState
    create OverlayManager
    create LedgerManager
    create Herder
    create HerderPersistence
    create LedgerApplyManager
    create HistoryArchiveManager
    create HistoryManager
    create InvariantManager
    create Maintainer
    create WorkScheduler
    create BanManager
    create StatusManager

    "Load Protocol 23 corruption data if path to CSV is specified"
    if config.PATH_TO_PROTOCOL_23_CORRUPTION_FILE is not empty:
        create Protocol23CorruptionDataVerifier
        if not verifier.loadFromFile(path):
            FAIL "Failed to load Protocol 23 corruption file"

    if config.BACKFILL_STELLAR_ASSET_EVENTS:
        create Protocol23CorruptionEventReconciler(networkID)

    create LedgerTxnRoot with config.ENTRY_CACHE_SIZE, config.PREFETCH_BATCH_SIZE

    register invariants:
        - BucketListIsConsistentWithDatabase
        - AccountSubEntriesCountIsValid
        - ConservationOfLumens
        - LedgerEntryIsValid
        - LiabilitiesMatchOffers
        - SponsorshipCountIsValid
        - ConstantProductInvariant
        - EventsAreConsistentWithEntryDiffs
        - ArchivedStateConsistency

    enableInvariantsFromConfig()

    if initNewDB:
        newDB()
    else:
        upgradeToCurrentSchemaAndMaybeRebuildLedger(applyBuckets=true, forceRebuild)

    "Subtle: process manager should come to existence _after_ BucketManager
     initialization and newDB run, as it relies on tmp dir created in the
     constructor"
    create ProcessManager
    create CommandHandler
```

**Calls**: [newDB](#newdb) | [upgradeToCurrentSchemaAndMaybeRebuildLedger](#upgradetocurrentschemaandmayberebuildledger) | [enableInvariantsFromConfig](#enableinvariantsfromconfig)

---

### resetLedgerState

```
fn resetLedgerState():
    [TEST-ONLY] if config.MODE_USES_IN_MEMORY_LEDGER:
        reset in-memory ledger txn root and never-committing txn
    else:
        delete all offers modified on or after ledger 0
```

---

### newDB

```
fn newDB():
    database.initialize()
    upgradeToCurrentSchemaAndMaybeRebuildLedger(applyBuckets=false, forceRebuild=true)
    ledgerManager.startNewLedger()
```

**Calls**: [upgradeToCurrentSchemaAndMaybeRebuildLedger](#upgradetocurrentschemaandmayberebuildledger)

---

### upgradeToCurrentSchemaAndMaybeRebuildLedger

```
fn upgradeToCurrentSchemaAndMaybeRebuildLedger(applyBuckets, forceRebuild):
    if forceRebuild:
        persistentState.setRebuildForOfferTable()

    database.upgradeToCurrentSchema()
    maybeRebuildLedger(self, applyBuckets)
```

**Calls**: [maybeRebuildLedger](#helper-mayberebuildledger)

---

### validateAndLogConfig

```
fn validateAndLogConfig():
    GUARD config.FORCE_SCP AND NOT config.NODE_IS_VALIDATOR
        → FAIL "FORCE_SCP is set but NODE_IS_VALIDATOR not set"

    isNetworkedValidator = config.NODE_IS_VALIDATOR AND NOT config.RUN_STANDALONE

    GUARD config.ENABLE_SOROBAN_DIAGNOSTIC_EVENTS AND isNetworkedValidator
        → FAIL "ENABLE_SOROBAN_DIAGNOSTIC_EVENTS on networked validator"

    GUARD config.METADATA_OUTPUT_STREAM != "" AND isNetworkedValidator
        → FAIL "METADATA_OUTPUT_STREAM on networked validator"

    pageSizeExp = config.BUCKETLIST_DB_INDEX_PAGE_SIZE_EXPONENT
    CONST PAGE_SIZE_MIN_EXPONENT = 8   // 256 bytes minimum
    CONST PAGE_SIZE_MAX_EXPONENT = 31  // avoid overflow

    if pageSizeExp != 0:
        GUARD pageSizeExp < PAGE_SIZE_MIN_EXPONENT
            → FAIL "must be at least 8 or 0 for individual entry indexing"
        GUARD pageSizeExp > PAGE_SIZE_MAX_EXPONENT
            → FAIL "must be less than 32"

    if config.HTTP_QUERY_PORT != 0:
        GUARD isNetworkedValidator
            → FAIL "HTTP_QUERY_PORT on networked validator"
        GUARD config.HTTP_QUERY_PORT == config.HTTP_PORT
            → FAIL "HTTP_QUERY_PORT must differ from HTTP_PORT"
        GUARD config.QUERY_THREAD_POOL_SIZE == 0
            → FAIL "HTTP_QUERY_PORT requires QUERY_THREAD_POOL_SIZE > 0"

    if historyArchiveManager.publishEnabled():
        GUARD NOT config.MODE_STORES_HISTORY_MISC
            → FAIL "not configured to store history but archives are writable"

    GUARD config.QUORUM_SET.threshold == 0
        → FAIL "Quorum not configured"

    config.logBasicInfo()
```

---

### startServices

```
fn startServices():
    invariantManager.start(ledgerManager)

    "restores Herder's state before starting overlay"
    herder.start()
    maintainer.start()

    if config.MODE_AUTO_STARTS_OVERLAY:
        overlayManager.start()

    npub = historyManager.publishQueuedHistory()

    if config.FORCE_SCP:
        herder.bootstrap()

    if config.AUTOMATIC_SELF_CHECK_PERIOD != 0:
        scheduleSelfCheck(waitUntilNextCheckpoint=true)

    if config.TESTING_UPGRADE_DATETIME is set:
        herder.setUpgrades(config)
```

**Calls**: [scheduleSelfCheck](#scheduleselfcheck)

---

### start

```
fn start():
    GUARD mStarted → return (skip)

    mStarted = true
    ledgerManager.loadLastKnownLedger()

    lcl = ledgerManager.getLastClosedLedgerHeader()
    @version(>=25):
        enable Rust Dalek signature verification

    startServices()
```

**Calls**: [startServices](#startservices)

---

### idempotentShutdown

```
fn idempotentShutdown(forgetBuckets):
    "Graceful shutdown sequence:
     Perform a graceful shutdown by first signaling all managers to stop
     scheduling new work, then stopping the main-thread io_service to prevent
     further dispatch. Once no new tasks can be queued, release the io_context
     work guard so worker threads exit naturally after completing their
     current tasks. Drain any remaining operations while the application state
     is still valid, join all worker threads, and finally allow destructors to
     run once no asynchronous activity remains."

    "Shutdown state-modifying ledger close thread first, while all subsystems
     are live and valid."
    shutdownThread(ledgerCloseThread, ledgerCloseWork, "ledger close")

    if overlayManager exists:
        overlayManager.shutdown()

    cancel self-check timer
    shutdownWorkScheduler()

    if processManager exists:
        processManager.shutdown()

    if bucketManager exists:
        if forgetBuckets:
            "This call happens in shutdown -- before destruction -- so that we
             can be sure other subsystems (ledger etc.) are still alive and we
             can call into them to figure out which buckets _are_ referenced."
            bucketManager.forgetUnreferencedBuckets(
                ledgerManager.getLastClosedLedgerHAS())
        bucketManager.shutdown()

    if herder exists:
        herder.shutdown()

    shutdownMainIOContext()
    joinAllThreads()
```

**Calls**: [shutdownThread](#shutdownthread) | [shutdownWorkScheduler](#shutdownworkscheduler) | [shutdownMainIOContext](#shutdownmainioncontext) | [joinAllThreads](#joinallthreads)

---

### ~ApplicationImpl (destructor)

```
fn ~ApplicationImpl():
    mStopping = true
    try:
        idempotentShutdown(forgetBuckets=false)
    catch any exception:
        (ignore, log only)
    reportCfgMetrics()
```

**Calls**: [idempotentShutdown](#idempotentshutdown) | [reportCfgMetrics](#reportcfgmetrics)

---

### gracefulStop

```
fn gracefulStop():
    ASSERT: current thread is main thread
    GUARD mStopping → return (already stopping)

    mStopping = true
    idempotentShutdown(forgetBuckets=true)

    schedule timer for SHUTDOWN_DELAY_SECONDS:
        on expiry → shutdownMainIOContext()
```

**Calls**: [idempotentShutdown](#idempotentshutdown) | [shutdownMainIOContext](#shutdownmainioncontext)

---

### shutdownMainIOContext

```
fn shutdownMainIOContext():
    virtualClock.shutdown()
```

---

### shutdownWorkScheduler

```
fn shutdownWorkScheduler():
    if workScheduler exists:
        workScheduler.shutdown()
```

---

### shutdownThread

```
fn shutdownThread(threadPtr, workPtr, threadName) -> bool:
    if thread exists:
        "We never strictly stop the worker IO service, just release the
         work-lock that keeps the worker threads alive. This gives them the
         chance to finish any work that the main thread queued."
        if work guard exists:
            release work guard
        join thread
        destroy thread
        return true
    return false
```

---

### joinAllThreads

```
fn joinAllThreads():
    joined = 0
    joined += shutdownThread(ledgerCloseThread, ledgerCloseWork, "ledger close")
    for each worker thread:
        joined += shutdownThread(worker, workerWork, "worker")
    clear worker threads list
    joined += shutdownThread(overlayThread, overlayWork, "overlay")
    joined += shutdownThread(evictionThread, evictionWork, "eviction")
```

**Calls**: [shutdownThread](#shutdownthread)

---

### manualClose

```
fn manualClose(manualLedgerSeq, manualCloseTime) -> string:
    ASSERT: current thread is main thread

    "Manual close only makes sense for validating nodes"
    GUARD NOT config.NODE_IS_VALIDATOR
        → FAIL "requires NODE_IS_VALIDATOR"

    if config.MANUAL_CLOSE:
        targetLedgerSeq = targetManualCloseLedgerSeqNum(manualLedgerSeq)

        if config.RUN_STANDALONE:
            setManualCloseVirtualTime(manualCloseTime)
            advanceToLedgerBeforeManualCloseTarget(targetLedgerSeq)
        else:
            "These may only be specified if RUN_STANDALONE is configured."
            ASSERT: manualCloseTime is not set
            ASSERT: manualLedgerSeq is not set

        herder.triggerNextLedger(targetLedgerSeq, force=true)

        if config.RUN_STANDALONE:
            newLedgerSeq = ledgerManager.getLastClosedLedgerNum()
            GUARD newLedgerSeq != targetLedgerSeq
                → FAIL "Standalone manual close failed to produce expected sequence number"
            return "Manually closed ledger with sequence {targetLedgerSeq} and closeTime {closeTime}"

        return "Manually triggered a ledger close with sequence number {targetLedgerSeq}"

    else if NOT config.FORCE_SCP:
        herder.setInSyncAndTriggerNextLedger()
        return "Triggered a new consensus round"

    FAIL "Set MANUAL_CLOSE=true or use --wait-for-consensus flag"
```

**Calls**: [targetManualCloseLedgerSeqNum](#targetmanualcloseledgerseqnum) | [setManualCloseVirtualTime](#setmanualclosevirtualtime) | [advanceToLedgerBeforeManualClosetarget](#advancetoledgerbeforemanualclosetarget)

---

### targetManualCloseLedgerSeqNum

```
fn targetManualCloseLedgerSeqNum(explicitlyProvidedSeqNum) -> uint32:
    startLedgerSeq = ledgerManager.getLastClosedLedgerNum()
    "-1: after externalizing we want to make sure that we don't reason about
     ledgers that overflow int32"
    CONST MAX_LEDGER_SEQ = INT32_MAX - 1

    "The scphistory stores ledger sequence numbers as INTs."
    GUARD startLedgerSeq >= MAX_LEDGER_SEQ
        → FAIL "already at max"

    nextLedgerSeq = startLedgerSeq + 1

    if explicitlyProvidedSeqNum is set:
        GUARD explicitlyProvidedSeqNum > MAX_LEDGER_SEQ
            → FAIL "beyond max"
        GUARD explicitlyProvidedSeqNum <= startLedgerSeq
            → FAIL "must exceed current sequence number"

    return explicitlyProvidedSeqNum if set, else nextLedgerSeq
```

---

### setManualCloseVirtualTime

```
fn setManualCloseVirtualTime(explicitlyProvidedCloseTime):
    CONST FIRST_SECOND_OF_YEAR_2200_GMT = 7_258_118_400
    "Documented limit prevents runtime overflow in Herder"

    lastCloseTime = ledgerManager.getLastClosedLedgerHeader().header.scpValue.closeTime
    now = clock.system_now() as time_t
    nextCloseTime = max(now, lastCloseTime + 1)
    CONST MAX_CLOSE_TIME = FIRST_SECOND_OF_YEAR_2200_GMT

    if explicitlyProvidedCloseTime is set:
        GUARD explicitlyProvidedCloseTime < nextCloseTime
            → FAIL "Manual close time too early"
        nextCloseTime = explicitlyProvidedCloseTime
    else:
        "Without an explicitly-provided closeTime, imitate what
         HerderImpl::triggerNextLedger() would do in REAL_TIME
         (unless that would move the virtual clock backwards)."
        defaultNextCloseTime = system_clock.now() as time_t
        nextCloseTime = max(nextCloseTime, defaultNextCloseTime)

    GUARD nextCloseTime > MAX_CLOSE_TIME
        → FAIL "would exceed max"

    clock.setCurrentVirtualTime(nextCloseTime)
```

---

### advanceToLedgerBeforeManualCloseTarget

```
fn advanceToLedgerBeforeManualCloseTarget(targetLedgerSeq):
    if targetLedgerSeq != ledgerManager.getLastClosedLedgerNum() + 1:
        open LedgerTxn on root
        MUTATE header.ledgerSeq = targetLedgerSeq - 1
        ledgerManager.manuallyAdvanceLedgerHeader(header)
        commit txn
        herder.forceSCPStateIntoSyncWithLastClosedLedger()
```

---

### scheduleSelfCheck

```
fn scheduleSelfCheck(waitUntilNextCheckpoint) -> work:
    "Ensure the timer is re-triggered no matter what."
    if config.AUTOMATIC_SELF_CHECK_PERIOD != 0:
        set timer to re-call scheduleSelfCheck after period

    "We store any self-check that gets scheduled so that a second call to
     schedule a self-check while one is running returns the running one."
    if existing self-check is still running:
        return existing

    lhhe = ledgerManager.getLastClosedLedgerHeader()

    seq = [historyArchiveReportWork]

    checkLedger = historyArchiveManager.getCheckLedgerHeaderWork(lhhe)

    if waitUntilNextCheckpoint:
        "Delay until a second full checkpoint-period after the next checkpoint
         publication. The captured lhhe should usually be published by then."
        targetLedger = firstLedgerAfterCheckpointContaining(lhhe.header.ledgerSeq)
        targetLedger = firstLedgerAfterCheckpointContaining(targetLedger)
        wrap checkLedger in ConditionalWork that waits until LCL > targetLedger
        append to seq
    else:
        append checkLedger to seq

    schedule WorkSequence "self-check" from seq (no retries, don't stop on first failure)
    store weak reference to running self-check
    return work
```

---

### getJsonInfo

```
fn getJsonInfo(verbose) -> JSON:
    lcl = ledgerManager.getLastClosedLedgerHeader()

    populate info:
        build version, protocol version, state, startedOn
        ledger: seq, hash, closeTime, version, baseFee, baseReserve, maxTxSetSize
        if has soroban network config:
            maxSorobanTxSetSize from max ledger resources
        if header flags != 0:
            ledger.flags
        ledger.age = seconds since last close

    if verbose:
        populate bucketlist level info (curr, snap for each level)

    populate peers: pending_count, authenticated_count
    populate network passphrase
    populate status messages

    ledgerSeq = lcl.header.ledgerSeq
    if herder is not booting:
        ledgerSeq = herder.trackingConsensusLedgerIndex()

    "Try to get quorum set info for the previous ledger closed by the network."
    if ledgerSeq > 1:
        quorumInfo = herder.getJsonQuorumInfo(nodePublicKey, ledgerSeq - 1)

    "If the quorum set info for the previous ledger is missing, use the current ledger"
    if quorumInfo is empty or qset is empty:
        quorumInfo = herder.getJsonQuorumInfo(nodePublicKey, ledgerSeq)

    if invariant failures exist:
        info.invariant_failures = invariantManager.getJsonInfo()

    return root
```

---

### getState

```
fn getState() -> State:
    STATE_MACHINE:
        if NOT mStarted OR herder is BOOTING:
            → APP_CREATED_STATE
        if mStopping:
            → APP_STOPPING_STATE
        if herder is NOT TRACKING_NETWORK:
            → APP_ACQUIRING_CONSENSUS_STATE
        else (herder is tracking):
            match ledgerManager.getState():
                LM_BOOTING    → APP_CONNECTED_STANDBY_STATE
                LM_CATCHING_UP → APP_CATCHING_UP_STATE
                LM_SYNCED      → APP_SYNCED_STATE
                default        → FAIL "Unknown LedgerManager state"
```

---

### getStateHuman

```
fn getStateHuman() -> string:
    CONST STATE_STRINGS = ["Booting", "Joining SCP", "Connected",
                           "Catching up", "Synced!", "Stopping"]
    return STATE_STRINGS[getState()]
```

**Calls**: [getState](#getstate)

---

### threadIsType

```
fn threadIsType(type) -> bool:
    it = lookup current thread ID in mThreadTypes
    ASSERT: thread ID found in map
    return it.type == type
```

---

### enableInvariantsFromConfig

```
fn enableInvariantsFromConfig():
    for each name in config.INVARIANT_CHECKS:
        invariantManager.enableInvariant(name)

    if "EventsAreConsistentWithEntryDiffs" is enabled:
        metadataEnabled = config.METADATA_OUTPUT_STREAM is not empty
        eventsEnabled = config.EMIT_CLASSIC_EVENTS AND config.BACKFILL_STELLAR_ASSET_EVENTS
        GUARD NOT metadataEnabled OR NOT eventsEnabled
            → FAIL "EventsAreConsistentWithEntryDiffs requires METADATA_OUTPUT_STREAM
                    and both EMIT_CLASSIC_EVENTS and BACKFILL_STELLAR_ASSET_EVENTS"
```

---

### postOnMainThread

```
fn postOnMainThread(f, name, type):
    post to virtual clock action queue:
        execute f on main thread
```

---

### postOnBackgroundThread

```
fn postOnBackgroundThread(f, jobName):
    post to worker IO context:
        execute f on background worker thread
```

---

### postOnEvictionBackgroundThread

```
fn postOnEvictionBackgroundThread(f, jobName):
    post to eviction IO context:
        execute f on eviction thread
```

---

### postOnOverlayThread

```
fn postOnOverlayThread(f, jobName):
    ASSERT: overlay IO context exists
    post to overlay IO context:
        execute f on overlay thread
```

---

### postOnLedgerCloseThread

```
fn postOnLedgerCloseThread(f, jobName):
    ASSERT: ledger-close IO context exists
    clock.newBackgroundWork()
    post to ledger-close IO context:
        execute f
        clock.finishedBackgroundWork()
```

---

### applyCfgCommands

```
fn applyCfgCommands():
    for each cmd in config.COMMANDS:
        commandHandler.manualCmd(cmd)
```

---

### Factory functions

```
fn createHerder() -> Herder:        return Herder.create(app)
fn createInvariantManager():        return InvariantManager.create(app)
fn createOverlayManager():          return OverlayManager.create(app)
fn createLedgerManager():           return LedgerManager.create(app)
fn createDatabase():                return new Database(app)
```

---

### getLedgerTxnRoot

```
fn getLedgerTxnRoot() -> LedgerTxnParent:
    [TEST-ONLY] if config.MODE_USES_IN_MEMORY_LEDGER:
        return mNeverCommittingLedgerTxn
    return mLedgerTxnRoot
```

---

## Summary

| Metric | Source | Pseudocode |
|--------|--------|------------|
| Lines (logic) | ~1655 | ~380 |
| Functions | ~45 | 28 (non-trivial) |

NOTE: Trivial accessor functions (getters that simply return a field) are omitted from
individual pseudocode sections but counted in the source function total. The 28
pseudocode entries cover all functions containing meaningful logic, branching, or
state mutation. Test-only functions (generateLoad, getLoadGenerator, getRoot,
get/setRunInOverlayOnlyMode) are omitted per conventions. Metrics-only functions
(syncOwnMetrics, syncAllMetrics, clearMetrics, reportCfgMetrics, reportInfo) are
omitted as they contain only logging/metrics plumbing.
