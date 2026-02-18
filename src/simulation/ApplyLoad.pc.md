## Pseudocode: stellar-core/src/simulation/ApplyLoad.cpp

Load testing framework for Soroban and classic transaction
apply benchmarking. Supports two modes: LIMIT_BASED
(resource-constrained ledger filling) and MAX_SAC_TPS
(binary search for maximum SAC payment throughput).
Sets up accounts, contracts (upgrade, load, XLM SAC,
batch transfer), and a synthetic BucketList, then
generates and applies transactions measuring utilization.

### Helper: getUpgradeConfig

```
getUpgradeConfig(cfg):
  upgradeConfig = SorobanUpgradeConfig {
    maxContractSizeBytes = 65536,
    maxContractDataKeySizeBytes = 250,
    maxContractDataEntrySizeBytes = 65536,
    txMemoryLimit = 41943040,
    liveSorobanStateSizeWindowSampleSize = 30,
    evictionScanSize = 100000,
    startingEvictionScanLevel = 7,
  }

  "Map all resource limits from config"
  upgradeConfig.ledgerMaxInstructions =
    cfg.APPLY_LOAD_LEDGER_MAX_INSTRUCTIONS
  upgradeConfig.txMaxInstructions =
    cfg.APPLY_LOAD_TX_MAX_INSTRUCTIONS
  upgradeConfig.ledgerMaxDiskReadEntries =
    cfg.APPLY_LOAD_LEDGER_MAX_DISK_READ_LEDGER_ENTRIES
  upgradeConfig.ledgerMaxDiskReadBytes =
    cfg.APPLY_LOAD_LEDGER_MAX_DISK_READ_BYTES
  upgradeConfig.ledgerMaxWriteLedgerEntries =
    cfg.APPLY_LOAD_LEDGER_MAX_WRITE_LEDGER_ENTRIES
  upgradeConfig.ledgerMaxWriteBytes =
    cfg.APPLY_LOAD_LEDGER_MAX_WRITE_BYTES
  upgradeConfig.ledgerMaxTxCount =
    cfg.APPLY_LOAD_MAX_SOROBAN_TX_COUNT
  upgradeConfig.txMaxDiskReadEntries =
    cfg.APPLY_LOAD_TX_MAX_DISK_READ_LEDGER_ENTRIES
  upgradeConfig.txMaxFootprintEntries =
    cfg.APPLY_LOAD_TX_MAX_FOOTPRINT_SIZE
  upgradeConfig.txMaxDiskReadBytes =
    cfg.APPLY_LOAD_TX_MAX_DISK_READ_BYTES
  upgradeConfig.txMaxWriteLedgerEntries =
    cfg.APPLY_LOAD_TX_MAX_WRITE_LEDGER_ENTRIES
  upgradeConfig.txMaxWriteBytes =
    cfg.APPLY_LOAD_TX_MAX_WRITE_BYTES
  upgradeConfig.txMaxContractEventsSizeBytes =
    cfg.APPLY_LOAD_MAX_CONTRACT_EVENT_SIZE_BYTES
  upgradeConfig.ledgerMaxTransactionsSizeBytes =
    cfg.APPLY_LOAD_MAX_LEDGER_TX_SIZE_BYTES
  upgradeConfig.txMaxSizeBytes =
    cfg.APPLY_LOAD_MAX_TX_SIZE_BYTES
  upgradeConfig.ledgerMaxDependentTxClusters =
    cfg.APPLY_LOAD_LEDGER_MAX_DEPENDENT_TX_CLUSTERS

  "Increase TTL and reduce rent rate to avoid
   state archival and high rent fees"
  upgradeConfig.minPersistentTTL = 1_000_000_000
  upgradeConfig.minTemporaryTTL = 1_000_000_000
  upgradeConfig.maxEntryTTL = 1_000_000_001
  upgradeConfig.persistentRentRateDenominator =
    1_000_000_000_000
  upgradeConfig.tempRentRateDenominator =
    1_000_000_000_000

  "Assert all config-derived values are set"
  ASSERT: all resource limits > 0

  → upgradeConfig
```

### Helper: getUpgradeConfigForMaxTPS

```
getUpgradeConfigForMaxTPS(cfg, instructionsPerCluster,
                          totalTxs):
  upgradeConfig = SorobanUpgradeConfig {}
  upgradeConfig.ledgerMaxDependentTxClusters =
    cfg.APPLY_LOAD_LEDGER_MAX_DEPENDENT_TX_CLUSTERS

  "Set high limits to avoid resource constraints"
  CONST LEDGER_MAX_LIMIT = UINT32_MAX / 2
  CONST TX_MAX_LIMIT = UINT32_MAX / 4

  "Set all disk/write/size limits to max"
  upgradeConfig.ledgerMaxDiskReadEntries = LEDGER_MAX_LIMIT
  upgradeConfig.ledgerMaxDiskReadBytes = LEDGER_MAX_LIMIT
  upgradeConfig.ledgerMaxWriteLedgerEntries = LEDGER_MAX_LIMIT
  upgradeConfig.ledgerMaxWriteBytes = LEDGER_MAX_LIMIT
  upgradeConfig.txMaxDiskReadEntries = TX_MAX_LIMIT
  upgradeConfig.txMaxFootprintEntries = TX_MAX_LIMIT
  upgradeConfig.txMaxDiskReadBytes = TX_MAX_LIMIT
  upgradeConfig.txMaxWriteLedgerEntries = TX_MAX_LIMIT
  upgradeConfig.txMaxWriteBytes = TX_MAX_LIMIT
  upgradeConfig.ledgerMaxTransactionsSizeBytes = LEDGER_MAX_LIMIT
  upgradeConfig.txMaxSizeBytes = TX_MAX_LIMIT
  upgradeConfig.txMaxContractEventsSizeBytes = TX_MAX_LIMIT

  "Same TTL/rent settings as getUpgradeConfig"
  upgradeConfig.minPersistentTTL = 1_000_000_000
  ...

  "Set instruction limits just high enough for full
   ledger to ensure all clusters are filled"
  upgradeConfig.ledgerMaxInstructions =
    instructionsPerCluster
  upgradeConfig.ledgerMaxTxCount = totalTxs
  upgradeConfig.txMaxInstructions =
    instructionsPerCluster

  ASSERT: ledgerMaxInstructions > 0
  ASSERT: txMaxInstructions > 0
  GUARD ledgerMaxInstructions < txMaxInstructions
    → error "TPS too low, cannot achieve parallelism"

  → upgradeConfig
```

### calculateInstructionsPerTx

```
calculateInstructionsPerTx():
  batchSize = cfg.APPLY_LOAD_BATCH_SAC_COUNT
  if batchSize > 1:
    "each transfer in batch costs same as SAC"
    → batchSize * BATCH_TRANSFER_TX_INSTRUCTIONS
  → SAC_TX_INSTRUCTIONS
```

### upgradeSettingsForMaxTPS

```
upgradeSettingsForMaxTPS(txsToGenerate):
  "Calculate instructions needed so each cluster is full
   for maximum parallelism"
  instructionsPerTx = calculateInstructionsPerTx()
  totalInstructions = txsToGenerate * instructionsPerTx
  instructionsPerCluster = totalInstructions
    / cfg.APPLY_LOAD_LEDGER_MAX_DEPENDENT_TX_CLUSTERS

  "Ensure all transactions can fit"
  instructionsPerCluster += instructionsPerTx - 1

  upgradeConfig = getUpgradeConfigForMaxTPS(
    cfg, instructionsPerCluster, txsToGenerate)
  applyConfigUpgrade(upgradeConfig)
```

**Calls**: `getUpgradeConfigForMaxTPS`, `applyConfigUpgrade`

### getKeyForArchivedEntry

"Given an index, returns the LedgerKey for an archived
entry pre-populated in the Hot Archive."

```
getKeyForArchivedEntry(index):
  CONST hotArchiveContractID =
    SCAddress(CONTRACT, sha256("archived-entry"))

  lk = LedgerKey(CONTRACT_DATA)
  lk.contract = hotArchiveContractID
  lk.key = SCV_U64(index)
  lk.durability = PERSISTENT
  → lk
```

### calculateRequiredHotArchiveEntries

```
calculateRequiredHotArchiveEntries(cfg):
  GUARD cfg.APPLY_LOAD_NUM_DISK_READ_ENTRIES
        is empty                             → 0

  ASSERT: APPLY_LOAD_NUM_DISK_READ_ENTRIES.size ==
    APPLY_LOAD_NUM_DISK_READ_ENTRIES_DISTRIBUTION.size

  "Calculate mean disk reads per transaction"
  totalWeight = sum(
    cfg.APPLY_LOAD_NUM_DISK_READ_ENTRIES_DISTRIBUTION)
  meanDiskReadsPerTx = 0
  for i in 0..NUM_DISK_READ_ENTRIES.size:
    meanDiskReadsPerTx +=
      NUM_DISK_READ_ENTRIES[i]
      * (DISTRIBUTION[i] / totalWeight)

  totalExpectedRestores =
    meanDiskReadsPerTx
    * cfg.APPLY_LOAD_MAX_SOROBAN_TX_COUNT
    * cfg.APPLY_LOAD_NUM_LEDGERS
  "scale by queue size since we need valid mempool txs"
  totalExpectedRestores *=
    cfg.SOROBAN_TRANSACTION_QUEUE_SIZE_MULTIPLIER

  "Add generous buffer"
  → totalExpectedRestores * 1.5
```

### Constructor

```
ApplyLoad(app, mode):
  mApp = app
  mRoot = app.getRoot()
  mTotalHotArchiveEntries =
    calculateRequiredHotArchiveEntries(app.config)

  "Initialize utilization histograms"
  mTxCountUtilization = histogram("tx-count")
  mInstructionUtilization = histogram("instructions")
  mTxSizeUtilization = histogram("tx-size")
  mDiskReadByteUtilization = histogram("disk-read-byte")
  mWriteByteUtilization = histogram("write-byte")
  mDiskReadEntryUtilization = histogram("disk-read-entry")
  mWriteEntryUtilization = histogram("write-entry")

  mMode = mode
  mTxGenerator = TxGenerator(app, mTotalHotArchiveEntries)

  switch mode:
    LIMIT_BASED:
      mNumAccounts =
        cfg.APPLY_LOAD_MAX_SOROBAN_TX_COUNT
          * cfg.SOROBAN_TRANSACTION_QUEUE_SIZE_MULTIPLIER
        + cfg.APPLY_LOAD_CLASSIC_TXS_PER_LEDGER
          * cfg.TRANSACTION_QUEUE_SIZE_MULTIPLIER
        + 2
    MAX_SAC_TPS:
      mNumAccounts =
        cfg.APPLY_LOAD_MAX_SAC_TPS_MAX_TPS
        * (cfg.TARGET_CLOSE_TIME_MS / 1000)
        * cfg.SOROBAN_TRANSACTION_QUEUE_SIZE_MULTIPLIER

  setup()
```

**Calls**: `setup`

### setup

```
setup():
  ASSERT: mTxGenerator.loadAccount(mRoot) succeeds

  if lastClosedLedger.maxTxSetSize
     < cfg.APPLY_LOAD_CLASSIC_TXS_PER_LEDGER:
    upgrade maxTxSetSize via LedgerUpgrade
    closeLedger({}, upgrade)

  setupAccounts()
  setupUpgradeContract()

  if mMode == MAX_SAC_TPS:
    "placeholder upgrade, will re-upgrade before runs"
    upgradeSettingsForMaxTPS(100000)
  else:
    upgradeSettings()

  setupLoadContract()
  setupXLMContract()

  if mMode == MAX_SAC_TPS
     AND cfg.APPLY_LOAD_BATCH_SAC_COUNT > 1:
    setupBatchTransferContracts()

  if mMode == LIMIT_BASED:
    setupBucketList()
```

**Calls**: `setupAccounts`, `setupUpgradeContract`, `upgradeSettings`, `setupLoadContract`, `setupXLMContract`, `setupBatchTransferContracts`, `setupBucketList`

### closeLedger

```
closeLedger(txs, upgrades,
            recordSorobanUtilization=false):
  txSet = makeTxSetFromTransactions(txs, app, 0, 0)

  if recordSorobanUtilization:
    ASSERT: mMode == LIMIT_BASED
    ledgerResources = lm.maxLedgerResources(true)
    txSetResources = txSet.sorobanPhase
      .getTotalResources(ledgerVersion)

    "Record utilization as percentage * 1000"
    for each resource type (operations, instructions,
        tx_byte_size, disk_read_bytes, write_bytes,
        read_ledger_entries, write_ledger_entries):
      utilization = txSetResources[type]
        / ledgerResources[type] * 100000
      corresponding_histogram.Update(utilization)

  sv = herder.makeStellarValue(
    txSet.contentsHash, 1, upgrades, cfg.NODE_SEED)
  closeLedger(app, txs, strictOrder=false, upgrades)
```

**Calls**: `makeTxSetFromTransactions`, `txtest::closeLedger`

### setupAccounts

```
setupAccounts():
  "fund new accounts with lower balance"
  creationOps = mTxGenerator.createAccounts(
    0, mNumAccounts,
    lm.lastClosedLedgerNum + 1,
    initialAccounts=false)

  for each batch of MAX_OPS_PER_TX ops in creationOps:
    tx = mTxGenerator.createTransactionFramePtr(
      mRoot, batchOps, nullopt)
    closeLedger([tx])
```

**Calls**: `TxGenerator::createAccounts`, `TxGenerator::createTransactionFramePtr`

### setupUpgradeContract

```
setupUpgradeContract():
  wasm = rust_bridge::get_write_bytes()

  mUpgradeCodeKey = LedgerKey(CONTRACT_CODE,
    hash=sha256(wasmBytes))

  uploadResources = {
    instructions: 2_000_000,
    diskReadBytes: 0,
    writeBytes: wasmBytes.size + 500
  }
  uploadTx = mTxGenerator.createUploadWasmTransaction(
    lcl+1, 0, wasmBytes, mUpgradeCodeKey,
    nullopt, uploadResources)
  closeLedger([uploadTx])

  salt = sha256("upgrade contract salt preimage")
  createTx = mTxGenerator.createContractTransaction(
    lcl+1, 0, mUpgradeCodeKey,
    wasmBytes.size + 160, salt, nullopt)
  closeLedger([createTx])

  mUpgradeInstanceKey =
    createTx.sorobanResources.footprint
      .readWrite.last()

  ASSERT: applySorobanSuccess.count == 2
```

**Calls**: `TxGenerator::createUploadWasmTransaction`, `TxGenerator::createContractTransaction`

### applyConfigUpgrade

"To upgrade settings, modify upgradeConfig
and call this function"

```
applyConfigUpgrade(upgradeConfig):
  currSuccess = mTxGenerator.applySorobanSuccess.count

  upgradeBytes = mTxGenerator
    .getConfigUpgradeSetFromLoadConfig(upgradeConfig)

  resources = {
    instructions: 1_250_000,
    diskReadBytes: 0, writeBytes: 3100
  }
  invokeTx = mTxGenerator
    .invokeSorobanCreateUpgradeTransaction(
      lcl+1, 0, upgradeBytes, mUpgradeCodeKey,
      mUpgradeInstanceKey, nullopt, resources)

  upgradeSetKey = mTxGenerator.getConfigUpgradeSetKey(
    upgradeConfig,
    mUpgradeInstanceKey.contractData.contract.contractId)

  upgrade = LedgerUpgrade(LEDGER_UPGRADE_CONFIG,
    newConfig=upgradeSetKey)
  closeLedger([invokeTx], [upgrade])

  ASSERT: applySorobanSuccess.count
          - currSuccess == 1
```

**Calls**: `TxGenerator::invokeSorobanCreateUpgradeTransaction`, `TxGenerator::getConfigUpgradeSetKey`

### upgradeSettings

```
upgradeSettings():
  ASSERT: mMode != MAX_SAC_TPS
  upgradeConfig = getUpgradeConfig(app.config)
  applyConfigUpgrade(upgradeConfig)
```

### setupLoadContract

```
setupLoadContract():
  wasm = rust_bridge::get_test_wasm_loadgen()

  mLoadCodeKey = LedgerKey(CONTRACT_CODE,
    hash=sha256(wasmBytes))

  currSuccess = applySorobanSuccess.count

  uploadTx = mTxGenerator.createUploadWasmTransaction(
    lcl+1, 0, wasmBytes, mLoadCodeKey, nullopt)
  closeLedger([uploadTx])

  salt = sha256("Load contract")
  createTx = mTxGenerator.createContractTransaction(
    lcl+1, 0, mLoadCodeKey,
    wasmBytes.size + 160, salt, nullopt)
  closeLedger([createTx])

  ASSERT: applySorobanSuccess.count
          - currSuccess == 2
  ASSERT: applySorobanFailure.count == 0

  instanceKey = createTx.sorobanResources
    .footprint.readWrite.last()

  mLoadInstance.readOnlyKeys = [mLoadCodeKey,
                                instanceKey]
  mLoadInstance.contractID =
    instanceKey.contractData.contract
  mLoadInstance.contractEntriesSize =
    footprintSize(app, mLoadInstance.readOnlyKeys)
```

### setupXLMContract

```
setupXLMContract():
  currSuccess = applySorobanSuccess.count

  createTx = mTxGenerator.createSACTransaction(
    lcl+1, 0, nativeAsset, nullopt)
  closeLedger([createTx])

  ASSERT: applySorobanSuccess.count
          - currSuccess == 1
  ASSERT: applySorobanFailure.count == 0

  instanceKey = createTx.sorobanResources
    .footprint.readWrite.last()

  mSACInstanceXLM.readOnlyKeys = [instanceKey]
  mSACInstanceXLM.contractID =
    instanceKey.contractData.contract
  mSACInstanceXLM.contractEntriesSize =
    footprintSize(app, mSACInstanceXLM.readOnlyKeys)
```

**Calls**: `TxGenerator::createSACTransaction`

### setupBatchTransferContracts

```
setupBatchTransferContracts():
  "Upload batch_transfer contract WASM"
  wasm = rust_bridge::get_test_contract_sac_transfer(
    cfg.LEDGER_PROTOCOL_VERSION)
  codeKey = LedgerKey(CONTRACT_CODE,
    hash=sha256(wasmBytes))
  uploadTx = mTxGenerator.createUploadWasmTransaction(
    lcl+1, ROOT_ACCOUNT_ID, wasmBytes, codeKey,
    nullopt, uploadResources)
  closeLedger([uploadTx])

  "Deploy one contract per cluster for max parallelism"
  numClusters =
    cfg.APPLY_LOAD_LEDGER_MAX_DEPENDENT_TX_CLUSTERS

  for i in 0..numClusters:
    successBefore = applySorobanSuccess.count
    salt = sha256(toString(i))

    createTx = mTxGenerator.createContractTransaction(
      lcl+1, ROOT_ACCOUNT_ID, codeKey,
      wasmBytes.size + 160, salt, nullopt)
    closeLedger([createTx])

    instanceKey = createTx.sorobanResources
      .footprint.readWrite.last()

    instance = ContractInstance {
      readOnlyKeys: [codeKey, instanceKey],
      contractID: instanceKey.contractData.contract,
      contractEntriesSize: footprintSize(...)
    }
    mBatchTransferInstances.append(instance)

    "Fund batch_transfer contract with XLM"
    maxTxsPerCluster = MAX_SAC_TPS_MAX_TPS / numClusters
    amountToTransfer =
      BATCH_SAC_COUNT * maxTxsPerCluster
      * NUM_LEDGERS * 10
    transferTx = mTxGenerator.invokeSACPayment(
      lcl+1, ROOT_ACCOUNT_ID, instance.contractID,
      mSACInstanceXLM, amountToTransfer, 10_000_000)
    closeLedger([transferTx])

    ASSERT: successAfter == successBefore + 2
    ASSERT: applySorobanFailure.count == 0

  ASSERT: mBatchTransferInstances.size == numClusters
```

**Calls**: `TxGenerator::createContractTransaction`, `TxGenerator::invokeSACPayment`

### setupBucketList

```
setupBucketList():
  lh = lm.lastClosedLedgerHeader.header
  bl = bm.liveBucketList
  hotArchiveBl = bm.hotArchiveBucketList

  "Prepare base live entry template"
  baseLiveEntry = LedgerEntry(CONTRACT_DATA) {
    contract: mLoadInstance.contractID,
    key: SCV_U64(0),
    durability: PERSISTENT,
    val: SCV_BYTES
  }

  mDataEntrySize = xdr_size(baseLiveEntry)
  if mDataEntrySize < cfg.APPLY_LOAD_DATA_ENTRY_SIZE:
    "pad to configured size"
    baseLiveEntry.val.bytes.resize(
      cfg.APPLY_LOAD_DATA_ENTRY_SIZE - mDataEntrySize)
    mDataEntrySize = cfg.APPLY_LOAD_DATA_ENTRY_SIZE
    ASSERT: xdr_size(baseLiveEntry) == mDataEntrySize

  totalBatchCount = cfg.APPLY_LOAD_BL_SIMULATED_LEDGERS
    / cfg.APPLY_LOAD_BL_WRITE_FREQUENCY
  ASSERT: totalBatchCount > 0

  hotArchiveBatchCount = totalBatchCount - 1
  hotArchiveBatchSize =
    mTotalHotArchiveEntries / (totalBatchCount + 1)
  hotArchiveLastBatchSize =
    (mTotalHotArchiveEntries
     - hotArchiveBatchSize * hotArchiveBatchCount)
    / cfg.APPLY_LOAD_BL_LAST_BATCH_LEDGERS

  currentLiveKey = 0
  currentHotArchiveKey = 0

  for i in 0..APPLY_LOAD_BL_SIMULATED_LEDGERS:
    lh.ledgerSeq++

    liveEntries = []
    archivedEntries = []
    isLastBatch = i >= (SIMULATED_LEDGERS
                        - LAST_BATCH_LEDGERS)

    if i % WRITE_FREQUENCY == 0 OR isLastBatch:
      entryCount = isLastBatch
        ? LAST_BATCH_SIZE : BL_BATCH_SIZE
      for j in 0..entryCount:
        le = baseLiveEntry with key=currentLiveKey++
        le.lastModifiedLedgerSeq = lh.ledgerSeq
        liveEntries.append(le)

        ttlEntry = TTL entry for le with
          liveUntilLedgerSeq = 1_000_000_000
        liveEntries.append(ttlEntry)

      archivedEntryCount = isLastBatch
        ? hotArchiveLastBatchSize : hotArchiveBatchSize
      for j in 0..archivedEntryCount:
        le = entry from getKeyForArchivedEntry(
          currentHotArchiveKey++)
        archivedEntries.append(le)

    bl.addBatch(app, lh.ledgerSeq, lh.ledgerVersion,
                liveEntries, {}, {})
    if mTotalHotArchiveEntries > 0:
      hotArchiveBl.addBatch(app, lh.ledgerSeq,
        lh.ledgerVersion, archivedEntries, {})

  mDataEntryCount = currentLiveKey
  ASSERT: mTotalHotArchiveEntries <= currentHotArchiveKey

  "Persist final state"
  has.currentLedger = lh.ledgerSeq
  persistentState.setState(kHistoryArchiveState,
    has.toString())
  bm.snapshotLedger(lh)
  MUTATE ledgerHeader = lh (via LedgerTxn)
  lm.manuallyAdvanceLedgerHeader(lh)
  lm.storeCurrentLedgerForTest(lh)
  lm.rebuildInMemorySorobanStateForTesting(
    lh.ledgerVersion)
  herder.forceSCPStateIntoSyncWithLastClosedLedger()
  closeLedger({}, {})
```

**Calls**: `LiveBucketList::addBatch`, `HotArchiveBucketList::addBatch`, `BucketManager::snapshotLedger`

### benchmark

```
benchmark():
  ASSERT: mMode != MAX_SAC_TPS

  maxResourcesToGenerate = lm.maxLedgerResources(true)
  "Multiply instructions by max cluster count"
  maxResourcesToGenerate.instructions *=
    cfg.APPLY_LOAD_LEDGER_MAX_DEPENDENT_TX_CLUSTERS
  "Scale by queue multiplier to emulate filled mempool"
  maxResourcesToGenerate = multiplyByDouble(
    maxResourcesToGenerate,
    cfg.SOROBAN_TRANSACTION_QUEUE_SIZE_MULTIPLIER)

  resourcesLeft = maxResourcesToGenerate

  shuffledAccounts = shuffle(accounts.keys)

  "Generate classic payment transactions"
  ASSERT: shuffledAccounts.size >=
    cfg.APPLY_LOAD_CLASSIC_TXS_PER_LEDGER
  for i in 0..CLASSIC_TXS_PER_LEDGER:
    account = accounts[shuffledAccounts[i]]
    account.loadSequenceNumber()
    tx = mTxGenerator.paymentTransaction(
      mNumAccounts, 0, lcl+1, account.id, 1, nullopt)
    addTx(tx)

  "Generate Soroban load transactions until limit hit"
  sorobanLimitHit = false
  for i in CLASSIC_TXS_PER_LEDGER..accounts.size:
    account = accounts[shuffledAccounts[i]]
    tx = mTxGenerator.invokeSorobanLoadTransactionV2(
      lcl+1, account.id, mLoadInstance,
      mDataEntryCount, mDataEntrySize, 1_000_000)

    txResources = tx.getResources(false, ledgerVersion)
    if not anyGreater(txResources, resourcesLeft):
      resourcesLeft -= txResources
    else:
      sorobanLimitHit = true
      break
    addTx(tx)

  "If assert fails, we ran out of accounts"
  ASSERT: sorobanLimitHit

  closeLedger(txs, {},
    recordSorobanUtilization=true)
```

**Calls**: `TxGenerator::paymentTransaction`, `TxGenerator::invokeSorobanLoadTransactionV2`

### successRate

```
successRate():
  success = metrics("ledger.apply.success").count
  failure = metrics("ledger.apply.failure").count
  → success / (success + failure)
```

### warmAccountCache

```
warmAccountCache():
  accounts = mTxGenerator.getAccounts()
  ltx = LedgerTxn(app.ledgerTxnRoot)
  for each (id, account) in accounts:
    acc = loadAccount(ltx, account.publicKey)
    ASSERT: acc exists
```

### findMaxSacTps

```
findMaxSacTps():
  ASSERT: mMode == MAX_SAC_TPS

  minTps = cfg.APPLY_LOAD_MAX_SAC_TPS_MIN_TPS
  maxTps = cfg.APPLY_LOAD_MAX_SAC_TPS_MAX_TPS
  bestTps = 0
  numClusters =
    cfg.APPLY_LOAD_LEDGER_MAX_DEPENDENT_TX_CLUSTERS
  targetCloseTime =
    cfg.APPLY_LOAD_MAX_SAC_TPS_TARGET_CLOSE_TIME_MS

  "Binary search for maximum sustainable TPS"
  while minTps <= maxTps:
    testTps = (minTps + maxTps) / 2

    txsPerLedger = testTps * (targetCloseTime / 1000)

    if cfg.APPLY_LOAD_BATCH_SAC_COUNT > 1:
      txsPerLedger /= BATCH_SAC_COUNT

    "Round down to nearest multiple of cluster count"
    txsPerLedger =
      (txsPerLedger / numClusters) * numClusters

    upgradeSettingsForMaxTPS(txsPerLedger)
    avgCloseTime = benchmarkSacTps(txsPerLedger)

    if avgCloseTime <= targetCloseTime:
      bestTps = testTps
      minTps = testTps + numClusters
    else:
      maxTps = testTps - numClusters

  report "Maximum sustainable SAC payments/sec: {bestTps}"
```

**Calls**: `upgradeSettingsForMaxTPS`, `benchmarkSacTps`

### benchmarkSacTps

```
benchmarkSacTps(txsPerLedger):
  "Track TX application time only (not disk writes)"
  "unless APPLY_LOAD_TIME_WRITES is true"
  if cfg.APPLY_LOAD_TIME_WRITES:
    timer = metrics("ledger.ledger.close")
  else:
    timer = metrics("ledger.transaction.total-apply")
  timer.Clear()

  numLedgers = cfg.APPLY_LOAD_NUM_LEDGERS
  for iter in 0..numLedgers:
    warmAccountCache()

    initialSuccessCount = applySorobanSuccess.count

    txs = []
    generateSacPayments(txs, txsPerLedger)
    ASSERT: txs.size == txsPerLedger

    bl.resolveAllFutures()
    ASSERT: bl.futuresAllResolved()

    closeLedger(txs)

    "Verify all TXs succeeded"
    newSuccessCount = applySorobanSuccess.count
      - initialSuccessCount
    ASSERT: applySorobanFailure.count == 0
    ASSERT: newSuccessCount == txsPerLedger

    "Verify max parallelism: 1 stage, N clusters"
    ASSERT: stages metric == 1
    ASSERT: max-clusters metric ==
      cfg.APPLY_LOAD_LEDGER_MAX_DEPENDENT_TX_CLUSTERS

  totalTime = timer.sum()
  avgTime = totalTime / numLedgers
  → avgTime
```

**Calls**: `warmAccountCache`, `generateSacPayments`, `closeLedger`

### generateSacPayments

```
generateSacPayments(txs, count):
  accounts = mTxGenerator.getAccounts()
  ASSERT: accounts.size >= count

  batchSize = cfg.APPLY_LOAD_BATCH_SAC_COUNT
  if batchSize > 1:
    "Use batch_transfer contract"
    numClusters =
      cfg.APPLY_LOAD_LEDGER_MAX_DEPENDENT_TX_CLUSTERS
    ASSERT: mBatchTransferInstances.size == numClusters
    txsPerCluster = count / numClusters

    for clusterId in 0..numClusters:
      for i in 0..txsPerCluster:
        accountIdx =
          (clusterId * txsPerCluster + i) % mNumAccounts
        account = accounts[accountIdx]

        "Generate unique destinations to avoid rw conflicts"
        destinations = []
        for j in 0..batchSize:
          dest = SCAddress(CONTRACT,
            sha256(toString(mDestCounter++)))
          destinations.append(dest)

        tx = mTxGenerator.invokeBatchTransfer(
          lcl+1, accountIdx,
          mBatchTransferInstances[clusterId],
          mSACInstanceXLM, destinations)
        txs.append(tx)
  else:
    "Individual SAC transfers"
    for i in 0..count:
      toAddress = SCAddress(CONTRACT,
        sha256("dest_{i}_{lcl}"))
      accountIdx = i % mNumAccounts
      account = accounts[accountIdx]

      tx = mTxGenerator.invokeSACPayment(
        lcl+1, accountIdx, toAddress,
        mSACInstanceXLM, 100, 1_000_000)
      txs.append(tx)
```

**Calls**: `TxGenerator::invokeBatchTransfer`, `TxGenerator::invokeSACPayment`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1185  | ~450       |
| Functions     | 22     | 22         |
