## Pseudocode: stellar-core/src/historywork/PutHistoryArchiveStateWork.cpp

Extends Work. Saves a HistoryArchiveState to a local file, then uploads it to both the checkpoint-specific path and the well-known path on the archive.

### constructor

```
"Retry once in case of an unexpected failure during upload"
GUARD !state.containsValidBuckets(app) → error "Malformed HAS, unable to publish"
store state, archive
localFilename = HistoryArchiveState::localName(randomHex)
```

### doReset

```
mPutRemoteFileWork = null
remove localFilename
```

### doWork

```
if !mPutRemoteFileWork:
  state.save(localFilename)
  NOTE: on save error → FAILURE
  spawnPublishWork()
  → RUNNING
else:
  → checkChildrenStatus()
```

### spawnPublishWork

```
"Put the file in the history/ww/xx/yy/history-wwxxyyzz.json file"
seqName = remoteName(state.currentLedger)
seqDir = remoteDir(state.currentLedger)

w1 = new MakeRemoteDirWork(app, seqDir, archive)
w2 = new PutRemoteFileWork(app, localFilename, seqName, archive)
"mkdir and put inside the sequence already retry a lot"
mPutRemoteFileWork = addWork<WorkSequence>(
  "put-history-file-sequence", [w1, w2], RETRY_NEVER)

"Also put it in the .well-known/stellar-history.json file"
wkName = wellKnownRemoteName()
wkDir = wellKnownRemoteDir()

w3 = new MakeRemoteDirWork(app, wkDir, archive)
w4 = new PutRemoteFileWork(app, localFilename, wkName, archive)
"mkdir and put inside the sequence already retry a lot"
addWork<WorkSequence>(
  "put-history-well-known-sequence", [w3, w4], RETRY_NEVER)
```

**Calls**: [MakeRemoteDirWork](MakeRemoteDirWork.pc.md#getCommand) | [PutRemoteFileWork](PutRemoteFileWork.pc.md#getCommand)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 65     | 35         |
| Functions     | 4      | 4          |
