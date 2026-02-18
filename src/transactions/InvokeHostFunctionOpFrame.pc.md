## Pseudocode: stellar-core/src/transactions/InvokeHostFunctionOpFrame.cpp

Handles Soroban smart contract invocation. Reads footprint entries, calls the Rust host,
records storage changes and events, and meters resource consumption against declared limits.

### Helper: getLedgerInfo

```
function getLedgerInfo(sorobanConfig, ledgerVersion,
                      ledgerSeq, baseReserve,
                      closeTime, networkID):
  info = {
    base_reserve       = baseReserve,
    protocol_version   = ledgerVersion,
    sequence_number    = ledgerSeq,
    timestamp          = closeTime,
    memory_limit       = sorobanConfig.txMemoryLimit,
    min_persistent_ttl = archivalSettings.minPersistentTTL,
    min_temp_ttl       = archivalSettings.minTemporaryTTL,
    max_entry_ttl      = archivalSettings.maxEntryTTL,
    cpu_cost_params    = sorobanConfig.cpuCostParams,
    mem_cost_params    = sorobanConfig.memCostParams,
    network_id         = networkID,
  }
  → info
```

### Helper: meterDiskReadResource

```
function meterDiskReadResource(lk, keySize, entrySize):
  metrics.noteDiskReadEntry(
    isContractCodeEntry(lk), keySize, entrySize)

  GUARD resources.diskReadBytes < metrics.ledgerReadByte
    → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED
    "operation byte-read resources exceeds amount
     specified"

  → true
```

### addReads

```
function addReads(footprintKeys, isReadOnly):
  ledgerSeq = getLedgerSeq()
  ledgerVersion = getLedgerVersion()
  restoredLiveUntilLedger =
    ledgerSeq + archivalSettings.minPersistentTTL - 1

  for each (i, lk) in footprintKeys:
    keySize = xdr_size(lk)
    entrySize = 0
    sorobanEntryLive = false

    if isSorobanEntry(lk):
      ttlKey = getTTLKey(lk)
      ttlEntryOp = getLedgerEntryOpt(ttlKey)

      if ttlEntryOp exists:
        if not isLive(ttlEntryOp, ledgerSeq):
          if not isTemporaryEntry(lk):
            "treat expired persistent entry as archived"
            entryOpt = getLedgerEntryOpt(lk)
            ASSERT: entryOpt exists
            if not handleArchivedEntry(
                lk, entryOpt, isReadOnly,
                restoredLiveUntilLedger,
                isHotArchiveEntry=false, i):
              → false
            continue
        else:
          sorobanEntryLive = true
          ttlEntry = ttlEntryOp.data.ttl()

      @version(≥PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION):
        "Starting from protocol 23, check hot archive"
        if isPersistentEntry(lk):
          if previouslyRestoredFromHotArchive(lk):
            continue

          ASSERT: hotArchive exists
          archiveEntry = hotArchive.load(lk)
          if archiveEntry exists:
            ASSERT: type == HOT_ARCHIVE_ARCHIVED
            if not handleArchivedEntry(
                lk, archiveEntry.archivedEntry(),
                isReadOnly,
                restoredLiveUntilLedger,
                isHotArchiveEntry=true, i):
              → false
            continue

    if not isSorobanEntry(lk) or sorobanEntryLive:
      entryOpt = getLedgerEntryOpt(lk)
      if entryOpt exists:
        leBuf = serialize(entryOpt)
        entrySize = leBuf.size
        ttlBuf = serialize(ttlEntry) or empty
        append leBuf to ledgerEntryCxxBufs
        append ttlBuf to ttlEntryCxxBufs
      else if isSorobanEntry(lk):
        ASSERT: no ttlEntry

    if not validateContractLedgerEntry(lk, entrySize,
        sorobanConfig, appConfig, parentTx,
        diagnosticEvents):
      → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED

    "Before p23 we always metered disk reads.
     As of p23 only for classic entries."
    @version(<PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION):
      if not meterDiskReadResource(lk, keySize,
                                   entrySize):
        → false
    @version(≥PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION):
      if not isSorobanEntry(lk):
        if not meterDiskReadResource(lk, keySize,
                                     entrySize):
          → false

    if isSorobanEntry(lk):
      metrics.readEntry += 1

  → true
```

**Calls**: [meterDiskReadResource](#helper-meterdiskreadresource), handleArchivedEntry (virtual), previouslyRestoredFromHotArchive (virtual), [validateContractLedgerEntry](TransactionUtils.pc.md#validateContractLedgerEntry)

### addFootprint

```
function addFootprint():
  if not addReads(resources.footprint.readOnly,
                  isReadOnly=true):
    → false
  if not addReads(resources.footprint.readWrite,
                  isReadOnly=false):
    → false
  → true
```

**Calls**: [addReads](#addreads)

### invokeHostFunction

```
function invokeHostFunction(out):
  authEntryCxxBufs = serialize each auth entry

  out.success = false
  basePrngSeedBuf = serialize(sorobanBasePrngSeed)

  out = rust_bridge::invoke_host_function(
    protocolVersion, enableDiagnosticEvents,
    resources.instructions, hostFunction,
    resources, autoRestoredRwEntryIndices,
    sourceAccountID, authEntryCxxBufs,
    ledgerInfo, ledgerEntryCxxBufs,
    ttlEntryCxxBufs, basePrngSeedBuf,
    rentFeeConfig, moduleCache)

  metrics.cpuInsn = out.cpu_insns
  metrics.memByte = out.mem_bytes
  metrics.invokeTimeNsecs = out.time_nsecs
  metrics.cpuInsnExclVm =
    out.cpu_insns_excluding_vm_instantiation
  metrics.invokeTimeNsecsExclVm =
    out.time_nsecs_excluding_vm_instantiation

  maybePopulateOutputDiagnosticEvents(
    appConfig, out, diagnosticEvents)

  if not out.success:
    if out.is_internal_error:
      "Host invocations should never throw"
      → error (internal error)
    if resources.instructions < out.cpu_insns:
      → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED
      "operation instructions exceeds amount specified"
    else if sorobanConfig.txMemoryLimit < out.mem_bytes:
      → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED
      "operation memory usage exceeds network config
       limit"
    else:
      → INVOKE_HOST_FUNCTION_TRAPPED
    → false

  → true
```

### recordStorageChanges

```
function recordStorageChanges(out):
  createdAndModifiedKeys = {}
  createdKeys = {}

  for each buf in out.modified_ledger_entries:
    le = deserialize(buf)
    lk = LedgerEntryKey(le)

    if not validateContractLedgerEntry(
        lk, buf.size, sorobanConfig, appConfig,
        parentTx, diagnosticEvents):
      → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED

    add lk to createdAndModifiedKeys
    keySize = xdr_size(lk)
    entrySize = buf.size

    "ttlEntry write fees come out of refundableFee,
     already accounted for by the host"
    if lk.type != TTL:
      metrics.noteWriteEntry(
        isContractCodeEntry(lk), keySize, entrySize)
      GUARD resources.writeBytes < metrics.ledgerWriteByte
        → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED
        "operation byte-write resources exceeds amount
         specified"

    if upsertLedgerEntry(lk, le) was a create:
      add lk to createdKeys

  "Check that each newly created soroban entry also
   creates a TTL entry"
  for each key in createdKeys:
    if isSorobanEntry(key):
      ASSERT: createdKeys contains getTTLKey(key)
    else:
      ASSERT: key.type == TTL

  "Erase every entry not returned. NB: entries that
   haven't been touched are passed through from host."
  for each lk in resources.footprint.readWrite:
    if lk not in createdAndModifiedKeys:
      if eraseLedgerEntryIfExists(lk):
        ASSERT: isSorobanEntry(lk)
        ttlLK = getTTLKey(lk)
        ASSERT: eraseLedgerEntryIfExists(ttlLK)

  → true
```

**Calls**: [validateContractLedgerEntry](TransactionUtils.pc.md#validateContractLedgerEntry)

### collectEvents

```
function collectEvents(out, success):
  for each buf in out.contract_events:
    metrics.emitEvent += 1
    eventSize = buf.size
    metrics.emitEventByte += eventSize
    metrics.maxEmitEventByte =
      max(metrics.maxEmitEventByte, eventSize)

    GUARD sorobanConfig.txMaxContractEventsSizeBytes
          < metrics.emitEventByte
      → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED
      "total events size exceeds network config maximum"

    evt = deserialize(buf)
    append evt to success.events

  metrics.emitEventByte += out.result_value.size
  GUARD sorobanConfig.txMaxContractEventsSizeBytes
        < metrics.emitEventByte
    → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED
    "return value pushes events size above network
     config maximum"

  → true
```

### consumeRefundableResources

```
function consumeRefundableResources(out):
  if not refundableFeeTracker
      .consumeRefundableSorobanResources(
        metrics.emitEventByte, out.rent_fee,
        ledgerVersion, sorobanConfig, appConfig,
        parentTx, diagnosticEvents):
    → INVOKE_HOST_FUNCTION_INSUFFICIENT_REFUNDABLE_FEE

  → true
```

### setEvents

```
function setEvents(success):
  if protocol23SACReconciliationEvents not empty:
    events = []
    for each rEvent in protocol23SACReconciliationEvents:
      ASSERT: rEvent.amount != 0
      if rEvent.amount > 0:
        append makeMintEvent(rEvent.asset,
          rEvent.mintOrBurnAddress, rEvent.amount)
      else:
        append makeBurnEvent(rEvent.asset,
          rEvent.mintOrBurnAddress, -rEvent.amount)
    append all success.events to events
    opMeta.eventManager.setEvents(events)
  else:
    opMeta.eventManager.setEvents(success.events)
```

### finalizeSuccess

```
function finalizeSuccess(out, success):
  success.returnValue = deserialize(out.result_value)
  set result → INVOKE_HOST_FUNCTION_SUCCESS
  set result.success = xdrSha256(success)

  "success.events is moved in setEvents, so don't
   use it after this call"
  setEvents(success)
  opMeta.setSorobanReturnValue(success.returnValue)
  metrics.success = true
```

**Calls**: [setEvents](#setevents)

### InvokeHostFunctionApplyHelper::doApply

```
function doApply():
  timeScope = metrics.getExecTimer()

  if not addFootprint():
    → false
  if not invokeHostFunction(out):
    → false
  if not recordStorageChanges(out):
    → false
  if not collectEvents(out, success):
    → false
  if not consumeRefundableResources(out):
    → false

  finalizeSuccess(out, success)
  → true
```

**Calls**: [addFootprint](#addfootprint), [invokeHostFunction](#invokehostfunction), [recordStorageChanges](#recordstoragechanges), [collectEvents](#collectevents), [consumeRefundableResources](#consumerefundableresources), [finalizeSuccess](#finalizesuccess)

### InvokeHostFunctionApplyHelper::apply

```
function apply():
  success = doApply()
  diagnosticEvents.debugLogEvents()
  maybePopulateMetricsInDiagnosticEvents(
    appConfig, diagnosticEvents)
  → success
```

**Calls**: [doApply](#invokehostfunctionapplyhelperdoapply)

### PreV23: handleArchivedEntry

```
function handleArchivedEntry(lk, le, isReadOnly,
    restoredLiveUntilLedger,
    isHotArchiveEntry, index):
  "Before p23, archived entries are never valid"
  if lk.type == CONTRACT_CODE:
    diagnosticError "trying to access an archived
      contract code entry"
  else if lk.type == CONTRACT_DATA:
    diagnosticError "trying to access an archived
      contract data entry"

  → INVOKE_HOST_FUNCTION_ENTRY_ARCHIVED, false
```

### ParallelApply: handleArchivedEntry

```
function handleArchivedEntry(lk, le, isReadOnly,
    restoredLiveUntilLedger,
    isHotArchiveEntry, index):
  "autorestore support started in p23"
  if not isReadOnly and
     checkIfReadWriteEntryIsMarkedForAutorestore(index):
    leBuf = serialize(le)
    entrySize = leBuf.size
    keySize = xdr_size(lk)

    if not validateContractLedgerEntry(
        lk, entrySize, ...):
      → INVOKE_HOST_FUNCTION_RESOURCE_LIMIT_EXCEEDED

    "Charge for restoration reads. CAP-0066:
     restored state subject to same fees whether
     archived-non-evicted or evicted."
    if not meterDiskReadResource(lk, keySize,
                                 entrySize):
      → false

    ttlKey = getTTLKey(lk)
    if isHotArchiveEntry:
      MUTATE opState upsert entry(lk, le)
      ttlEntry = getTTLEntryForTTLKey(
        ttlKey, restoredLiveUntilLedger)
      MUTATE opState upsert entry(ttlKey, ttlEntry)
      opState.addHotArchiveRestore(
        lk, le, ttlKey, ttlEntry)
    else:
      "Entry exists in live BucketList"
      ttlLeOpt = opState.getLiveEntryOpt(ttlKey)
      ASSERT: ttlLeOpt exists
      ttlEntry = ttlLeOpt
      MUTATE ttlEntry liveUntilLedgerSeq =
        restoredLiveUntilLedger
      MUTATE opState upsert entry(ttlKey, ttlEntry)
      opState.addLiveBucketlistRestore(
        lk, le, ttlKey, ttlEntry)

    append leBuf to ledgerEntryCxxBufs
    append serialize(ttlEntry.ttl) to ttlEntryCxxBufs
    append index to autoRestoredRwEntryIndices

    if isHotArchiveEntry and
       p23CorruptionDataVerifier exists:
      verify restoration of corrupted entry

    if isHotArchiveEntry and
       p23CorruptionEventReconciler exists:
      ev = getSACReconciliationEventAndTrackDiff(
        lk, le, ledgerSeq, ledgerVersion)
      if ev: append to protocol23SACReconciliationEvents

    → true

  "Not marked for autorestore — fail as archived"
  if lk.type == CONTRACT_CODE:
    diagnosticError "archived contract code entry"
  else if lk.type == CONTRACT_DATA:
    diagnosticError "archived contract data entry"

  → INVOKE_HOST_FUNCTION_ENTRY_ARCHIVED, false
```

**Calls**: [meterDiskReadResource](#helper-meterdiskreadresource), [validateContractLedgerEntry](TransactionUtils.pc.md#validateContractLedgerEntry)

### ParallelApply: constructor

```
function ParallelApplyHelper(app, threadState,
    ledgerInfo, ...):
  base constructor with threadState.sorobanConfig,
    threadState.hotArchiveSnapshot,
    threadState.moduleCache

  resourceExt = opFrame.getResourcesExt()
  rwFootprint = resources.footprint.readWrite

  if resourceExt.v != 1:
    "No keys marked for autorestore"
    return

  archivedEntries =
    resourceExt.resourceExt.archivedSorobanEntries
  if archivedEntries not empty:
    autorestoredEntries = bitmap(rwFootprint.size,
                                 default=false)
    for each index in archivedEntries:
      autorestoredEntries[index] = true
```

### ParallelApply: takeResults

```
function takeResults(applySucceeded):
  if applySucceeded:
    → opState.takeSuccess()
  else:
    → opState.takeFailure()
```

### isOpSupported

```
function isOpSupported(header):
  → protocolVersionStartsFrom(
      header.ledgerVersion, SOROBAN_PROTOCOL_VERSION)
```

### doApplyForSoroban

```
function doApplyForSoroban(app, ltx, sorobanConfig,
    sorobanBasePrngSeed, res,
    refundableFeeTracker, opMeta):
  ASSERT: refundableFeeTracker exists
  ASSERT: @version(<PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION)

  moduleCache = app.getModuleCache()
  helper = PreV23ApplyHelper(
    app, ltx, sorobanBasePrngSeed, res,
    refundableFeeTracker, opMeta, this,
    sorobanConfig, moduleCache)
  → helper.apply()
```

**Calls**: [InvokeHostFunctionApplyHelper::apply](#invokehostfunctionapplyhelper-apply)

### doParallelApply

```
function doParallelApply(app, threadState, appConfig,
    txPrngSeed, ledgerInfo, sorobanMetrics,
    res, refundableFeeTracker, opMeta):
  ASSERT: @version(≥PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION)
  ASSERT: refundableFeeTracker exists

  helper = ParallelApplyHelper(
    app, threadState, ledgerInfo, txPrngSeed,
    res, refundableFeeTracker, opMeta, this)

  success = helper.apply()
  → helper.takeResults(success)
```

**Calls**: [InvokeHostFunctionApplyHelper::apply](#invokehostfunctionapplyhelper-apply), [takeResults](#parallelapply-takeresults)

### doCheckValidForSoroban

```
function doCheckValidForSoroban(networkConfig,
    appConfig, ledgerVersion, res,
    diagnosticEvents):
  hostFn = invokeHostFunction.hostFunction

  "check wasm size if uploading contract"
  if hostFn.type == HOST_FUNCTION_TYPE_UPLOAD_CONTRACT_WASM
     and hostFn.wasm.size > networkConfig.maxContractSizeBytes:
    diagnosticError "uploaded Wasm size exceeds
      network config maximum contract size"
    → false

  if hostFn.type == HOST_FUNCTION_TYPE_CREATE_CONTRACT:
    preimage = hostFn.createContract.contractIDPreimage
    if preimage.type == CONTRACT_ID_PREIMAGE_FROM_ASSET
       and not isAssetValid(preimage.fromAsset,
                            ledgerVersion):
      diagnosticError "invalid asset to create
        contract from"
      → false

  → true
```

### doCheckValid

```
function doCheckValid(ledgerVersion, res):
  "InvokeHostFunctionOpFrame::doCheckValid needs
   Config"
  → error (must use doCheckValidForSoroban)
```

### isSoroban

```
function isSoroban():
  → true
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1280  | ~340       |
| Functions     | 22     | 22         |
