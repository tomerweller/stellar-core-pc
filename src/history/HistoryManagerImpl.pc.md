## Pseudocode: stellar-core/src/history/HistoryManagerImpl.cpp

Implements the HistoryManager — responsible for checkpoint
queueing, snapshot publishing, and publish-queue lifecycle
management. Checkpoints are persisted as files on disk and
published to configured history archives.

CONST CHECKPOINT_FREQUENCY_NORMAL = 64
CONST CHECKPOINT_FREQUENCY_ACCELERATED = 8

---

### dropAll (static)

```
dropAll(db):
  db.exec("DROP TABLE IF EXISTS publishqueue")
  db.exec("CREATE TABLE IF NOT EXISTS publishqueue
           (ledger INTEGER PRIMARY KEY, state TEXT)")
```

---

### publishQueuePath (static)

```
publishQueuePath(cfg):
  → cfg.BUCKET_DIR_PATH / "publishqueue"
```

---

### createPublishQueueDir (static)

```
createPublishQueueDir(cfg):
  mkpath(publishQueuePath(cfg))
```

---

### Helper: publishQueueFileName

```
publishQueueFileName(seq):
  → hex(seq) + ".checkpoint"
```

---

### Helper: publishQueueTmpFileName

```
publishQueueTmpFileName(seq):
  → hex(seq) + ".checkpoint.dirty"
```

---

### Helper: writeCheckpointFile

```
writeCheckpointFile(app, has, finalize):
  ASSERT: has.currentLedger is last ledger
          in checkpoint

  filename = publishQueueFileName(has.currentLedger)
  tmpOut = app.historyManager.tmpDir / filename

  open tmpOut as binary output stream
  serialize has into tmpOut (binary cereal archive)
  close tmpOut

  if finalize:
    "Produce final checkpoint file for
     confirmed ledgers"
    outPath = publishQueuePath / filename
    durable_rename(tmpOut, outPath)
  else:
    "Write temporary file, to be finalized once
     currentLedger is actually committed"
    tmpPath = publishQueuePath /
              publishQueueTmpFileName(
                has.currentLedger)
    durable_rename(tmpOut, tmpPath)
```

**Calls**: `fs::durableRename`

---

### dropSQLBasedPublish

```
dropSQLBasedPublish():
  GUARD not publishEnabled → return

  ASSERT: threadIsMain()

  "Clean up files from possible previous
   rolled-back migration"
  delete publishQueuePath directory tree
  delete publish history directories
  recreate publish dirs for LEDGER, TX, RESULTS
  recreate publishQueueDir

  "Migrate existing SQL-queued checkpoints to
   file-based format"
  checkpointLedgers = set()
  for each state in SELECT state FROM publishqueue:
    has = deserialize(state)
    ASSERT: has.currentLedger is checkpoint boundary
    checkpointLedgers.insert(has.currentLedger)
    writeCheckpointFile(app, has, finalize=true)

  freq = getCheckpointFrequency()
  lastQueued = 0
  for each checkpoint in checkpointLedgers:
    begin = firstLedgerInCheckpoint(checkpoint)
    populateCheckpointFilesFromDB(
      app, session, begin, freq, checkpointBuilder)
    copyLedgerHeadersToStream(
      session, begin, freq, checkpointBuilder)
    checkpointBuilder.checkpointComplete(checkpoint)
    lastQueued = max(lastQueued, checkpoint)

  lcl = loadMaxLedgerSeq(db)
  if lastQueued < lcl:
    "Reconstruct partial checkpoints not yet queued"
    begin = firstLedgerInCheckpoint(lcl)
    populateCheckpointFilesFromDB(
      app, session, begin, freq, checkpointBuilder)
    copyLedgerHeadersToStream(
      session, begin, freq, checkpointBuilder)

  db.clearPreparedStatementCache()
  db.exec("DROP TABLE IF EXISTS publishqueue")
  dropSupportTxHistory(db)
  dropSupportTxSetHistory(db)
```

**Calls**: `writeCheckpointFile`, `populateCheckpointFilesFromDB`, `LedgerHeaderUtils::copyToStream`, `CheckpointBuilder::checkpointComplete`

---

### create (static)

```
create(app):
  → new HistoryManagerImpl(app)
```

---

### HistoryManagerImpl (constructor)

```
HistoryManagerImpl(app):
  mApp = app
  mWorkDir = null
  mPublishWork = null
  init metrics: publish.success, publish.failure,
                publish.time
  mCheckpointBuilder = CheckpointBuilder(app)
```

---

### getCheckpointFrequency (static)

```
getCheckpointFrequency(cfg):
  if cfg.ARTIFICIALLY_ACCELERATE_TIME_FOR_TESTING:
    → 8
  → 64
```

---

### logAndUpdatePublishStatus

```
logAndUpdatePublishStatus():
  if mPublishWork exists:
    qlen = publishQueueLength()
    status = format("Publishing {qlen} queued
      checkpoints [{min}-{max}]: {work_status}")
    if status != existing status:
      update status manager
  else:
    remove HISTORY_PUBLISH status message
```

---

### Helper: isPublishFile

```
isPublishFile(name):
  → name matches regex "^[a-z0-9]{8}\\.checkpoint$"
```

---

### Helper: isPublishTmpFile

```
isPublishTmpFile(name):
  → name matches regex
    "^[a-z0-9]{8}\\.checkpoint.dirty$"
```

---

### Helper: findPublishFiles

```
findPublishFiles(dir):
  → find all files in dir matching isPublishFile
```

---

### Helper: iterateOverCheckpoints

```
iterateOverCheckpoints(files, callback):
  for each file in files:
    seq = parse_hex(file[0..8])
    callback(seq, file)
```

---

### Helper: forEveryQueuedCheckpoint

```
forEveryQueuedCheckpoint(dir, callback):
  iterateOverCheckpoints(
    findPublishFiles(dir), callback)
```

---

### Helper: forEveryTmpCheckpoint

```
forEveryTmpCheckpoint(dir, callback):
  iterateOverCheckpoints(
    findfiles(dir, isPublishTmpFile), callback)
```

---

### publishQueueLength (static)

```
publishQueueLength(cfg):
  → count of publish files in publishQueuePath
```

---

### getTmpDir

```
getTmpDir():
  if mWorkDir is null:
    mWorkDir = tmpDir("history")
  → mWorkDir.getName()
```

---

### localFilename

```
localFilename(basename):
  → getTmpDir() + "/" + basename
```

---

### getMinLedgerQueuedToPublish (static)

```
getMinLedgerQueuedToPublish(cfg):
  min = MAX_UINT32
  for each (seq, _) in queued checkpoints:
    min = min(min, seq)
  → (min == MAX_UINT32) ? 0 : min
```

---

### getMaxLedgerQueuedToPublish (static)

```
getMaxLedgerQueuedToPublish(cfg):
  max = 0
  for each (seq, _) in queued checkpoints:
    max = max(max, seq)
  → max
```

---

### maybeQueueHistoryCheckpoint

```
maybeQueueHistoryCheckpoint(lcl, ledgerVers):
  GUARD not publishCheckpointOnLedgerClose(lcl)
    → false
  GUARD not publishEnabled
    → false

  queueCurrentHistory(lcl, ledgerVers)
  → true
```

**Calls**: `queueCurrentHistory`

---

### queueCurrentHistory

```
queueCurrentHistory(ledger, ledgerVers):
  bl = app.bucketManager.getLiveBucketList()

  @version(≥ FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
    hotBl = app.bucketManager.getHotArchiveBucketList()
    has = HistoryArchiveState(
      ledger, bl, hotBl, NETWORK_PASSPHRASE)
  @version(< FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
    has = HistoryArchiveState(
      ledger, bl, NETWORK_PASSPHRASE)

  mEnqueueTimes[ledger] = now()

  "We queue history inside ledger commit,
   so do not finalize the file yet"
  writeCheckpointFile(app, has, finalize=false)

  mPublishQueued++
```

**Calls**: `writeCheckpointFile`, `HistoryArchiveState` constructor

---

### takeSnapshotAndPublish

```
takeSnapshotAndPublish(has):
  ASSERT: threadIsMain()
  GUARD mPublishWork already exists → return

  "Ensure no merges are in-progress"
  for each bucket in has.currentBuckets:
    ASSERT: not bucket.next.isLive()

  allBucketsFromHAS = has.allBuckets()
  ledgerSeq = has.currentLedger
  snap = new StateSnapshot(app, has)

  "Phase 1: resolve futures in snapshot"
  resolveFutures = ResolveSnapshotWork(app, snap)
  "Phase 2: write snapshot files"
  writeSnap = WriteSnapshotWork(app, snap)
  "Phase 3: update archives"
  putSnap = PutSnapshotFilesWork(app, snap)

  seq = [resolveFutures, writeSnap, putSnap]

  delayTimeout = lambda():
    elapsed = now() - start
    → elapsed >= cfg.PUBLISH_TO_ARCHIVE_DELAY

  "Pass in all bucket hashes from HAS, not from
   StateSnapshot whose futures may have resolved"
  publishWork = PublishWork(
    app, snap, seq, allBucketsFromHAS)
  mPublishWork = scheduleWork(
    ConditionalWork("delay-publishing-to-archive",
                    delayTimeout, publishWork))
```

**Calls**: `StateSnapshot`, `ResolveSnapshotWork`, `WriteSnapshotWork`, `PutSnapshotFilesWork`, `PublishWork`, `WorkScheduler::scheduleWork`

---

### Helper: loadCheckpointHAS

```
loadCheckpointHAS(filename):
  open filename as binary input
  GUARD file not open → raise error
  deserialize binary archive into has
  → has
```

---

### publishQueuedHistory

```
publishQueuedHistory():
  GUARD app.isStopping()        → 0
  GUARD publication disabled    → 0  (test only)

  seq = getMinLedgerQueuedToPublish()
  GUARD seq == 0                → 0

  file = publishQueuePath / publishQueueFileName(seq)
  takeSnapshotAndPublish(loadCheckpointHAS(file))
  → 1
```

**Calls**: `loadCheckpointHAS`, `takeSnapshotAndPublish`

---

### maybeCheckpointComplete

```
maybeCheckpointComplete(lcl):
  GUARD not publishCheckpointOnLedgerClose(lcl)
    OR not publishEnabled → return

  checkpointBuilder.checkpointComplete(lcl)

  finalizedHAS = publishQueuePath /
                 publishQueueFileName(lcl)
  GUARD finalizedHAS already exists → return

  temp = publishQueuePath /
         publishQueueTmpFileName(lcl)
  if temp exists:
    durable_rename(temp, finalizedHAS)
    GUARD rename failed
      → raise "Failed to rename"
```

**Calls**: `CheckpointBuilder::checkpointComplete`, `fs::durableRename`

---

### getPublishQueueStates (static)

```
getPublishQueueStates(cfg):
  states = []
  for each (seq, file) in queued checkpoints:
    fullPath = publishQueuePath / file
    states.append(loadCheckpointHAS(fullPath))
  → states
```

---

### getBucketsReferencedByPublishQueue (static)

```
getBucketsReferencedByPublishQueue(cfg):
  states = getPublishQueueStates(cfg)
  result = set()
  for each state in states:
    for each bucket in state.allBuckets():
      result.insert(bucket)
  → result
```

---

### getMissingBucketsReferencedByPublishQueue

```
getMissingBucketsReferencedByPublishQueue():
  states = getPublishQueueStates(cfg)
  buckets = set()
  for each state in states:
    missing = bucketManager
      .checkForMissingBucketsFiles(state)
    buckets.insert(missing...)
  → buckets as vector
```

**Calls**: `BucketManager::checkForMissingBucketsFiles`

---

### deletePublishedFiles (static)

```
deletePublishedFiles(ledgerSeq, cfg):
  ASSERT: ledgerSeq is last ledger in checkpoint

  CONST MAX_CHECKPOINTS = 100
  currentCheckpoint = ledgerSeq
  checkpointFreq = getCheckpointFrequency(cfg)
  count = 0

  while count < MAX_CHECKPOINTS:
    "Build file info for results, txs, headers"
    res = FileTransferInfo(RESULTS, currentCheckpoint)
    txs = FileTransferInfo(TXS, currentCheckpoint)
    headers = FileTransferInfo(LEDGER, currentCheckpoint)
    snapshotFile = publishQueuePath /
                   publishQueueFileName(ledgerSeq)

    filesExist = any of [
      res, txs, headers (both clean and dirty),
      snapshotFile] exist

    GUARD not filesExist → break
      "No files for this checkpoint, stop"

    "Cleanup dirty files (shouldn't exist normally)"
    remove res.dirty, txs.dirty, headers.dirty

    "Remove published files"
    remove res, txs, headers, snapshotFile

    GUARD currentCheckpoint < checkpointFreq
      → break "At first checkpoint"

    currentCheckpoint -= checkpointFreq
    count++
```

---

### historyPublished

```
historyPublished(ledgerSeq, originalBuckets, success):
  if success:
    if ledgerSeq in mEnqueueTimes:
      elapsed = now() - mEnqueueTimes[ledgerSeq]
      mEnqueueToPublishTimer.update(elapsed)
      mEnqueueTimes.remove(ledgerSeq)
    mPublishSuccess.mark()
    deletePublishedFiles(ledgerSeq, cfg)
  else:
    mPublishFailure.mark()

  mPublishWork = null
  post_to_main_thread(publishQueuedHistory)
```

**Calls**: `deletePublishedFiles`, `publishQueuedHistory`

---

### appendTransactionSet

```
appendTransactionSet(ledgerSeq, txSet, resultSet):
  if publishEnabled:
    checkpointBuilder.appendTransactionSet(
      ledgerSeq, txSet, resultSet)
```

---

### appendLedgerHeader

```
appendLedgerHeader(header):
  if publishEnabled:
    checkpointBuilder.appendLedgerHeader(header)
```

---

### restoreCheckpoint

```
restoreCheckpoint(lcl):
  GUARD not publishEnabled → return

  checkpointBuilder.cleanup(lcl)

  "Remove stale tmp checkpoints from before crash"
  for each (seq, file) in tmp checkpoints:
    if seq > lcl:
      "Retry removal up to 5 times with 500ms delay"
      removed = false
      for attempt from 0 to 4:
        if removeWithLog(file):
          removed = true
          break
        sleep(500ms)
      GUARD not removed
        → raise "Failed to remove stale checkpoint
                  file after 5 attempts"

  "Maybe finalize checkpoint at boundary"
  maybeCheckpointComplete(lcl)
```

**Calls**: `CheckpointBuilder::cleanup`, `maybeCheckpointComplete`

---

### getPublishQueueCount / getPublishSuccessCount / getPublishFailureCount

```
getPublishQueueCount():   → mPublishQueued
getPublishSuccessCount(): → mPublishSuccess.count()
getPublishFailureCount(): → mPublishFailure.count()
```

---

### waitForCheckpointPublish

```
waitForCheckpointPublish():
  ASSERT: ARTIFICIALLY_GENERATE_LOAD_FOR_TESTING
    AND RUN_STANDALONE

  while IO context not stopped
    AND mPublishWork exists
    AND publishQueueLength > 0:
      clock.crank(true)
```

---

### getConfig

```
getConfig():
  → mApp.getConfig()
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~780   | ~310       |
| Functions     | 33     | 33         |
