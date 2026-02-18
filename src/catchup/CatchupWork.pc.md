## Pseudocode: stellar-core/src/catchup/CatchupWork.cpp

Top-level catchup orchestrator that coordinates downloading
history archive state, verifying ledger chains, applying
buckets, replaying transactions, and draining buffered ledgers.

### Constants

```
CONST PUBLISH_QUEUE_UNBLOCK_APPLICATION = 8
CONST PUBLISH_QUEUE_MAX_SIZE = 16
```

### Helper: getHistoryEntryForLedger

```
getHistoryEntryForLedger(ledgerSeq, ft):
  open XDR input stream from ft.localPath
  while stream has entries:
    read LedgerHeaderHistoryEntry
    if entry.header.ledgerSeq == ledgerSeq:
      -> entry
  -> null
```

### Helper: setHerderStateTo

```
setHerderStateTo(ft, ledger, app):
  entry = getHistoryEntryForLedger(ledger, ft)
  GUARD entry is null
    -> false  // "malformed catchup file"

  herder.setTrackingSCPState(
    ledger, entry.header.scpValue,
    isTrackingNetwork=false)
  -> true
```

**Calls**: [getHistoryEntryForLedger](#helper-gethistoryentryforledger), [Herder::setTrackingSCPState](../herder/Herder.pc.md#setTrackingSCPState)

### constructor

```
CatchupWork(app, catchupConfig, archive):
  localState = lm.lastClosedLedgerHAS
  downloadDir = tmpDirManager.tmpDir("catchup")
```

### doReset

```
doReset():
  bucketsAppliedEmitted = false
  transactionsVerifyEmitted = false
  clear liveBuckets, hotBuckets
  reset all child work references:
    downloadVerifyLedgersSeq,
    bucketVerifyApplySeq,
    transactionsVerifyApplySeq,
    getHistoryArchiveStateWork,
    applyBufferedLedgersWork,
    catchupSeq, getBucketStateWork,
    verifyTxResults, verifyLedgers,
    currentWork, HAS, bucketHAS
  lastClosedLedgerHashPair =
    (lcl.ledgerSeq, lcl.hash)
  lastApplied = lm.lastClosedLedgerHeader
```

### getStatus

```
getStatus():
  if toLedger == CURRENT:
    if getHASWork succeeded:
      toLedger = HAS.currentLedger as string
    else:
      toLedger = "CURRENT"
  else:
    toLedger = cfg.toLedger as string
  -> "Catching up to ledger {toLedger}: {status}"
```

### downloadVerifyLedgerChain

```
downloadVerifyLedgerChain(catchupRange, rangeEnd):
  verifyRange =
    catchupRange.fullRangeIncludingBucketApply
  ASSERT: verifyRange.count != 0
  checkpointRange = CheckpointRange(verifyRange)

  getLedgers = BatchDownloadWork(
    checkpointRange, LEDGER file type, archive)

  set rangeEndFuture = rangeEnd

  verifyLedgers = VerifyLedgerChainWork(
    downloadDir, verifyRange,
    lastClosedLedgerHashPair,
    rangeEndFuture)

  "never retry: downloads have retries,
   no point retrying verification"
  downloadVerifyLedgersSeq = WorkSequence(
    [getLedgers, verifyLedgers])
  currentWork = downloadVerifyLedgersSeq
```

**Calls**: [BatchDownloadWork](../historywork/BatchDownloadWork.pc.md#yieldMoreWork), [VerifyLedgerChainWork](VerifyLedgerChainWork.pc.md#doWork)

### downloadVerifyTxResults

```
downloadVerifyTxResults(catchupRange):
  range = catchupRange.replayRange
  checkpointRange = CheckpointRange(range)
  verifyTxResults = DownloadVerifyTxResultsWork(
    checkpointRange, downloadDir)
```

### alreadyHaveBucketsHistoryArchiveState

```
alreadyHaveBucketsHistoryArchiveState(
    atCheckpoint):
  -> atCheckpoint == getHASWork.HAS.currentLedger
```

### downloadApplyBuckets

```
downloadApplyBuckets():
  "if stellar-core aborts while applying buckets,
   it can leave state in DB; this guarantees
   clearing next startup"
  persistentState.setRebuildForOfferTable()

  version = config.LEDGER_PROTOCOL_VERSION
  hashes = bucketHAS.differingBuckets(localState)
  getBuckets = DownloadBucketsWork(
    liveBuckets, hotBuckets,
    hashes.live, hashes.hot, archive)

  verifyHAS = WorkWithCallback(fn(app):
    GUARD not has.containsValidBuckets(app)
      -> false  // "malformed HAS: invalid buckets"
    "invalidates current LedgerState; reset to
     setup phase"
    lm.markApplyStateReset()
    -> true)

  version =
    verifiedLedgerRangeStart.header.ledgerVersion

  applyBuckets = ApplyBucketsWork(
    liveBuckets, bucketHAS, version)

  -> WorkSequence(
    [getBuckets, verifyHAS, applyBuckets])
```

**Calls**: [DownloadBucketsWork](../historywork/DownloadBucketsWork.pc.md#doWork), [ApplyBucketsWork](ApplyBucketsWork.pc.md#doWork)

### assertBucketState

```
assertBucketState():
  ASSERT: bucketHAS exists
  ASSERT: bucketHAS.currentLedger
          > GENESIS_LEDGER_SEQ

  "consistency check: remote state and
   verifiedLedgerRangeStart must point to
   same ledger and same BucketList"
  ASSERT: bucketHAS.currentLedger
    == verifiedLedgerRangeStart.ledgerSeq
  ASSERT: bucketHAS.bucketListHash
    == verifiedLedgerRangeStart.bucketListHash

  "LCL should be in the past from firstVerified"
  lcl = lm.lastClosedLedgerHeader
  GUARD verifiedLedgerRangeStart.ledgerSeq
        < lcl.ledgerSeq
    -> error "applying ledger earlier than LCL"
```

### downloadApplyTransactions

```
downloadApplyTransactions(catchupRange):
  waitForPublish = cfg.offline
  range = catchupRange.replayRange
  transactionsVerifyApplySeq =
    DownloadApplyTxsWork(
      downloadDir, range, lastApplied,
      waitForPublish, archive)
```

**Calls**: [DownloadApplyTxsWork](DownloadApplyTxsWork.pc.md#yieldMoreWork)

### getAndMaybeSetHistoryArchiveState

```
getAndMaybeSetHistoryArchiveState():
  if getHASWork not spawned:
    toCheckpoint =
      if cfg.toLedger == CURRENT: CURRENT
      else: checkpointContainingLedger(
        cfg.toLedger)
    getHASWork = addWork<GetHistoryArchiveStateWork>(
      toCheckpoint, archive, retries=10)
    currentWork = getHASWork
    -> WORK_RUNNING

  if getHASWork.state != SUCCESS:
    -> getHASWork.state

  HAS = getHASWork.historyArchiveState

  "validate network passphrase"
  GUARD HAS.networkPassphrase not empty
        AND HAS.networkPassphrase
            != config.NETWORK_PASSPHRASE
    -> WORK_FAILURE

  GUARD lastClosedLedgerHashPair.first
        >= HAS.currentLedger
    -> WORK_FAILURE  // "nothing to catchup to"

  -> WORK_SUCCESS
```

### getAndMaybeSetBucketHistoryArchiveState

```
getAndMaybeSetBucketHistoryArchiveState(
    applyBucketsAt):
  if not alreadyHaveBucketsHAS(applyBucketsAt):
    if getBucketStateWork not spawned:
      getBucketStateWork =
        addWork<GetHistoryArchiveStateWork>(
          applyBucketsAt, archive)
      currentWork = getBucketStateWork
    if getBucketStateWork.state != SUCCESS:
      -> getBucketStateWork.state
    bucketHAS = getBucketStateWork.HAS
  else:
    bucketHAS = HAS

  -> WORK_SUCCESS
```

### runCatchupStep

```
runCatchupStep():
  "Step 1: get and validate HAS"
  res = getAndMaybeSetHistoryArchiveState()
  GUARD res != SUCCESS -> res

  ASSERT: HAS.currentLedger > GENESIS_LEDGER_SEQ

  resolvedCfg = cfg.resolve(HAS.currentLedger)
  catchupRange = CatchupRange(
    lastClosedLedgerHashPair.first,
    resolvedCfg, historyManager)

  "Step 3: if needed, download bucket HAS"
  if catchupRange.applyBuckets:
    res = getAndMaybeSetBucketHAS(
      catchupRange.bucketApplyLedger)
    GUARD res != SUCCESS -> res

  "Step 4: download, verify, apply"
  if catchupSeq exists:
    ASSERT: downloadVerifyLedgersSeq exists

    if catchupSeq.state == SUCCESS:
      "Step 4.4: apply buffered ledgers"
      if applyBufferedLedgersWork exists:
        if it succeeded:
          reset applyBufferedLedgersWork
        else:
          -> its state
      if ledgerApplyManager has buffered ledger:
        applyBufferedLedgersWork =
          addWork<ApplyBufferedLedgersWork>()
        currentWork = applyBufferedLedgersWork
        -> WORK_RUNNING
      -> WORK_SUCCESS

    else if bucketVerifyApplySeq exists:
      if it succeeded AND not bucketsAppliedEmitted:
        rebuildInMemory = not cfg.offline
          OR catchupRange.replayLedgers
        lm.setLastClosedLedger(
          verifiedLedgerRangeStart,
          rebuildInMemory)
        bucketsAppliedEmitted = true
        clear liveBuckets, hotBuckets
        lastApplied = lm.lastClosedLedgerHeader
        "don't need to rebuild on startup anymore"
        ps.clearRebuildForOfferTable()

    else if transactionsVerifyApplySeq exists:
      if it succeeded
         AND not transactionsVerifyEmitted:
        transactionsVerifyEmitted = true
        lastClosed = lm.lastClosedLedgerHeader
        ASSERT: lastApplied.hash
                == lastClosed.hash

    -> catchupSeq.state

  "still waiting for ledger headers"
  if downloadVerifyLedgersSeq exists:
    if it succeeded:
      verifiedLedgerRangeStart =
        verifyLedgers
          .maxVerifiedLedgerOfMinCheckpoint
      if applyBuckets AND not bucketsApplied:
        assertBucketState()

      seq = []
      "ensure Herder state consistent with LCL"
      append herder-consistency-work to seq

      if mode == OFFLINE_COMPLETE:
        downloadVerifyTxResults(catchupRange)
        append verifyTxResults to seq

      if catchupRange.applyBuckets:
        "Step 4.2: download, verify, apply buckets"
        bucketVerifyApplySeq =
          downloadApplyBuckets()
        append to seq

      if catchupRange.replayLedgers:
        "Step 4.3: download and apply txs"
        downloadApplyTransactions(catchupRange)
        append to seq

      catchupSeq = WorkSequence(seq)
      currentWork = catchupSeq
      -> WORK_RUNNING

    else if it failed:
      if verifyLedgers done:
        ASSERT: fatalFailureFuture is ready
    -> downloadVerifyLedgersSeq.state

  "Step 4.1: download and verify ledger chain"
  downloadVerifyLedgerChain(
    catchupRange,
    (catchupRange.last, cfg.hash))
  -> WORK_RUNNING
```

**Calls**: [getAndMaybeSetHistoryArchiveState](#getandmaybesethistoryarchivestate), [getAndMaybeSetBucketHistoryArchiveState](#getandmaybesetbuckethistoryarchivestate), [downloadVerifyLedgerChain](#downloadverifyledgerchain), [downloadApplyBuckets](#downloadapplybuckets), [downloadApplyTransactions](#downloadapplytransactions), [assertBucketState](#assertbucketstate), [ApplyBufferedLedgersWork](ApplyBufferedLedgersWork.pc.md#onRun)

### doWork

```
doWork():
  nextState = runCatchupStep()
  if nextState == SUCCESS:
    ASSERT: no buffered ledgers remaining
  ledgerApplyManager.logAndUpdateCatchupStatus(
    true)
  -> nextState
```

**Calls**: [runCatchupStep](#runCatchupStep)

### onFailureRaise

```
onFailureRaise():
  Work.onFailureRaise()
```

### onSuccess

```
onSuccess():
  Work.onSuccess()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~500   | ~210       |
| Functions     | 15     | 15         |
