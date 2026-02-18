## Pseudocode: stellar-core/src/transactions/ParallelApplyUtils.cpp

Multi-layered ledger state management for parallel Soroban
transaction application. Models global, per-thread, and
per-op state maps with "newer overrides older" semantics,
plus special handling for read-only TTL bumps that can
commute across parallel clusters (see CAP-0063).

### Helper: getReadWriteKeysForStage

```
result = empty set
for each txBundle in stage:
  for each key in txBundle.footprint.readWrite:
    result.add(key)
    if isSorobanEntry(key):
      result.add(getTTLKey(key))
→ result
```

### Helper: maybeMergeRoTTLBumps

"Read Only bumps will always be updating a
 pre-existing value. TTL creation or deletion
 are write conflicts that don't have merge
 special casing."

```
if newEntry has value AND oldEntry has value
   AND key.type == TTL:
  ASSERT: newEntry.data.type == TTL
  ASSERT: oldEntry.data.type == TTL
  if key NOT in readWriteSet:
    oldTTL = max(oldTTL, newTTL)
    → true
→ false
```

NOTE: When a TTL key is NOT in the RW set, the
bump is read-only and can be merged via max().
If in the RW set, a real write conflict exists
and we must replace the entry entirely.

### Helper: preParallelApplyAndCollectModifiedClassicEntries

"First call preParallelApply on all transactions,
 and then load from footprints. This order is important
 because preParallelApply modifies the fee source
 accounts and those accounts could show up in the
 footprint of a different transaction."

```
ASSERT: thread is main OR apply thread

"Make sure to call preParallelApply on all txs
 because this will modify the fee source accounts
 sequence numbers."
for each stage in stages:
  for each txBundle in stage:
    txBundle.tx.preParallelApply(
      ltx, meta, resPayload, sorobanConfig)

for each stage in stages:
  for each txBundle in stage:
    for each key in footprint.readWrite
                    + footprint.readOnly:
      if isSorobanEntry(key):
        continue
      entryPair = ltx.getNewestVersionBelowRoot(key)
      if not entryPair.found:
        continue
      entry = entryPair.ledgerEntry or null
      globalEntryMap.emplace(key, {entry, dirty=false})
```

**Calls**: [preParallelApply](TransactionFrame.pc.md#preParallelApply)

### Helper: buildRoTTLSet

"Construct a set of all the TTL keys associated with
 all RO soroban (code-or-data) keys named in the
 footprint. Since RO and RW footprints are disjoint,
 we only have to look at the RO set."

```
roTTLSet = empty set
for each key in txBundle.footprint.readOnly:
  if not isSorobanEntry(key):
    continue
  roTTLSet.add(getTTLKey(key))
→ roTTLSet
```

### Helper: updateMaxOfRoTTLBump

"Accumulate into the buffer of roTTLBumps the max of
 any existing entry and the provided updatedLE."

```
[it, emplaced] = roTTLBumps.emplace(key, ttl(updatedLe))
if not emplaced:
  it.value = max(it.value, ttl(updatedLe))
```

---

### PreV23LedgerAccessHelper::getLedgerEntryOpt

```
entry = ltx.loadWithoutRecord(key)
if entry exists:
  → entry.current()
→ null
```

### PreV23LedgerAccessHelper::getLedgerVersion

```
→ ltx.loadHeader().ledgerVersion
```

### PreV23LedgerAccessHelper::getLedgerSeq

```
→ ltx.loadHeader().ledgerSeq
```

### PreV23LedgerAccessHelper::upsertLedgerEntry

```
entry = ltx.load(key)
if entry exists:
  entry.current = newEntry
  → false   // was update
else:
  ltx.create(newEntry)
  → true    // was create
```

### PreV23LedgerAccessHelper::eraseLedgerEntryIfExists

```
entry = ltx.load(key)
if entry exists:
  ltx.erase(key)
  → true
→ false
```

---

### ParallelLedgerAccessHelper (constructor)

```
ASSERT: ledgerInfo.seq == threadState.snapshotSeq + 1
```

### ParallelLedgerAccessHelper::getLedgerEntryOpt

```
→ threadState.getLiveEntryOpt(key)
```

### ParallelLedgerAccessHelper::getLedgerSeq

```
applySeq = ledgerInfo.getLedgerSeq()
ASSERT: applySeq == snapshotSeq + 1
→ applySeq
```

### ParallelLedgerAccessHelper::getLedgerVersion

```
→ ledgerInfo.getLedgerVersion()
```

### ParallelLedgerAccessHelper::upsertLedgerEntry

```
→ threadState.upsertEntry(key, entry, ledgerSeq)
```

### ParallelLedgerAccessHelper::eraseLedgerEntryIfExists

```
→ threadState.eraseEntryIfExists(key)
```

---

### GlobalParallelApplyLedgerState (constructor)

```
ASSERT: ltx.header.ledgerSeq == snapshotSeq + 1

"From now on, we will be using globalState,
 liveSnapshots, and the hotArchive to collect
 all entries."
preParallelApplyAndCollectModifiedClassicEntries(
  app, ltx, stages, globalEntryMap, sorobanConfig)
```

**Calls**: [preParallelApplyAndCollectModifiedClassicEntries](#preParallelApplyAndCollectModifiedClassicEntries)

### GlobalParallelApplyLedgerState::commitChangesToLedgerTxn

```
open inner ltx

for each (key, entry) in globalEntryMap:
  if not entry.isDirty:
    continue

  if entry has value:
    ltxEntry = ltxInner.load(key)
    if ltxEntry exists:
      ltxEntry.current = entry.value
    else:
      ltxInner.create(entry.value)
  else:
    ltxEntry = ltxInner.load(key)
    if ltxEntry exists:
      ltxInner.erase(key)

"let the ltx know what keys need to be removed
 from the Hot Archive"
for each (key, entry) in restoredEntries.hotArchive:
  if key.type != TTL:
    ttlKey = getTTLKey(key)
    ASSERT: ttlKey in restoredEntries.hotArchive
    ltxInner.markRestoredFromHotArchive(
      entry, ttlEntry)

ltxInner.commit()
```

### GlobalParallelApplyLedgerState::getSnapshotLedgerSeq

```
ASSERT: liveSnapshot.seq == hotArchiveSnapshot.seq
ASSERT: liveSnapshot.seq == inMemorySorobanState.seq
→ liveSnapshot.getLedgerSeq()
```

### GlobalParallelApplyLedgerState::commitChangeFromThread

```
if not entry.isDirty:
  return

[it, inserted] = globalEntryMap.emplace(key, entry)
if not inserted:
  if not maybeMergeRoTTLBumps(key, entry,
                               it.value, rwSet):
    it.value = entry
```

**Calls**: [maybeMergeRoTTLBumps](#maybeMergeRoTTLBumps)

### GlobalParallelApplyLedgerState::commitChangesFromThread

```
for each (key, entry) in thread.entryMap:
  commitChangeFromThread(key, entry, rwSet)
restoredEntries.addRestoresFrom(
  thread.getRestoredEntries())
```

**Calls**: [commitChangeFromThread](#commitChangeFromThread)

### GlobalParallelApplyLedgerState::commitChangesFromThreads

```
ASSERT: thread is main OR apply thread
rwSet = getReadWriteKeysForStage(stage)
for each thread in threads:
  commitChangesFromThread(app, thread, rwSet)
```

**Calls**: [getReadWriteKeysForStage](#getReadWriteKeysForStage), [commitChangesFromThread](#commitChangesFromThread)

---

### ThreadParallelApplyLedgerState::collectClusterFootprintEntriesFromGlobal

"As part of the initialization, we need to collect all
 the keys that are in the global state map."

```
ASSERT: thread is main OR apply thread

for each txBundle in cluster:
  for each key in footprint.readWrite
                  + footprint.readOnly:
    if key already in threadEntryMap:
      continue
    if key in globalEntryMap:
      if globalEntry has value:
        threadEntryMap.emplace(key,
          cleanPopulated(globalEntry.value))
      else:
        threadEntryMap.emplace(key, cleanEmpty())
    if isSorobanEntry(key):
      repeat lookup for getTTLKey(key)
```

### ThreadParallelApplyLedgerState (constructor)

```
copy hotArchive, live snapshot, inMemorySorobanState
ASSERT: global.snapshotSeq == local snapshotSeq
previouslyRestoredEntries.addRestoresFrom(
  global.getRestoredEntries())
collectClusterFootprintEntriesFromGlobal(
  app, global, cluster)
```

**Calls**: [collectClusterFootprintEntriesFromGlobal](#collectClusterFootprintEntriesFromGlobal)

### ThreadParallelApplyLedgerState::flushRoTTLBumpsInTxWriteFootprint

```
for each key in txBundle.footprint.readWrite:
  if not isSorobanEntry(key):
    continue
  ttlKey = getTTLKey(key)
  bump = roTTLBumps.find(ttlKey)
  if bump exists:
    "If we have residual RO TTL bumps for this
     key, the entry must exist."
    ttlEntry = getLiveEntryOpt(ttlKey)
    ASSERT: ttlEntry exists
    ASSERT: ttl(ttlEntry) ≤ bump.value
    MUTATE ttlEntry TTL = bump.value
    upsertEntry(ttlKey, ttlEntry, snapshotSeq+1)
    roTTLBumps.erase(ttlKey)
```

**Calls**: [getLiveEntryOpt](#getLiveEntryOpt)

### ThreadParallelApplyLedgerState::flushRemainingRoTTLBumps

```
for each (key, ttlBump) in roTTLBumps:
  entryOpt = getLiveEntryOpt(key)
  "The entry should always exist. If the entry
   was deleted, we would've erased the TTL key."
  ASSERT: entryOpt exists
  if ttl(entryOpt) < ttlBump:
    updated = copy of entryOpt
    MUTATE updated TTL = ttlBump
    upsertEntry(key, updated, snapshotSeq+1)
```

**Calls**: [getLiveEntryOpt](#getLiveEntryOpt)

### ThreadParallelApplyLedgerState::getLiveEntryOpt

```
if key in threadEntryMap:
  → threadEntryMap[key].ledgerEntry

"If an entry was restored from the hot archive,
 both the ttl entry and the entry itself are
 updated — so if key is missing from threadEntryMap,
 it could not have been restored from hot archive."
ASSERT: key was NOT restored from hotArchive

if isInMemoryType(key):
  res = inMemorySorobanState.get(key)
else:
  res = liveSnapshot.load(key)

→ res if found, else null
```

### ThreadParallelApplyLedgerState::upsertEntry

```
threadEntryMap[key] = dirtyPopulated(entry)
MUTATE entry lastModifiedLedgerSeq = ledgerSeq
```

### ThreadParallelApplyLedgerState::eraseEntry

```
threadEntryMap[key] = dirtyEmpty()
```

### ThreadParallelApplyLedgerState::commitChangeFromSuccessfulOp

```
oldEntryOpt = getLiveEntryOpt(key)
if entryOpt AND oldEntryOpt
   AND key in roTTLSet:
  "Accumulate RO bumps instead of writing
   them to the entryMap"
  ASSERT: ttl(entryOpt) ≥ ttl(oldEntryOpt)
  updateMaxOfRoTTLBump(roTTLBumps, key, entryOpt)
else if entryOpt:
  upsertEntry(key, entryOpt, snapshotSeq+1)
else:
  eraseEntry(key)
```

**Calls**: [getLiveEntryOpt](#getLiveEntryOpt), [updateMaxOfRoTTLBump](#updateMaxOfRoTTLBump)

### ThreadParallelApplyLedgerState::setEffectsDeltaFromSuccessfulOp

```
ASSERT: res.success
for each (key, entry) in res.modifiedEntryMap:
  prevLe = getLiveEntryOpt(key)
  if prevLe:
    delta.previous = prevLe
  else:
    "check if restored from hot archive"
    if key in res.restoredEntries.hotArchive:
      delta.previous = hotArchiveEntry
  if entry has value:
    delta.current = entry
  ASSERT: delta has current OR previous
  effects.setDeltaEntry(key, delta)
```

**Calls**: [getLiveEntryOpt](#getLiveEntryOpt)

### ThreadParallelApplyLedgerState::commitChangesFromSuccessfulOp

```
ASSERT: res.success
roTTLSet = buildRoTTLSet(txBundle)
for each (key, entryOpt) in res.modifiedEntryMap:
  commitChangeFromSuccessfulOp(key, entryOpt,
                                roTTLSet)
restoredEntries.addRestoresFrom(
  res.getRestoredEntries())
```

**Calls**: [buildRoTTLSet](#buildRoTTLSet), [commitChangeFromSuccessfulOp](#commitChangeFromSuccessfulOp)

### ThreadParallelApplyLedgerState::entryWasRestored

```
→ threadRestoredEntries.entryWasRestored(key)
   OR previouslyRestoredEntries.entryWasRestored(key)
```

### ThreadParallelApplyLedgerState::getSnapshotLedgerSeq

```
ASSERT: liveSnapshot.seq == hotArchiveSnapshot.seq
ASSERT: liveSnapshot.seq == inMemorySorobanState.seq
→ liveSnapshot.getLedgerSeq()
```

---

### OpParallelApplyLedgerState (constructor)

```
store reference to parent threadState
```

### OpParallelApplyLedgerState::getLiveEntryOpt

```
if key in opEntryMap:
  → opEntryMap[key]
else:
  → threadState.getLiveEntryOpt(key)
```

NOTE: "Most of the time we expect to be calling
this function on an empty mOpEntryMap — during op
setup — and so to read through to the underlying
mThreadState."

**Calls**: [ThreadParallelApplyLedgerState::getLiveEntryOpt](#getLiveEntryOpt)

### OpParallelApplyLedgerState::upsertEntry

"There are 4 cases: (1) exists in parent but not
 opMap → logical update, (2) exists in both →
 update, (3) not in parent but in opMap → update
 to earlier create, (4) not in either → logical
 create."

```
liveEntryExistedAlready = getLiveEntryOpt(key)
                          has value
opEntryMap[key] = entry
MUTATE entry lastModifiedLedgerSeq = ledgerSeq
→ NOT liveEntryExistedAlready
```

NOTE: Returns true only for case 4 (logical create).

**Calls**: [getLiveEntryOpt](#OpParallelApplyLedgerState-getLiveEntryOpt)

### OpParallelApplyLedgerState::eraseEntryIfExists

```
liveEntryExistedAlready = getLiveEntryOpt(key)
                          has value
if liveEntryExistedAlready:
  "only erase if entry exists in parents,
   otherwise we produce mismatched erases"
  opEntryMap[key] = null
→ liveEntryExistedAlready
```

**Calls**: [getLiveEntryOpt](#OpParallelApplyLedgerState-getLiveEntryOpt)

### OpParallelApplyLedgerState::entryWasRestored

```
if opRestoredEntries.entryWasRestored(key):
  → true
→ threadState.entryWasRestored(key)
```

### OpParallelApplyLedgerState::addHotArchiveRestore

```
opRestoredEntries.addHotArchiveRestore(
  key, entry, ttlKey, ttlEntry)
```

### OpParallelApplyLedgerState::addLiveBucketlistRestore

```
opRestoredEntries.addLiveBucketlistRestore(
  key, entry, ttlKey, ttlEntry)
```

### OpParallelApplyLedgerState::takeSuccess

```
→ ParallelTxReturnVal{
    success=true,
    entryMap=move(opEntryMap),
    restoredEntries=move(opRestoredEntries)}
```

### OpParallelApplyLedgerState::takeFailure

```
→ ParallelTxReturnVal{success=false, empty map}
```

### OpParallelApplyLedgerState::getSnapshotLedgerSeq

```
→ threadState.getSnapshotLedgerSeq()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 680    | 310        |
| Functions     | 40     | 40         |
