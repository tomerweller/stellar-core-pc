## Pseudocode: stellar-core/src/historywork/BatchDownloadWork.cpp

Extends BatchWork. Downloads a range of checkpoint files (ledger headers, txsets, etc.) by yielding one GetAndUnzipRemoteFileWork per checkpoint.

### constructor

```
store range, fileType, downloadDir, archive
set mNext = range.mFirst
```

### getStatus

```
if not done and not aborting:
  → fmtProgress(app, "downloading <type> files", range, mNext)
→ BatchWork::getStatus()
```

**Calls**: [fmtProgress](Progress.pc.md#fmtProgress)

### yieldMoreWork

```
GUARD !hasNext() → null (with warning)

ft = FileTransferInfo(downloadDir, fileType, mNext)
work = new GetAndUnzipRemoteFileWork(app, ft, archive)
mNext += checkpointFrequency

→ work
```

**Calls**: [GetAndUnzipRemoteFileWork](GetAndUnzipRemoteFileWork.pc.md#constructor)

### hasNext

```
→ mNext < range.limit()
```

### resetIter

```
mNext = range.mFirst
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 45     | 25         |
| Functions     | 5      | 5          |
