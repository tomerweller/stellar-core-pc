## Pseudocode: stellar-core/src/historywork/PutSnapshotFilesWork.cpp

Extends Work. Three-phase process to publish a snapshot to all writable archives: (1) get archive states, (2) gzip unique files, (3) upload files + update HAS.

### constructor

```
store snapshot
retry = NEVER
```

### doWork

STATE_MACHINE: PutSnapshotFiles
  STATES: [GetArchiveStates, GzipFiles, UploadFiles]
  TRANSITIONS:
    GetArchiveStates → GzipFiles: all archive states downloaded
    GzipFiles → UploadFiles:      all files gzipped
    UploadFiles → (terminal):     all uploads complete

```
"Step 3: upload"
if mUploadSeqs not empty:
  → getWorkStatus(mUploadSeqs)

"Step 2: gzip"
if mGzipFilesWorks not empty:
  if getWorkStatus(mGzipFilesWorks) == SUCCESS:
    "Step 3: ready to upload files to archives"
    for each getState in mGetStateWorks:
      putSnapshotFiles = new PutFilesWork(
        app, getState.archive, snapshot, getState.HAS)
      putArchiveState = new PutHistoryArchiveStateWork(
        app, snapshot.localState, getState.archive)
      mUploadSeqs += addWork<WorkSequence>(
        [putSnapshotFiles, putArchiveState], RETRY_NEVER)
    → RUNNING
  else:
    → getWorkStatus(mGzipFilesWorks)

"Step 1: get archive states"
if mGetStateWorks not empty:
  status = getWorkStatus(mGetStateWorks)
  if status == SUCCESS:
    createGzipWorks()
    → RUNNING
  → status

"Initial: spawn get-state for each writable archive"
for each archive in writableHistoryArchives:
  mGetStateWorks += addWork<GetHistoryArchiveStateWork>(0, archive)
→ RUNNING
```

**Calls**: [GetHistoryArchiveStateWork](GetHistoryArchiveStateWork.pc.md#doWork) | [PutFilesWork](PutFilesWork.pc.md#doWork) | [PutHistoryArchiveStateWork](PutHistoryArchiveStateWork.pc.md#doWork) | [GzipFileWork](GzipFileWork.pc.md#getCommand)

### doReset

```
cleanup()
clear mGetStateWorks, mGzipFilesWorks, mUploadSeqs, mFilesToUpload
```

### createGzipWorks

```
GUARD mGetStateWorks.size != writableHistoryArchives.size
  → error "Corrupted GetHistoryArchiveStateWork"

for each getState in mGetStateWorks:
  for each file f in snapshot.differingHASFiles(getState.HAS):
    if mFilesToUpload.insert(f.localPath_nogz, f) is new:
      mGzipFilesWorks += addWork<GzipFileWork>(f.localPath_nogz, keepExisting=true)
```

### cleanup

```
"Delete gz files produced by this work"
for each f in mFilesToUpload:
  remove f.localPath_gz
```

### onSuccess

```
cleanup()
```

### getStatus

```
if mUploadSeqs not empty:  → "<name>:uploading files"
if mGzipFilesWorks not empty: → "<name>:zipping files"
if mGetStateWorks not empty:  → "<name>:getting archives"
→ BasicWork::getStatus()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 120    | 55         |
| Functions     | 7      | 7          |
