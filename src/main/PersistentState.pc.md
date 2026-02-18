## Pseudocode: stellar-core/src/main/PersistentState.cpp

SQLite-backed key-value store for persistent node
state (LCL, history archive state, SCP slots, tx sets,
network passphrase, upgrade data).

Two tables: `storestate` (LCL-related) and `slotstate`
(SCP/consensus-related).

```
mapping = [
  "lastclosedledger", "historyarchivestate",
  "databaseschema",   "networkpassphrase",
  "rebuildledger",    "ledgerupgrades",
  "lastscpdataxdr",   "txset"
]
```

### Constructor

```
function PersistentState(app):
  ASSERT: threadIsMain()
  mApp = app
```

### getState

```
function getState(entry, session):
  ASSERT: threadIsMain() or APPLY thread
  → getFromDb(getStoreStateName(entry),
      session, getDBForEntry(entry))
```

### setState

```
function setState(entry, value, session):
  ASSERT: threadIsMain() or APPLY thread
  updateDb(getStoreStateName(entry),
    value, session, getDBForEntry(entry))
```

### getDBForEntry

```
function getDBForEntry(entry):
  ASSERT: entry != kLastEntry
  → entry <= kRebuildLedger
    ? kLCLTableName : kSlotTableName
```

### getStoreStateName

```
function getStoreStateName(n, subscript=0):
  GUARD n < 0 or n >= kLastEntry
    → error "unknown entry"
  res = mapping[n]
  if (n == kLastSCPDataXDR and subscript > 0)
     or n == kRebuildLedger:
    res += to_string(subscript)
  → res
```

### getStoreStateNameForTxSet

```
function getStoreStateNameForTxSet(txSetHash):
  → mapping[kTxSet] + binToHex(txSetHash)
```

### hasTxSet

```
function hasTxSet(txSetHash):
  ASSERT: threadIsMain()
  entry = getStoreStateNameForTxSet(txSetHash)
  count = SQL "SELECT COUNT(*) FROM slotstate
               WHERE statename = entry"
  → count > 0
```

### getSCPStateAllSlots

```
function getSCPStateAllSlots(table):
  ASSERT: threadIsMain()
  states = map<uint32, string>
  for i in 0..MAX_SLOTS_TO_REMEMBER:
    val = getFromDb(
      getStoreStateName(kLastSCPDataXDR, i),
      session, table)
    if val not empty:
      states[i] = val
  → states
```

### setSCPStateForSlot

```
function setSCPStateForSlot(slot, value):
  ASSERT: threadIsMain()
  slotIdx = slot % (MAX_SLOTS_TO_REMEMBER + 1)
  updateDb(
    getStoreStateName(kLastSCPDataXDR, slotIdx),
    value, session, kSlotTableName)
```

### setSCPStateV1ForSlot

```
function setSCPStateV1ForSlot(slot, value, txSets):
  ASSERT: threadIsMain()
  begin SQL transaction
    setSCPStateForSlot(slot, value)
    for each (hash, data) in txSets:
      updateDb(getStoreStateNameForTxSet(hash),
        data, session, kSlotTableName)
  commit
```

### shouldRebuildForOfferTable

```
function shouldRebuildForOfferTable():
  ASSERT: threadIsMain()
  → getFromDb(
      getStoreStateName(kRebuildLedger, OFFER))
      is not empty
```

### clearRebuildForOfferTable / setRebuildForOfferTable

```
function clearRebuildForOfferTable():
  ASSERT: threadIsMain()
  updateDb(getStoreStateName(kRebuildLedger,OFFER),
    "", session, kLCLTableName)

function setRebuildForOfferTable():
  ASSERT: threadIsMain()
  updateDb(getStoreStateName(kRebuildLedger,OFFER),
    "1", session, kLCLTableName)
```

### updateDb

```
function updateDb(entry, value, session, table):
  ASSERT: threadIsMain() or APPLY thread
  affected = SQL "UPDATE {table}
    SET state = value WHERE statename = entry"
  if affected != 1
     and getFromDb(entry, session, table) is empty:
    SQL "INSERT INTO {table}
         (statename, state) VALUES (entry, value)"
    GUARD affected != 1
      → error "Could not insert data in SQL"
```

### getFromDb

```
function getFromDb(entry, session, table):
  ASSERT: threadIsMain() or APPLY thread
  res = SQL "SELECT state FROM {table}
             WHERE statename = entry"
  if no data: → ""
  → res
```

### getTxSetsForAllSlots

```
function getTxSetsForAllSlots(table):
  ASSERT: threadIsMain()
  pattern = mapping[kTxSet] + "%"
  rows = SQL "SELECT statename, state
    FROM {table} WHERE statename LIKE pattern"
  for each (key, val) in rows:
    hash = hexToBin(key substring after prefix)
    result[hash] = val
  → result
```

### getTxSetHashesForAllSlots

```
function getTxSetHashesForAllSlots():
  ASSERT: threadIsMain()
  pattern = mapping[kTxSet] + "%"
  rows = SQL "SELECT statename FROM slotstate
    WHERE statename LIKE pattern"
  for each val in rows:
    result.insert(hexToBin(val substring))
  → result
```

### deleteTxSets

```
function deleteTxSets(hashesToDelete, table):
  ASSERT: threadIsMain()
  begin SQL transaction
    for each hash in hashesToDelete:
      name = getStoreStateNameForTxSet(hash)
      SQL "DELETE FROM {table}
           WHERE statename = name"
  commit
```

### migrateToSlotStateTable

```
function migrateToSlotStateTable():
  ASSERT: threadIsMain()
  create slotstate table

  "Migrate all the tx sets"
  txSets = getTxSetsForAllSlots(kLCLTableName)
  for each (hash, data) in txSets:
    updateDb(hash_name, data, kSlotTableName)
  deleteTxSets(keys, kLCLTableName)

  "Migrate all SCP slot data"
  scpStates = getSCPStateAllSlots(kLCLTableName)
  for each (i, state) in scpStates:
    setSCPStateForSlot(i, state)
    SQL delete from storestate

  "Migrate upgrade data"
  upgradeName = getStoreStateName(kLedgerUpgrades)
  upgrades = getFromDb(upgradeName, kLCLTableName)
  if upgrades not empty:
    updateDb(upgradeName, upgrades, kSlotTableName)
    SQL delete from storestate
```

### dropAll

```
function dropAll(db):
  ASSERT: threadIsMain()
  DROP TABLE IF EXISTS storestate
  CREATE storestate table
  DROP TABLE IF EXISTS slotstate
  CREATE slotstate table
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 400    | 162        |
| Functions     | 17     | 17         |
