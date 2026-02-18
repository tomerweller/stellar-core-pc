## Pseudocode: stellar-core/src/historywork/FetchRecentQsetsWork.cpp

Extends Work. Fetches the history archive state, downloads recent SCP messages (~100 checkpoints = ~9 hours), and scans them for QSets.

### constructor

```
store ledgerNum
```

### doReset

```
mGetHistoryArchiveStateWork = null
mDownloadSCPMessagesWork = null
downloadDir = new TmpDir
```

### doWork

```
"Phase 1: fetch remote history archive state"
if !mGetHistoryArchiveStateWork:
  mGetHistoryArchiveStateWork = addWork<GetHistoryArchiveStateWork>(seq=0)
  → RUNNING
else if mGetHistoryArchiveStateWork.getState() != SUCCESS:
  → mGetHistoryArchiveStateWork.getState()

"Phase 2: download some SCP messages; for now we just pull the past 100
 checkpoints = 9 hours of history, which should be enough to see a message
 about every active qset."
CONST NUM_CHECKPOINTS = 100
step = checkpointFrequency
window = NUM_CHECKPOINTS * step
lastSeq = mLedgerNum
firstSeq = (lastSeq < window) ? (step - 1) : (lastSeq - window)

if !mDownloadSCPMessagesWork:
  range = CheckpointRange::inclusive(firstSeq, lastSeq, step)
  mDownloadSCPMessagesWork = addWork<BatchDownloadWork>(
    range, SCP, downloadDir)
  → RUNNING
else if mDownloadSCPMessagesWork.getState() != SUCCESS:
  → mDownloadSCPMessagesWork.getState()

"Phase 3: extract the qsets"
for each checkpoint i in [firstSeq..lastSeq] step step:
  open SCP file for checkpoint i
  while readOne(scpEntry):
    if scpEntry.ledgerSeq > mLedgerNum:
      break

→ SUCCESS
```

**Calls**: [GetHistoryArchiveStateWork](GetHistoryArchiveStateWork.pc.md#doWork) | [BatchDownloadWork](BatchDownloadWork.pc.md#yieldMoreWork)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 70     | 35         |
| Functions     | 3      | 3          |
