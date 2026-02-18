## Pseudocode: stellar-core/src/historywork/GetAndUnzipRemoteFileWork.cpp

Extends Work. Orchestrates a 3-phase process: download remote file → validate/rename → gunzip. Selects random archive if none specified.

### constructor

```
store ft (FileTransferInfo), archive, logErrorOnFailure
"Passing nullptr for the archive argument will cause the work to
 select a new readable history archive at random each time it runs / retries."
```

### getStatus

```
if mGunzipFileWork:   → mGunzipFileWork.getStatus()
else if mGetRemoteFileWork: → mGetRemoteFileWork.getStatus()
→ BasicWork::getStatus()
```

### doReset

```
remove ft.localPath_nogz
remove ft.localPath_gz
remove ft.localPath_gz_tmp
mGetRemoteFileWork = null
mGunzipFileWork = null
```

### doWork

STATE_MACHINE: GetAndUnzip
  STATES: [Initial, Downloading, Gunzipping]
  TRANSITIONS:
    Initial → Downloading:   spawn GetRemoteFileWork
    Downloading → Gunzipping: download success + validateFile
    Gunzipping → (terminal):  gunzip complete + .nogz exists

```
if mGunzipFileWork:
  "Download completed, unzipping started"
  ASSERT: mGetRemoteFileWork exists
  ASSERT: mGetRemoteFileWork.state == SUCCESS
  state = mGunzipFileWork.getState()
  if state == SUCCESS and !exists(ft.localPath_nogz):
    → FAILURE (.nogz not found)
  → state

else if mGetRemoteFileWork:
  "Download started"
  state = mGetRemoteFileWork.getState()
  if state == SUCCESS:
    if !validateFile():
      → FAILURE
    mGunzipFileWork = addWork<GunzipFileWork>(
      ft.localPath_gz, keepExisting=false, RETRY_NEVER)
    → RUNNING
  → state

else:
  "Initial: start download"
  mGetRemoteFileWork = addWork<GetRemoteFileWork>(
    ft.remoteName, ft.localPath_gz_tmp, archive, RETRY_NEVER)
  → RUNNING
```

**Calls**: [GetRemoteFileWork](GetRemoteFileWork.pc.md#getCommand) | [GunzipFileWork](GunzipFileWork.pc.md#getCommand)

### validateFile

```
GUARD !exists(ft.localPath_gz_tmp) → false (.tmp not found)

if exists(ft.localPath_gz):
  GUARD remove(ft.localPath_gz) fails → false

GUARD rename(ft.localPath_gz_tmp → ft.localPath_gz) fails → false
GUARD !exists(ft.localPath_gz) → false (.gz not found after rename)

→ true
```

### onFailureRaise

```
"Blame archive if file was downloaded but failed validation"
archive = getArchive()
if archive:
  log "archive: file is maybe corrupt"
```

### onSuccess

```
ledgerApplyManager.fileDownloaded(ft.type)
```

### getArchive

```
if mGetRemoteFileWork and mGetRemoteFileWork.state == SUCCESS:
  → mGetRemoteFileWork.getCurrentArchive()
→ null
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 180    | 55         |
| Functions     | 8      | 8          |
