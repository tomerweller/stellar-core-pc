## Pseudocode: stellar-core/src/historywork/CheckSingleLedgerHeaderWork.cpp

"Takes an LHHE for a given point in history (likely the LCL), downloads the containing checkpoint file from an archive and checks that the archive agrees with it. Exists for use by the offline self-check command."

### constructor

```
store archive, expected LHHE
retry = NEVER
```

### doReset

```
mGetLedgerFileWork = null
downloadDir = new TmpDir
checkpoint = checkpointContainingLedger(expected.ledgerSeq)
ft = FileTransferInfo(downloadDir, LEDGER, checkpoint)
```

### doWork

```
GUARD expected.ledgerSeq == 0 → SUCCESS

"Phase 1: download checkpoint file"
if !mGetLedgerFileWork:
  mGetLedgerFileWork = addWork<GetAndUnzipRemoteFileWork>(ft, archive, RETRY_NEVER)
  → RUNNING
else if !mGetLedgerFileWork.isDone():
  → mGetLedgerFileWork.getState()
else if mGetLedgerFileWork.getState() != SUCCESS:
  → mGetLedgerFileWork.getState()

"Phase 2: scan file for matching header"
"Theoretically we could do this scan in multiple steps with state transitions,
 but a ledger header file is 30kb: reading it synchronously is nearly instant."
open ft.localPath_nogz() as XDR stream
headersToRead = checkpointFrequency

while stream.readOne(lhhe):
  GUARD headersToRead == 0 → FAILURE (too many headers)
  headersToRead -= 1

  if lhhe.ledgerSeq == expected.ledgerSeq:
    if lhhe == expected:
      → SUCCESS
    else:
      → FAILURE (mismatch)

→ FAILURE (header not found in file)
```

**Calls**: [GetAndUnzipRemoteFileWork](GetAndUnzipRemoteFileWork.pc.md#constructor)

### onSuccess

```
mark checkSuccess metric
```

### onFailureRaise

```
mark checkFailed metric
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 120    | 40         |
| Functions     | 5      | 5          |
