## Pseudocode: stellar-core/src/history/CheckpointBuilder.cpp

Incrementally builds history checkpoint files (ledger headers, transactions, results) during ledger close, with startup recovery/truncation logic.

### CheckpointBuilder (constructor)

```
fn CheckpointBuilder(app):
  mApp = app
```

### ensureOpen

```
fn ensureOpen(ledgerSeq):
  ASSERT: publishEnabled()

  if !mOpen:
    ASSERT: !mTxResults
    ASSERT: !mTxs
    ASSERT: !mLedgerHeaders

    "Don't start writing checkpoint until proper
     checkpoint boundary. This can occur if a node
     enabled publish mid-checkpoint"
    if mPublishWasDisabled
       and !isFirstLedgerInCheckpoint(ledgerSeq):
      → false

    mPublishWasDisabled = false

    checkpoint = checkpointContainingLedger(ledgerSeq)
      REF: HistoryManager::checkpointContainingLedger
    res = FileTransferInfo(RESULTS, checkpoint)
    txs = FileTransferInfo(TRANSACTIONS, checkpoint)
    ledger = FileTransferInfo(LEDGER, checkpoint)

    "Open files in append mode"
    mTxResults = XDROutputFileStream(fsync=true)
    mTxResults.open(res.localPath_nogz_dirty())

    mTxs = XDROutputFileStream(fsync=true)
    mTxs.open(txs.localPath_nogz_dirty())

    mLedgerHeaders = XDROutputFileStream(fsync=true)
    mLedgerHeaders.open(ledger.localPath_nogz_dirty())
    mOpen = true

  → true
```

### checkpointComplete

```
fn checkpointComplete(checkpoint):
  ASSERT: publishEnabled()
  ASSERT: isLastLedgerInCheckpoint(checkpoint)

  "This will close and reset the streams"
  mLedgerHeaders.reset()
  mTxs.reset()
  mTxResults.reset()
  mOpen = false

  maybeRename = closure(ft):
    if fs.exists(ft.localPath_nogz()):
      log "File already exists, skipping rename"
    else if fs.exists(ft.localPath_nogz_dirty())
            and !durableRename(dirty → clean):
      → error "Failed to rename checkpoint file"

  maybeRename(res)
  maybeRename(txs)
  maybeRename(ledger)
```

### appendTransactionSet (TxSetXDRFrame variant)

```
fn appendTransactionSet(ledgerSeq, txSet,
                        resultSet, skipStartupCheck):
  txs = TransactionHistoryEntry
  txs.ledgerSeq = ledgerSeq

  if txSet.isGeneralizedTxSet():
    txs.ext.v = 1
    txSet.toXDR(txs.ext.generalizedTxSet)
  else:
    txSet.toXDR(txs.txSet)

  → appendTransactionSet(ledgerSeq, txs, resultSet)
```

### appendTransactionSet (TransactionHistoryEntry variant)

```
fn appendTransactionSet(ledgerSeq, txSet,
                        resultSet, skipStartupCheck):
  if !mStartupValidationComplete
     and ledgerSeq != GENESIS_LEDGER_SEQ
     and !skipStartupCheck:
    → error "Startup validation not performed"

  if !ensureOpen(ledgerSeq):
    return

  if !resultSet.results.empty():
    results = TransactionHistoryResultEntry
    results.ledgerSeq = ledgerSeq
    results.txResultSet = resultSet
    mTxResults.durableWriteOne(results)
    mTxs.durableWriteOne(txSet)
```

### appendLedgerHeader

```
fn appendLedgerHeader(header, skipStartupCheck):
  if !mStartupValidationComplete
     and header.ledgerSeq != GENESIS_LEDGER_SEQ
     and !skipStartupCheck:
    → error "Startup validation not performed"

  if !ensureOpen(header.ledgerSeq):
    return

  lhe = LedgerHeaderHistoryEntry
  lhe.header = header
  lhe.hash = xdrSha256(header)
  mLedgerHeaders.durableWriteOne(lhe)
```

### Helper: getLedgerSeq

```
fn getLedgerSeq(TransactionHistoryEntry):
  → entry.ledgerSeq

fn getLedgerSeq(TransactionHistoryResultEntry):
  → entry.ledgerSeq

fn getLedgerSeq(LedgerHeaderHistoryEntry):
  → entry.header.ledgerSeq
```

### cleanup

```
fn cleanup(lcl):
  if mStartupValidationComplete:
    return

  reset all streams, mOpen = false

  checkpoint = checkpointContainingLedger(lcl)
  res = FileTransferInfo(RESULTS, checkpoint)
  txs = FileTransferInfo(TRANSACTIONS, checkpoint)
  ledger = FileTransferInfo(LEDGER, checkpoint)

  tmpDir = tmpDir("truncated")

  recover = closure(ft, entry, enforceLCL):
    if fs.exists(ft.localPath_nogz()):
      "Make sure any new checkpoints are deleted"
      next = FileTransferInfo(ft.type,
        checkpointContainingLedger(checkpoint+1))
      remove next.localPath_nogz_dirty()
        (ok if ENOENT)
      return

    if !fs.exists(ft.localPath_nogz_dirty()):
      "Skipping recovery, does not exist.
       This can occur if publish was
       previously disabled."
      mPublishWasDisabled = true
      return

    "Find a tmp file; any potentially invalid
     files must be tmp files, because checkpoint
     files are finalized (renamed) only after
     ledger is committed."
    tmpFile = tmpDir / ft.baseName_nogz()
    out = XDROutputFileStream(fsync=true)
    out.open(tmpFile)
    in = XDRInputFileStream
    in.open(ft.localPath_nogz_dirty())
    lastReadLedgerSeq = 0

    while in:
      if !in.readOne(entry):
        if enforceLCL and lastReadLedgerSeq != lcl:
          → error "Corrupt checkpoint file,
                    ends on wrong ledger"
        break
      lastReadLedgerSeq = getLedgerSeq(entry)
      if lastReadLedgerSeq > lcl:
        "Truncating at LCL"
        break
      out.durableWriteOne(entry)

      on xdr_runtime_error:
        "Encountered partial write, truncating"
        break

    durableRename(tmpFile → dirty path)

  "We can only require ledger header to be at LCL;
   transactions and results can have gaps
   (if there were empty ledgers)"
  recover(res, TxHistoryResultEntry{}, enforceLCL=false)
  recover(txs, TxHistoryEntry{}, enforceLCL=false)
  recover(ledger, LedgerHeaderHistoryEntry{}, enforceLCL=true)
  mStartupValidationComplete = true
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 270    | 136        |
| Functions     | 8      | 8          |
