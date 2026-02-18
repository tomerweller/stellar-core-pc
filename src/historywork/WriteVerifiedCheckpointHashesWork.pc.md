## Pseudocode: stellar-core/src/historywork/WriteVerifiedCheckpointHashesWork.cpp

Extends BatchWork. Verifies an entire chain of ledger checkpoint hashes by downloading ledger header files in reverse and chaining trust from a known endpoint. Outputs a JSON file of verified (ledger, hash) pairs.

CONST NESTED_DOWNLOAD_BATCH_SIZE = 64

### loadLatestHashPairFromJsonOutput (static)

```
GUARD !exists(path) → error "file not found"
parse JSON from path
GUARD !isArray → error
GUARD array.size < 2 → error "expected at least one trusted pair"

"Latest hash is the first element in the array."
jpair = root[0]
GUARD !isArray or size != 2 → error

→ LedgerNumHashPair(jpair[0], hexToBin256(jpair[1]))
```

### loadHashFromJsonOutput (static)

```
parse JSON from path
GUARD !isArray → error

for each jpair in root:
  GUARD !isArray or size != 2 → error
  if jpair[0] == seq:
    → hexToBin256(jpair[1])

→ empty Hash
```

### constructor

```
store nestedBatchSize, rangeEnd, archive
store trustedHashPath, outputPath, latestTrustedHashPair, fromLedger

mCurrCheckpoint = rangeEnd.first
mRangeEndPromise.set(rangeEnd)
mRangeEndFuture = mRangeEndPromise.future.share()

mTmpDir = TmpDir("verify-checkpoints")
mTmpOutputPath = mTmpDir / outputFile.filename

startOutputFile()
```

### destructor

```
endOutputFile()
```

### hasNext

```
if mFromLedger:
  → mCurrCheckpoint >= mFromLedger
else if mLatestTrustedHashPair:
  → mCurrCheckpoint >= mLatestTrustedHashPair.first
→ mCurrCheckpoint != GENESIS_LEDGER_SEQ
```

### yieldMoreWork

"This class creates a conditional dependency chain among its batch elements (for trusted ledger propagation): this dependency chain can in turn cause the BatchWork logic to stall, failing to saturate the parallel subprocess-execution system. So to keep the latter busy we introduce an inner level of fully-parallelizable batching of downloads."

```
GUARD !hasNext() → error

freq = checkpointFrequency
lcl = lastClosedLedgerHeader
span = nestedBatchSize * freq
last = mCurrCheckpoint
first = (last <= span) ? GENESIS_LEDGER_SEQ
  : firstLedgerInCheckpointContaining(last - span)

"If first < mFromLedger, constrain to start at mFromLedger"
if mFromLedger and first < mFromLedger:
  if isLastLedgerInCheckpoint(mFromLedger):
    first = mFromLedger
  else:
    first = lastLedgerBeforeCheckpointContaining(mFromLedger)
  ASSERT: first <= mFromLedger

"If the latest trusted ledger is greater than first, start at trusted"
else if mLatestTrustedHashPair and first < mLatestTrustedHashPair.first:
  first = mLatestTrustedHashPair.first
  ASSERT: isLastLedgerInCheckpoint(first)

ledgerRange = LedgerRange::inclusive(first, last)
checkpointRange = CheckpointRange(ledgerRange)

"Clear out TmpDirs of any previous WorkSequences that are now done."
remove from mTmpDirs where workSeq.isDone()

tmpDir = new TmpDir("verify-<checkpoint>")
getWork = new BatchDownloadWork(app, checkpointRange, LEDGER, tmpDir, archive)

"When we have a previous-work, we grab a future attached to the promise it
 will fulfill when it runs. When we don't have a previous-work we're at
 the start of the chain, where we use the local promise."
prevTrusted = mPrevVerifyWork
  ? mPrevVerifyWork.getVerifiedMinLedgerPrev()
  : mRangeEndFuture

currWork = new VerifyLedgerChainWork(
  app, tmpDir, ledgerRange, lcl, latestTrustedHashPair,
  prevTrusted, promise<bool>(), outputFile)

predicate = callback:
  if !prevWork: → true
  → prevWork.state == SUCCESS

condWork = new ConditionalWork(
  "await-input-to-verify-<cp>", predicate, currWork)

workSeq = WorkSequence [getWork, condWork]
mTmpDirs += (workSeq, tmpDir)

ASSERT: first >= 1
mCurrCheckpoint = max(GENESIS_LEDGER_SEQ, first - 1)
mPrevVerifyWork = currWork

→ workSeq
```

**Calls**: [BatchDownloadWork](BatchDownloadWork.pc.md#yieldMoreWork) | VerifyLedgerChainWork (catchup)

### startOutputFile

```
ASSERT: mOutputFile is null
open mTmpOutputPath for writing (truncate)
GUARD open fails → error
write "["
```

### endOutputFile

```
if mOutputFile is open:
  if mTrustedHashPath:
    GUARD !exists(trustedHashPath) → error
    open trustedHashFile
    skip first line ("[")
    append remaining lines to mOutputFile
  else:
    "Each line has a trailing comma; terminate with an entry that
     does not have a trailing comma"
    write '\n[0, ""]\n]\n'

  close mOutputFile

  "Rename temp to final output"
  durableRename(mTmpOutputPath → mOutputPath)
```

### resetIter

```
mCurrCheckpoint = mRangeEnd.first
mTmpDirs.clear()
endOutputFile()
startOutputFile()
```

### onSuccess

```
endOutputFile()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 250    | 95         |
| Functions     | 9      | 9          |
