## Pseudocode: stellar-core/src/invariant/BucketListIsConsistentWithDatabase.cpp

Verifies that the live bucket list contents match the SQL database.
Checks entry-by-entry consistency and validates offer counts. Only
checks entry types stored in SQL (i.e., offers only, since other types
use BucketListDB).

### Helper: checkAgainstDatabase (entry)

```
checkAgainstDatabase(ltx, entry):
  fromDb = ltx.loadWithoutRecord(
    LedgerEntryKey(entry))
  GUARD fromDb not found
    → error "not found in database"
  GUARD fromDb != entry
    → error "inconsistent state"
  → success
```

### Helper: checkAgainstDatabase (key)

```
checkAgainstDatabase(ltx, key):
  fromDb = ltx.loadWithoutRecord(key)
  GUARD fromDb found
    → error "DEADENTRY found in database"
  → success
```

### Helper: checkDbEntryCounts

```
checkDbEntryCounts(app, range, expectedOfferCount):
  numInDb = ltxRoot.countOffers(range)
  GUARD numInDb != expectedOfferCount
    → error "Incorrect OFFER count"
  → success
```

### checkEntireBucketlist

```
checkEntireBucketlist():
  has = ledgerManager.getLastClosedLedgerHAS()
  bucketLedgerMap = bucketManager
    .loadCompleteLedgerState(has)
  offerCount = 0

  for each (key, entry) in bucketLedgerMap:
    "Skip types supported by BucketListDB"
    if NOT typeNotSupported(key.type):
      continue

    offerCount += 1
    s = checkAgainstDatabase(ltx, entry)
    GUARD s not empty → throw s

  range = [GENESIS_LEDGER_SEQ, has.currentLedger]
  s = checkDbEntryCounts(app, range, offerCount)
  GUARD s not empty → throw s
```

**Calls**: [checkAgainstDatabase (entry)](#helper-checkagainstdatabase-entry), [checkDbEntryCounts](#helper-checkdbentrycounts)

### checkAfterAssumeState

```
checkAfterAssumeState(newestLedger):
  offerCount = 0
  seenKeys = {}

  perBucketCheck = lambda(bucket, ltx):
    for each e in LiveBucketInputIterator(bucket):
      if e.type == LIVEENTRY or INITENTRY:
        if e.liveEntry.data.type != OFFER:
          continue
        key = LedgerEntryKey(e.liveEntry)
        newKey = seenKeys.insert(key)
        if newKey:
          offerCount += 1
          s = checkAgainstDatabase(ltx, e.liveEntry)
          GUARD s not empty → s
      else if e.type == DEADENTRY:
        if e.deadEntry.type != OFFER:
          continue
        newKey = seenKeys.insert(e.deadEntry)
        if newKey:
          s = checkAgainstDatabase(ltx, e.deadEntry)
          GUARD s not empty → s
    → success

  for each level in BucketList.levels:
    for each bucket in [level.curr, level.snap]:
      s = perBucketCheck(bucket, ltx)
      GUARD s not empty → s

  range = [GENESIS_LEDGER_SEQ, newestLedger]
  → checkDbEntryCounts(app, range, offerCount)
```

**Calls**: [checkAgainstDatabase (entry)](#helper-checkagainstdatabase-entry), [checkAgainstDatabase (key)](#helper-checkagainstdatabase-key), [checkDbEntryCounts](#helper-checkdbentrycounts)

### checkOnBucketApply

```
checkOnBucketApply(bucket, oldestLedger,
                   newestLedger, shadowedKeys):
  offerCount = 0
  hasPreviousEntry = false
  previousEntry = null

  for each e in LiveBucketInputIterator(bucket):
    "Verify entries are sorted"
    GUARD hasPreviousEntry
          AND NOT (previousEntry < e)
      → error "out of order entries"
    previousEntry = e
    hasPreviousEntry = true

    if e.type == LIVEENTRY or INITENTRY:
      GUARD e.lastModifiedLedgerSeq < oldestLedger
        → error "beneath lower bound"
      GUARD e.lastModifiedLedgerSeq > newestLedger
        → error "above upper bound"

      "Only check SQL-stored types not shadowed"
      if typeNotSupported(e.data.type)
         AND key NOT in shadowedKeys:
        offerCount += 1
        s = checkAgainstDatabase(ltx, e.liveEntry)
        GUARD s not empty → s
    else:
      if typeNotSupported(e.deadEntry.type)
         AND key NOT in shadowedKeys:
        s = checkAgainstDatabase(ltx, e.deadEntry)
        GUARD s not empty → s

  range = [oldestLedger, newestLedger]
  → checkDbEntryCounts(app, range, offerCount)
```

**Calls**: [checkAgainstDatabase (entry)](#helper-checkagainstdatabase-entry), [checkAgainstDatabase (key)](#helper-checkagainstdatabase-key), [checkDbEntryCounts](#helper-checkdbentrycounts)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~230   | ~100       |
| Functions     | 7      | 7          |
