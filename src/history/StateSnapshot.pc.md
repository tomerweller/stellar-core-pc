## Pseudocode: stellar-core/src/history/StateSnapshot.cpp

Manages a snapshot of the node's state for publishing to history archives, including ledger headers, transactions, results, SCP messages, and buckets.

### StateSnapshot (constructor)

```
fn StateSnapshot(app, state):
  mLocalState = state
  mSnapDir = app.getTmpDirManager().tmpDir("snapshot")

  mLedgerSnapFile = FileTransferInfo(
    HISTORY_FILE_TYPE_LEDGER,
    state.currentLedger, app.config)

  mTransactionSnapFile = FileTransferInfo(
    HISTORY_FILE_TYPE_TRANSACTIONS,
    state.currentLedger, app.config)

  mTransactionResultSnapFile = FileTransferInfo(
    HISTORY_FILE_TYPE_RESULTS,
    state.currentLedger, app.config)

  mSCPHistorySnapFile = FileTransferInfo(
    mSnapDir, HISTORY_FILE_TYPE_SCP,
    state.currentLedger)

  if state.currentBuckets.size()
     != LiveBucketList.kNumLevels:
    → error "Invalid HAS: malformed bucketlist"
```

### writeSCPMessages

"The current history block is stored in four files:
 one just ledger headers, one TransactionHistoryEntry
 (which contain txSets), one
 TransactionHistoryResultEntry containing transaction
 set results and one (optional) SCPHistoryEntry
 containing the SCP messages used to close.
 Only SCP messages are streamed out of database,
 entry by entry. The rest are built incrementally
 during ledger close."

```
fn writeSCPMessages():
  sess = database pool session (or raw session)
  begin transaction on sess

  doFsync = !app.config.DISABLE_XDR_FSYNC
  scpHistory = XDROutputFileStream(ctx, doFsync)
  scpHistory.open(mSCPHistorySnapFile.localPath_nogz())

  begin = HistoryManager.firstLedgerInCheckpointContaining(
    mLocalState.currentLedger, app.config)
    REF: HistoryManager::firstLedgerInCheckpointContaining
  count = HistoryManager.sizeOfCheckpointContaining(
    mLocalState.currentLedger, app.config)
    REF: HistoryManager::sizeOfCheckpointContaining

  nbSCPMessages = HerderPersistence.copySCPHistoryToStream(
    sess, begin, count, scpHistory)
    REF: HerderPersistence::copySCPHistoryToStream

  if nbSCPMessages == 0:
    "don't upload empty files"
    fs.remove(mSCPHistorySnapFile.localPath_nogz())

  → true
```

### differingHASFiles

```
fn differingHASFiles(other):
  files = []

  addIfExists = closure(f):
    if f exists and local file exists on disk:
      files.append(f)

  addIfExists(mLedgerSnapFile)
  addIfExists(mTransactionSnapFile)
  addIfExists(mTransactionResultSnapFile)
  addIfExists(mSCPHistorySnapFile)

  hashes = mLocalState.differingBuckets(other)
    REF: HistoryArchiveState::differingBuckets

  for each hash in hashes.live:
    b = bucketManager.getBucketByHash<LiveBucket>(
      hexToBin256(hash))
    ASSERT: b is not null
    addIfExists(FileTransferInfo(b))

  for each hash in hashes.hot:
    b = bucketManager.getBucketByHash<HotArchiveBucket>(
      hexToBin256(hash))
    ASSERT: b is not null
    addIfExists(FileTransferInfo(b))

  → files
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 95     | 58         |
| Functions     | 3      | 3          |
