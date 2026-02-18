## Pseudocode: stellar-core/src/invariant/ArchivedStateConsistency.cpp

Validates consistency between live and hot-archive bucket lists.
Ensures no entry exists in both states simultaneously, evictions
are valid (expired, correct version, TTLs match), and restores
reference the correct source state.

### checkSnapshot

```
checkSnapshot(ledgerState, inMemorySnapshot):
  liveSnapshot = ledgerState.getBucketSnapshot()
  hotArchiveSnapshot = ledgerState.getHotArchiveSnapshot()
  header = liveSnapshot.getLedgerHeader()

  @version(<FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
    → success

  ARCHIVAL_ENTRY_TYPES = {CONTRACT_CODE, CONTRACT_DATA}
  seenKeys = {}
  errorMsg = ""

  "For each entry in the Live BucketList, check"
  "if it also exists in the Hot Archive"
  checkIfLiveEntryInArchive = lambda(be):
    if be.type == LIVEENTRY or INITENTRY:
      lk = LedgerEntryKey(be.liveEntry)
      wasInserted = seenKeys.insert(lk)
      if wasInserted
         AND hotArchiveSnapshot.load(lk):
        errorMsg = "Live entry present in both
                    live and archived state"
        → COMPLETE
    else if be.type == DEADENTRY:
      seenKeys.insert(be.deadEntry)
    → INCOMPLETE

  for each type in ARCHIVAL_ENTRY_TYPES:
    liveSnapshot.scanForEntriesOfType(
      type, checkIfLiveEntryInArchive)
    GUARD errorMsg not empty → errorMsg
    seenKeys.clear()

  → success
```

### checkOnLedgerCommit

```
checkOnLedgerCommit(lclLiveState, lclHotArchiveState,
    persistentEvictedFromLive,
    tempAndTTLEvictedFromLive,
    restoredFromArchive,
    restoredFromLiveState):

  @version(<FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
    → success

  ledgerSeq = lclLiveState.getLedgerSeq() + 1
  ledgerVers = lclLiveState.ledgerVersion

  "Collect all keys to preload"
  allKeys = {}
  for each e in persistentEvictedFromLive:
    key = LedgerEntryKey(e)
    ASSERT: isPersistentEntry(key)
    allKeys.insert(key)

  for each k in tempAndTTLEvictedFromLive:
    ASSERT: NOT isPersistentEntry(k)
    allKeys.insert(k)

  for each (key, entry) in restoredFromArchive:
    if key.type != TTL:
      ASSERT: isPersistentEntry(key)
    allKeys.insert(key)

  for each (key, entry) in restoredFromLiveState:
    allKeys.insert(key)

  "Preload from both live and archived state"
  preloadedLive = bulk-load allKeys from lclLiveState
  preloadedArchived = bulk-load allKeys
    from lclHotArchiveState
    (filter HOT_ARCHIVE_ARCHIVED only)

  deletedKeys = set of tempAndTTLEvictedFromLive

  evictionRes = checkEvictionInvariants(
    preloadedLive, preloadedArchived,
    deletedKeys, persistentEvictedFromLive,
    ledgerSeq, ledgerVers)

  restoreRes = checkRestoreInvariants(
    preloadedLive, preloadedArchived,
    restoredFromArchive, restoredFromLiveState,
    ledgerSeq, ledgerVers)

  GUARD evictionRes or restoreRes not empty
    → concat(evictionRes, restoreRes)
  → success
```

**Calls**: [checkEvictionInvariants](#checkevictioninvariants), [checkRestoreInvariants](#checkrestoreinvariants)

### checkEvictionInvariants

```
checkEvictionInvariants(preloadedLive,
    preloadedArchived, deletedKeys,
    archivedEntries, ledgerSeq, ledgerVers):

  GUARD deletedKeys empty AND archivedEntries empty
    → success

  "Check each persistent entry being archived"
  for each archivedEntry in archivedEntries:
    ASSERT: isPersistentEntry(archivedEntry)
    lk = LedgerEntryKey(archivedEntry)

    GUARD lk found in preloadedArchived
      → error "already present in archive"

    GUARD lk NOT found in preloadedLive
      → error "evicted entry not in live state"

    ttlKey = getTTLKey(archivedEntry)
    GUARD ttlKey NOT found in preloadedLive
      → error "TTL for persistent entry
               does not exist"

    GUARD ttl isLive(ttlEntry, ledgerSeq)
      → error "evicted TTL is still live"

    "Check evicting most up-to-date version"
    @version(>=24):
      GUARD archivedEntry != liveEntry
        → error "outdated entry evicted"

  "Count TTLs and temp entries evicted"
  ttls = 0
  temps = 0
  for each lk in deletedKeys:
    if isTemporaryEntry(lk):
      temps += 1
      GUARD lk NOT in preloadedLive
        → error "evicted temp not in live"

      ttlLk = getTTLKey(lk)
      GUARD ttlLk NOT in preloadedLive
        → error "TTL for temp not in live"
      GUARD isLive(ttlEntry, ledgerSeq)
        → error "evicted temp TTL still live"
    else:
      ttls += 1

  GUARD temps + archivedEntries.size != ttls
    → error "TTL count mismatch"

  → success
```

### checkRestoreInvariants

```
checkRestoreInvariants(preloadedLive,
    preloadedArchived,
    restoredFromArchive,
    restoredFromLiveState,
    ledgerSeq, ledgerVer):

  "Validate restoredFromLiveState entries"
  for each (key, entry) in restoredFromLiveState:
    if key.type == TTL: continue
    GUARD NOT isPersistentEntry(key)
      → error "not a persistent entry"
    GUARD getTTLKey(key)
          NOT in restoredFromLiveState
      → error "TTL missing for restored entry"

  "Validate restoredFromArchive entries"
  for each (key, entry) in restoredFromArchive:
    if key.type == TTL: continue
    GUARD NOT isPersistentEntry(key)
      → error "not a persistent entry"
    GUARD getTTLKey(key)
          NOT in restoredFromArchive
      → error "TTL missing for restored entry"

  "Hot archive restores: not in live, exists"
  "in archive with correct value"
  for each (key, entry) in restoredFromArchive:
    GUARD key found in preloadedLive
      → error "still in live state"
    if key.type == TTL: continue
    GUARD key NOT in preloadedArchived
      → error "not in hot archive"

    @version(>=24):
      "Don't check lastModifiedLedgerSeq"
      isValid =
        archiveEntry.data == entry.data
        AND archiveEntry.ext == entry.ext
      GUARD NOT isValid
        → error "incorrect value"

  "Live state restores: in live, expired,"
  "not in archive"
  for each (key, entry) in restoredFromLiveState:
    GUARD key found in preloadedArchived
      → error "exists in hot archive"

    GUARD key NOT in preloadedLive
      → error "not in live state"
    GUARD liveEntry != entry
      → error "incorrect value"

    if key.type == TTL AND isLive(entry, ledgerSeq):
      → error "not expired"

  → success
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~420   | ~150       |
| Functions     | 5      | 4          |
