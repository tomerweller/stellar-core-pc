## Pseudocode: stellar-core/src/historywork/PutFilesWork.cpp

Extends Work. Uploads snapshot files that differ from the remote archive state. Each file is uploaded via a mkdir→put sequence.

### constructor

```
store archive, snapshot, remoteState
retry = NEVER
```

### doWork

```
if !mChildrenSpawned:
  for each file f in snapshot.differingHASFiles(remoteState):
    mkdir = new MakeRemoteDirWork(app, f.remoteDir, archive)
    putFile = new PutRemoteFileWork(app, f.localPath_gz, f.remoteName, archive)

    "Each inner step will retry a lot, so retry the sequence once
     in case of an unexpected failure"
    addWork<WorkSequence>("mkdir-and-put-file-" + name,
                          [mkdir, putFile], RETRY_ONCE)

  mChildrenSpawned = true
  → RUNNING
else:
  → checkChildrenStatus()
```

**Calls**: [MakeRemoteDirWork](MakeRemoteDirWork.pc.md#getCommand) | [PutRemoteFileWork](PutRemoteFileWork.pc.md#getCommand)

### doReset

```
mChildrenSpawned = false
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 35     | 20         |
| Functions     | 3      | 3          |
