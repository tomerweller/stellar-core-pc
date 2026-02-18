## Pseudocode: stellar-core/src/main/QueryServer.cpp

HTTP query server for bucket list lookups. Runs on
a thread pool, each thread holds its own snapshot
of the live and hot archive bucket lists.

### Constructor

```
function QueryServer(address, port, maxClient,
    threadPoolSize, bucketSnapshotManager):
  mServer = HTTP server(address, port,
    maxClient, threadPoolSize)

  add404 handler → notFound
  addRoute("getledgerentryraw", getLedgerEntryRaw)
  addRoute("getledgerentry", getLedgerEntry)

  workerPids = mServer.start()
  for each pid in workerPids:
    mBucketListSnapshots[pid] =
      snapshotManager
        .copySearchableLiveBucketListSnapshot()
    mHotArchiveBucketListSnapshots[pid] =
      snapshotManager
        .copySearchableHotArchiveBucketListSnapshot()
```

### safeRouter

```
function safeRouter(route, params, body, out retStr):
  try:
    → route(self, params, body, retStr)
  on exception e:
    retStr = "exception: " + e.message
    → false
```

### getLedgerEntryRaw

```
function getLedgerEntryRaw(params, body, out retStr):
  parse POST params from body
  keys = paramMap["key"]
  snapshotLedger = parseOptionalParam("ledgerSeq")

  GUARD keys is empty
    → error "Must specify ledger key in POST body"

  snapshotPtr = mBucketListSnapshots[this_thread]
  snapshotManager.maybeCopySnapshot(snapshotPtr)

  orderedKeys = set of decoded LedgerKeys from keys

  if snapshotLedger specified:
    root["ledgerSeq"] = snapshotLedger
    loadedKeys = bl.loadKeysFromLedger(
      orderedKeys, snapshotLedger)
    GUARD loadedKeys not found
      → false, "Ledger not found"
  else:
    loadedKeys = bl.loadKeys(orderedKeys, "query")
    root["ledgerSeq"] = bl.getLedgerSeq()

  for each entry in loadedKeys:
    root["entries"].append(toOpaqueBase64(entry))

  retStr = JSON(root)
  → true
```

### getLedgerEntry

"This query needs to load all the given ledger
 entries and their state (live, archived, new).
 Three passes:
 1. Load all keys from the live BucketList
 2. For any Soroban keys not in the live BucketList,
    load them from the Hot Archive
 3. Load TTL keys for any live Soroban entries"

```
function getLedgerEntry(params, body, out retStr):
  parse POST params from body
  keys = paramMap["key"]
  snapshotLedger = parseOptionalParam("ledgerSeq")

  GUARD keys is empty
    → false, "Must specify key in POST body"

  for each key in keys:
    decoded = fromOpaqueBase64(key)
    GUARD decoded.type == TTL
      → false, "TTL keys are not allowed"
    GUARD duplicate key
      → false, "Duplicate keys"
    add to keysToSearch, inputOrderedKeys

  refresh live and hot archive snapshots

  ledgerSeq = snapshotLedger or liveBl.getLedgerSeq
  root["ledgerSeq"] = ledgerSeq

  "Pass 1: Load all keys from the live BucketList"
  liveEntries = liveBl.loadKeysFromLedger(
    keysToSearch, ledgerSeq)
  GUARD liveEntries not found
    → false, "Ledger not found"

  "Remove keys found in live bucketList"
  for each le in liveEntries:
    keysToSearch.erase(LedgerEntryKey(le))

  "Pass 2: Query Hot Archive for unfound Soroban keys"
  hotArchiveKeysToSearch = soroban keys
    remaining in keysToSearch
  if hotArchiveKeysToSearch is not empty:
    archivedEntries = hotArchiveBl
      .loadKeysFromLedger(hotArchiveKeysToSearch,
        ledgerSeq)
    GUARD archivedEntries not found
      → false, "Ledger not found"

  "Pass 3: Load TTL keys for live Soroban entries"
  ttlKeys = getTTLKey(le) for each live
    Soroban entry
  if ttlKeys not empty:
    ttlEntries = liveBl.loadKeysFromLedger(
      ttlKeys, ledgerSeq)

  build ttlMap from ttlEntries

  "Format live entries"
  for each le in liveEntries:
    if isSorobanEntry(le):
      ttl = ttlMap[getTTLKey(le)]
      if isLive(ttl, ledgerSeq):
        state = "live", include liveUntilLedgerSeq
      else if isPersistentEntry:
        state = "archived", liveUntilLedgerSeq = 0
      else:
        "Archived temporary entries: not-found"
        state = "not-found"
    else:
      state = "live"

  "Format archived entries"
  for each be in archivedEntries:
    le = be.archivedEntry
    keysToSearch.erase(le)
    state = "archived", liveUntilLedgerSeq = 0

  "Remaining keys are not-found"
  for each key in keysToSearch:
    state = "not-found"

  "Add entries in original input order"
  for each key in inputOrderedKeys:
    root["entries"].append(responseEntries[key])

  retStr = JSON(root)
  → true
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 395    | 114        |
| Functions     | 5      | 5          |
