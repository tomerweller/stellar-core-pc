## Pseudocode: stellar-core/src/ledger/FlushAndRotateMetaDebugWork.cpp

Asynchronous work item that flushes a meta-debug XDR stream
to disk, gzips it, and rotates old meta-debug files.

STATE_MACHINE: FlushAndRotateMetaDebugWork
  STATES: [FlushFile, GzipFile, RotateFiles]
  TRANSITIONS:
    FlushFile → GzipFile: background fsync completes
    GzipFile → RotateFiles: gzip work succeeds
    RotateFiles → (terminal)

### doWork

```
doWork():

  "Step 1: transfer ownership of mMetaDebugFile to
   background thread and flush/fsync it"
  if mMetaDebugFile exists:
    post to background thread:
      if self is aborting → return
      close meta-debug file (calls fsync)
      post to main thread: wake up this work
    → WORK_WAITING

  "Step 2: wait for creation and completion of
   mGzipFileWork"
  if mGzipFileWork not created:
    mGzipFileWork = addWork(GzipFileWork,
                            mMetaDebugPath)
    → WORK_RUNNING

  if mGzipFileWork not done:
    → mGzipFileWork.state

  if mGzipFileWork succeeded:
    (continue to step 3)
  else:
    → WORK_FAILURE

  "Step 3: synchronously rotate the meta files in
   the directory, whether gzipped or not"
  dir = getMetaDebugDirPath(bucketDir)
  files = listMetaDebugFiles(bucketDir)
  keep = getNumberOfDebugFilesToKeep(mLedgersToKeep)

  if files.size > keep:
    "Forget about the most-recent keep files --
     they get to survive"
    files.resize(files.size - keep)
    for each file in files:
      ASSERT: file matches META_DEBUG_FILE_REGEX
      delete dir / file
      NOTE: errors ignored -- nothing we can do

  → WORK_SUCCESS
```

**Calls**: [GzipFileWork](../../work/GzipFileWork.pc.md#doWork), [metautils::getMetaDebugDirPath](../../util/DebugMetaUtils.pc.md#getMetaDebugDirPath), [metautils::listMetaDebugFiles](../../util/DebugMetaUtils.pc.md#listMetaDebugFiles)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 115    | 36         |
| Functions     | 2      | 1          |
