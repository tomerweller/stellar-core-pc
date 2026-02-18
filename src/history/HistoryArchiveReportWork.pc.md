## Pseudocode: stellar-core/src/history/HistoryArchiveReportWork.cpp

A WorkSequence that fetches archive states and reports their info on completion.

### HistoryArchiveReportWork (constructor)

```
fn HistoryArchiveReportWork(app, works):
  super WorkSequence(app,
    "history-archive-report-work",
    works, RETRY_NEVER)
  mGetHistoryArchiveStateWorks = works
```

### onSuccess

```
fn onSuccess():
  for each work in mGetHistoryArchiveStateWorks:
    log archive info:
      name  = work.getArchive().getName()
      server = work.getHistoryArchiveState().server
      currentLedger = work.getHistoryArchiveState()
                          .currentLedger
```

### onFailureRaise

```
fn onFailureRaise():
  for each work in mGetHistoryArchiveStateWorks:
    if work.getState() != WORK_SUCCESS:
      log error: "Failed to obtain archive information"
        for work.getArchive().getName()
      return
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 30     | 18         |
| Functions     | 3      | 3          |
