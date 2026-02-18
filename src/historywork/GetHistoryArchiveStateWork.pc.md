## Pseudocode: stellar-core/src/historywork/GetHistoryArchiveStateWork.cpp

Extends Work. Downloads and parses a HistoryArchiveState JSON file (either well-known or for a specific ledger sequence).

### Helper: isWellKnown

```
→ seq == 0
```

### constructor

```
store seq, archive, reportMetric
localFilename = HistoryArchiveState::localName(randomHex)
```

### doWork

```
if mGetRemoteFile:
  state = mGetRemoteFile.getState()
  archive = mGetRemoteFile.getCurrentArchive()

  if state == SUCCESS:
    mState.load(localFilename)
    NOTE: on parse error → FAILURE

  else if state == FAILURE and archive:
    if isWellKnown(seq):
      "Archive is corrupt if it's missing a well-known file"
    else:
      "Missing HAS for ledger: maybe stale archive"

  → state

else:
  name = getRemoteName()
  mGetRemoteFile = addWork<GetRemoteFileWork>(
    name, localFilename, archive, RETRY_NEVER)
  → RUNNING
```

**Calls**: [GetRemoteFileWork](GetRemoteFileWork.pc.md#getCommand)

### doReset

```
mGetRemoteFile = null
remove localFilename
mState = {}
```

### onSuccess

```
if reportMetric:
  ledgerApplyManager.historyArchiveStatesDownloaded()
```

### getRemoteName

```
→ isWellKnown(seq) ? wellKnownRemoteName() : remoteName(seq)
```

### getStatus

```
→ "Downloading state file <name> for ledger <seq|current>"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 85     | 35         |
| Functions     | 6      | 6          |
