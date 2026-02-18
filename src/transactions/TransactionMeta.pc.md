## Pseudocode: stellar-core/src/transactions/TransactionMeta.cpp

Builds transaction metadata (versions 2, 3, 4) including
operation-level ledger entry changes, Soroban contract events,
diagnostic events, and restoration meta reclassification.

### Helper: processOpLedgerEntryChanges

"Some operation meta needs to be modified for downstream
 systems. Restoration is logically a new entry creation
 from the perspective of ltx, but this change type is
 reclassified to LEDGER_ENTRY_RESTORED for easier
 consumption downstream."

```
changes = copy of initialChanges

needToProcess =
  (opType == RESTORE_FOOTPRINT
   OR opType == INVOKE_HOST_FUNCTION)
  AND (@version(≥ AUTO_RESTORE_PROTOCOL_VERSION)
       OR cfg.BACKFILL_RESTORE_META)
GUARD not needToProcess → changes

stateChangesToAdd = empty ordered set
stateChangesToConvert = empty set
stateChangesToRemove = empty set

--- Phase 1: classify each existing change ---

for each change in changes:
  if change.type == CREATED:
    if type is TTL or persistent entry:
      ASSERT: key NOT in liveRestores
      if key in hotArchiveRestores:
        if newValue.data == hotRestore.data:
          "Entry only restored, not modified"
          reclassify CREATED → RESTORED
        else:
          "Entry restored then modified"
          reclassify CREATED → UPDATED
          stateChangesToAdd.insert(key)

  else if change.type == UPDATED:
    if type is TTL or persistent entry:
      ASSERT: key NOT in hotArchiveRestores
      if key in liveRestores:
        if newValue.data == liveRestore.data:
          "Restored but not modified"
          reclassify UPDATED → RESTORED
          stateChangesToRemove.insert(key)
        else:
          "Restored then modified"
          stateChangesToConvert.insert(key)

  else if change.type == REMOVED:
    if type is TTL or persistent entry:
      if key in liveRestores:
        "Restored then deleted"
        stateChangesToConvert.insert(key)

--- Phase 2: remove and convert STATE changes ---

for each change in changes (iterate with erase):
  if change.type == STATE:
    key = LedgerEntryKey(change.state)
    if key in stateChangesToRemove:
      ASSERT: key NOT in convert or add sets
      erase this change, continue
    if key in stateChangesToConvert:
      ASSERT: key NOT in add set
      reclassify STATE → RESTORED
      "For consistency, restores
       lastModifiedLedgerSeq = current ledger"
      MUTATE restored.lastModifiedLedgerSeq
             = ledgerSeq

--- Phase 3: insert RESTORE for hot archive ---

restoreChangesToInsert = {}
for each key in stateChangesToAdd:
  le = hotArchiveRestores.at(key)
  build RESTORED change from le
  MUTATE restored.lastModifiedLedgerSeq
         = ledgerSeq
  restoreChangesToInsert[key] = change

if opType == RESTORE_FOOTPRINT:
  "RestoreOp from live BucketList: only TTL
   modified, manually insert RESTORED meta
   for Code/Data entry"
  for each (key, entry) in liveRestores:
    if key.type == TTL: continue
    ASSERT: isPersistentEntry(key)
    build RESTORED change from entry
    restoreChangesToInsert[key] = change
  ASSERT: stateChangesToAdd is empty
  ASSERT: stateChangesToConvert is empty

GUARD restoreChangesToInsert is empty → changes

--- Phase 4: build result with proper ordering ---

"Ensure RESTORE changes come before
 UPDATED/REMOVED for same key"

result = []
for each change in changes:
  if change.type == UPDATED:
    insert any pending RESTORE for that key
  else if change.type == REMOVED:
    insert any pending RESTORE for that key
  result.push(change)

"If we didn't see UPDATED or REMOVED, the key
 only got restored — append remaining"
for each remaining in restoreChangesToInsert:
  result.push(change)

→ result
```

### OperationMetaBuilder (constructor, OperationMeta variant)

```
store config, metaEnabled, protocolVersion, op
create OpEventManager
create DiagnosticEventManager reference
store meta reference (OperationMeta)
```

### OperationMetaBuilder (constructor, OperationMetaV2 variant)

```
same as above but stores OperationMetaV2 reference
```

### OperationMetaBuilder::setLedgerChanges

"This is in the non-parallel apply path and should
 only be called on Soroban TXs before p23."

```
GUARD not enabled → return

if opType is Soroban:
  ASSERT: @version(<23)

"getRestoredHotArchiveKeys returns all entries
 restored this ledger, not just by this op.
 We create an op-specific subset."
opRestoredLiveBucketListKeys = {}
if opType == RESTORE_FOOTPRINT:
  for each (key, entry) in allRestoredLiveBLKeys:
    if isSorobanEntry(key):
      ttlKey = getTTLKey(key)
      if ttlKey in opModifiedTTLKeys:
        opRestoredLiveBucketListKeys[key] = entry
        opRestoredLiveBucketListKeys[ttlKey] =
          allRestoredLiveBLKeys.at(ttlKey)

meta.changes = processOpLedgerEntryChanges(
  config, op, opLtx.getChanges(),
  hotArchiveRestores={},
  opRestoredLiveBucketListKeys,
  protocolVersion, ledgerSeq)
```

**Calls**: [processOpLedgerEntryChanges](#processOpLedgerEntryChanges)

### OperationMetaBuilder::setLedgerChangesFromSuccessfulOp

```
GUARD not enabled → return

hotArchiveRestores = res.restoredEntries.hotArchive
liveRestores = res.restoredEntries.liveBucketList

changes = []
for each (key, entry) in res.modifiedEntryMap:
  prevLe = threadState.getLiveEntryOpt(key)
  if prevLe:
    push STATE(prevLe)
    if entry:
      push UPDATED(entry)
    else:
      push REMOVED(key)
  else:
    if not entry:
      "entry restored then deleted"
      ASSERT: key in hotArchiveRestores
      push CREATED(hotArchiveValue, ledgerSeq)
      push REMOVED(key)
    else:
      push CREATED(entry)

meta.changes = processOpLedgerEntryChanges(
  config, op, changes,
  hotArchiveRestores, liveRestores,
  protocolVersion, ledgerSeq)
```

**Calls**: [processOpLedgerEntryChanges](#processOpLedgerEntryChanges), [getLiveEntryOpt](ParallelApplyUtils.pc.md#getLiveEntryOpt)

### OperationMetaBuilder::setSorobanReturnValue

```
GUARD not enabled → return
ASSERT: no return value set yet
store returnValue
```

### OperationMetaBuilder::maybeFinalizeOpEvents

```
if meta is OperationMetaV2:
  meta.events = eventManager.finalize()
  → true
→ false
```

NOTE: Only OperationMetaV2 (v4) stores events at
op level. OperationMeta (v2/v3) stores them at tx level.

---

### TransactionMetaWrapper (constructor)

"The TransactionMeta v() switch can be in 5 positions.
 We do not support 0 or 1 at all."

```
@version(≥23) OR BACKFILL_STELLAR_ASSET_EVENTS:
  version = 4
@version(≥ SOROBAN_PROTOCOL_VERSION) AND version(<23):
  version = 3
@version(< SOROBAN_PROTOCOL_VERSION):
  version = 2

set transactionMeta.v(version)
```

### TransactionMetaWrapper::getChangesBefore

```
switch meta.v():
  case 2: → meta.v2.txChangesBefore
  case 3: → meta.v3.txChangesBefore
  case 4: → meta.v4.txChangesBefore
  default: ASSERT: false
```

### TransactionMetaWrapper::setOperationMetas (OperationMeta)

```
switch meta.v():
  case 2: meta.v2.operations = opMetas
  case 3: meta.v3.operations = opMetas
  default: ASSERT: false
```

### TransactionMetaWrapper::setOperationMetas (OperationMetaV2)

```
switch meta.v():
  case 4: meta.v4.operations = opMetas
  default: ASSERT: false
```

### TransactionMetaWrapper::getChangesAfter

```
switch meta.v():
  case 2: → meta.v2.txChangesAfter
  case 3: → meta.v3.txChangesAfter
  case 4: → meta.v4.txChangesAfter
  default: ASSERT: false
```

### TransactionMetaWrapper::getSorobanMetaExt

```
switch meta.v():
  case 3: → meta.v3.sorobanMeta.activate().ext
  case 4: → meta.v4.sorobanMeta.activate().ext
  case 2:
  default: ASSERT: false
```

### TransactionMetaWrapper::setDiagnosticEvents

```
switch meta.v():
  case 3: meta.v3.sorobanMeta.diagnosticEvents
          = events
  case 4: meta.v4.diagnosticEvents = events
  case 2:
  default: ASSERT: false
```

### TransactionMetaWrapper::maybeSetContractEventsAtTxLevel

```
switch meta.v():
  case 2: do nothing (no events before v3)
  case 3: meta.v3.sorobanMeta.events = events
  case 4: do nothing (v4 events live in op meta)
  default: ASSERT: false
```

### TransactionMetaWrapper::maybeActivateSorobanMeta

```
switch meta.v():
  case 3:
    "v3 always has Soroban meta activated,
     even in case of failure"
    activate sorobanMeta
  case 4:
    "From v4 we omit meta for failed txs"
    if success:
      activate sorobanMeta
  case 2:
  default: ASSERT: false
```

### TransactionMetaWrapper::setReturnValue

```
switch meta.v():
  case 3: meta.v3.sorobanMeta.returnValue
          = returnValue
  case 4: meta.v4.sorobanMeta.returnValue
          .activate() = returnValue
  case 2:
  default: ASSERT: false
```

### TransactionMetaWrapper::setTransactionEvents

```
switch meta.v():
  case 4: meta.v4.events = events
  case 2:
  case 3:
  default: ASSERT: false
```

---

### TransactionMetaBuilder (constructor)

```
create TransactionMetaWrapper(protocolVersion, config)
create TxEventManager
create DiagnosticEventManager

switch meta.v():
  case 2 or 3:
    create OperationMeta[] sized to numOperations
    for each op:
      create OperationMetaBuilder(OperationMeta)
  case 4:
    create OperationMetaV2[] sized to numOperations
    for each op:
      create OperationMetaBuilder(OperationMetaV2)
  default: ASSERT: false
```

### TransactionMetaBuilder::pushTxChangesBefore

```
maybePushChanges(changesBeforeLtx,
  meta.getChangesBefore())
```

**Calls**: [maybePushChanges](#maybePushChanges)

### TransactionMetaBuilder::pushTxChangesAfter

```
maybePushChanges(changesAfterLtx,
  meta.getChangesAfter())
```

**Calls**: [maybePushChanges](#maybePushChanges)

### TransactionMetaBuilder::setNonRefundableResourceFee

```
if enabled AND sorobanMetaExtEnabled:
  ASSERT: not finalized
  metaExt.v(1)
  sorobanMeta.totalNonRefundableResourceFeeCharged
    = fee
```

### TransactionMetaBuilder::maybeSetRefundableFeeMeta

```
if enabled AND refundableFeeTracker
   AND sorobanMetaExtEnabled:
  ASSERT: not finalized
  metaExt.v(1)
  sorobanMeta.rentFeeCharged
    = tracker.consumedRentFee
  sorobanMeta.totalRefundableResourceFeeCharged
    = tracker.consumedRefundableFee
```

### TransactionMetaBuilder::finalize

```
ASSERT: enabled
ASSERT: not finalized
finalized = true

if isSoroban:
  meta.maybeActivateSorobanMeta(success)

if success:
  if isSoroban:
    "Currently only 1 op per Soroban tx"
    ASSERT: operationMetaBuilders.size == 1
    opMetaBuilder = operationMetaBuilders[0]

    if opMetaBuilder has sorobanReturnValue:
      meta.setReturnValue(returnValue)

    "Events have to be finalized either at
     operation level or transaction level"
    if not opMetaBuilder.maybeFinalizeOpEvents():
      meta.maybeSetContractEventsAtTxLevel(
        opMetaBuilder.eventManager.finalize())
  else:
    "For classic txs, finalize events at op level"
    for each opMetaBuilder:
      opMetaBuilder.maybeFinalizeOpEvents()

  meta.setOperationMetas(move(operationMetas))

"Write tx-level events (even for failed txs,
 as fees are charged)"
if txEventManager.isEnabled:
  meta.setTransactionEvents(
    txEventManager.finalize())

"Write diagnostic events (even for failed txs)"
if diagnosticEventManager.isEnabled:
  meta.setDiagnosticEvents(
    diagnosticEventManager.finalize())

→ move(transactionMeta)
```

**Calls**: [maybeActivateSorobanMeta](#maybeActivateSorobanMeta), [maybeFinalizeOpEvents](#maybeFinalizeOpEvents), [maybeSetContractEventsAtTxLevel](#maybeSetContractEventsAtTxLevel), [setOperationMetas](#setOperationMetas), [setTransactionEvents](#setTransactionEvents), [setDiagnosticEvents](#setDiagnosticEvents)

### TransactionMetaBuilder::maybePushChanges

```
if enabled:
  ASSERT: not finalized
  append ltx.getChanges() to destChanges
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 420    | 280        |
| Functions     | 24     | 24         |

NOTE: Test-only code (`TransactionMetaFrame` class,
~190 lines under `BUILD_TESTS`) is omitted.
