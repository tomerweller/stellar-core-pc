## Pseudocode: stellar-core/src/historywork/GetRemoteFileWork.cpp

Extends RunCommandWork. Downloads a file from a history archive by running the archive's get command.

### constructor

```
store remote, local, archive
"Passing nullptr for the archive argument will cause the work to
 select a new readable history archive at random each time it runs / retries."
```

### getCommand

```
mCurrentArchive = archive
if !mCurrentArchive:
  mCurrentArchive = selectRandomReadableHistoryArchive()

ASSERT: mCurrentArchive is not null
ASSERT: mCurrentArchive.hasGetCmd()

cmdLine = mCurrentArchive.getFileCmd(remote, local)
→ CommandInfo(cmdLine, outFile="")
```

### onReset

```
remove local file
RunCommandWork::onReset()
```

### onSuccess

```
ASSERT: mCurrentArchive is not null
mark bytesPerSecond metric with file size
```

### onFailureRaise

```
ASSERT: mCurrentArchive is not null
mark failuresPerSecond metric
```

### getCurrentArchive

```
→ mCurrentArchive
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 55     | 25         |
| Functions     | 6      | 6          |
