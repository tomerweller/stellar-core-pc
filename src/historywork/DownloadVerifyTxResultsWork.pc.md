## Pseudocode: stellar-core/src/historywork/DownloadVerifyTxResultsWork.cpp

Extends BatchWork. For each checkpoint in a range, yields a 2-step work sequence: download tx-results file, then verify it.

### constructor

```
store downloadDir, range, archive
mCurrCheckpoint = range.mFirst
```

### getStatus

```
if not done and not aborting:
  → fmtProgress(app, "Downloading and verifying results files",
                 range, mCurrCheckpoint)
→ BatchWork::getStatus()
```

**Calls**: [fmtProgress](Progress.pc.md#fmtProgress)

### hasNext

```
→ mCurrCheckpoint < range.limit()
```

### resetIter

```
mCurrCheckpoint = range.mFirst
```

### yieldMoreWork

```
GUARD !hasNext() → error

ft = FileTransferInfo(downloadDir, RESULTS, mCurrCheckpoint)
w1 = new GetAndUnzipRemoteFileWork(app, ft, archive)
w2 = new VerifyTxResultsWork(app, downloadDir, mCurrCheckpoint)

mCurrCheckpoint += checkpointFrequency

→ WorkSequence [w1, w2]
```

**Calls**: [GetAndUnzipRemoteFileWork](GetAndUnzipRemoteFileWork.pc.md#constructor) | [VerifyTxResultsWork](VerifyTxResultsWork.pc.md#constructor)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 50     | 25         |
| Functions     | 5      | 5          |
