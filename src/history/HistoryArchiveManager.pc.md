## Pseudocode: stellar-core/src/history/HistoryArchiveManager.cpp

Manages a set of configured history archives, providing selection, validation, and initialization.

### HistoryArchiveManager (constructor)

```
fn HistoryArchiveManager(app):
  for each archiveConfiguration in app.config.HISTORY:
    mArchives.append(
      HistoryArchive(archiveConfiguration))
```

### checkSensibleConfig

```
fn checkSensibleConfig():
  classify each archive into:
    readOnly  (hasGetCmd and !hasPutCmd)
    readWrite (hasGetCmd and hasPutCmd)
    writeOnly (!hasGetCmd and hasPutCmd)
    inert     (!hasGetCmd and !hasPutCmd)

  badArchives = false

  for each a in inertArchives:
    log fatal: "no get or put command"
    badArchives = true

  for each a in writeOnlyArchives:
    log fatal: "has put but no get command"
    badArchives = true

  if no readable archives (readOnly + readWrite):
    if app.config.RUN_STANDALONE:
      log info (ok, standalone)
    else:
      log fatal: "catchup will fail"
      badArchives = true

  if readWriteArchives is empty:
    log warning: "history will not be written"

  if badArchives:
    → false
  → true
```

### selectRandomReadableHistoryArchive

```
fn selectRandomReadableHistoryArchive():
  "First try for archives that only have a get
   command; they're archives we're explicitly not
   publishing to, so likely ones we want."
  archives = filter mArchives where
    hasGetCmd and !hasPutCmd

  "If we have none of those, accept those
   with get+put"
  if archives is empty:
    archives = filter mArchives where hasGetCmd

  if archives is empty:
    → error "No GET-enabled history archive"

  if archives.size() == 1:
    → archives[0]

  i = random(0, archives.size() - 1)
  → archives[i]
```

### getHistoryArchiveReportWork

```
fn getHistoryArchiveReportWork():
  hasWorks = []
  for each archive in mArchives:
    hasWorks.append(
      GetHistoryArchiveStateWork(
        app, 0, archive, false, RETRY_NEVER))
  → HistoryArchiveReportWork(app, hasWorks)
```

**Calls:** `GetHistoryArchiveStateWork`, `HistoryArchiveReportWork`

### getCheckLedgerHeaderWork

```
fn getCheckLedgerHeaderWork(lhhe):
  checkWorks = []
  for each archive in mArchives:
    checkWorks.append(
      CheckSingleLedgerHeaderWork(app, archive, lhhe))
  → WorkSequence(app, "archive-ledger-check",
      checkWorks, RETRY_NEVER,
      stopOnFirstFailure=false)
```

### initializeHistoryArchive

```
fn initializeHistoryArchive(archName):
  archive = getHistoryArchive(archName)
  GUARD !archive
    → false ("Can't initialize unknown archive")

  "First check that there's no existing HAS"
  getHas = ws.executeWork<GetHistoryArchiveStateWork>(
    0, archive, "hist-init", 0)
  if getHas.state == WORK_SUCCESS:
    → false ("archive already initialized!")

  has = new HistoryArchiveState
  has.resolveAllFutures()
  has.networkPassphrase = app.config.NETWORK_PASSPHRASE

  putHas = ws.executeWork<PutHistoryArchiveStateWork>(
    has, archive)
  → putHas.state == WORK_SUCCESS
```

**Calls:** `GetHistoryArchiveStateWork`, `PutHistoryArchiveStateWork`

### publishEnabled

```
fn publishEnabled():
  → any archive in mArchives where
      hasGetCmd and hasPutCmd
```

### getHistoryArchive

```
fn getHistoryArchive(name):
  → find first archive where archive.name == name
    (or null if not found)
```

### getWritableHistoryArchives

```
fn getWritableHistoryArchives():
  → filter mArchives where
      hasGetCmd and hasPutCmd
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 220    | 80         |
| Functions     | 8      | 8          |
