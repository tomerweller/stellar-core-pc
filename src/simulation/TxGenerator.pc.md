## Pseudocode: stellar-core/src/simulation/TxGenerator.cpp

Transaction generator for load testing. Creates and manages
test accounts, builds classic payment transactions, and
constructs various Soroban transactions (upload WASM,
create contract, SAC payment, load generation, config
upgrade, batch transfer). Handles resource estimation,
fee calculation, and configuration upgrade set assembly.

CONST ROOT_ACCOUNT_ID = UINT64_MAX

CONST DEFAULT_WASM_BYTES = 35 * 1024
CONST DEFAULT_NUM_DATA_ENTRIES = 2
CONST DEFAULT_IO_KILOBYTES = 1
CONST DEFAULT_TX_SIZE_BYTES = 256
CONST DEFAULT_INSTRUCTIONS = 28_000_000

### Helper: sampleDiscrete

"Sample from a discrete distribution of values with
weights. Returns defaultValue if values is empty."

```
sampleDiscrete(values, weights, defaultValue):
  GUARD values is empty → defaultValue
  distribution = discrete_distribution(weights)
  → values[distribution(globalRandomEngine)]
```

### footprintSize

```
footprintSize(app, keys):
  ls = LedgerSnapshot(app)
  total = 0
  for each key in keys:
    entry = ls.load(key)
    if entry:
      total += xdr_size(entry.current)
  → total
```

### Constructor

```
TxGenerator(app, prePopulatedArchivedEntries):
  mApp = app
  mMinBalance = 0
  mApplySorobanSuccess =
    counter("ledger.apply-soroban.success")
  mApplySorobanFailure =
    counter("ledger.apply-soroban.failure")
  mPrePopulatedArchivedEntries =
    prePopulatedArchivedEntries
  updateMinBalance()
```

### updateMinBalance

```
updateMinBalance():
  b = lm.getLastMinBalance(0)
  if b > mMinBalance:
    mMinBalance = b
```

### isLive

```
isLive(lk, ledgerNum):
  ls = LedgerSnapshot(mApp)
  ttlEntry = ls.load(getTTLKey(lk))
  → ttlEntry exists AND isLive(ttlEntry, ledgerNum)
```

### generateFee

```
generateFee(maxGeneratedFeeRate, opsCnt):
  baseFee = lm.getLastTxFee()

  if maxGeneratedFeeRate:
    "Add non-integer fee rates for realistic structure"
    "floor(fee / opsCnt) == feeRate, but
     fee / opsCnt >= feeRate"
    feeRate = uniform(baseFee, maxGeneratedFeeRate)
    fractional = uniform(0, opsCnt - 1)
    fee = opsCnt * feeRate + fractional
  else:
    fee = opsCnt * baseFee

  → fee
```

### loadAccount

```
loadAccount(account):
  ls = LedgerSnapshot(mApp)
  entry = ls.getAccount(account.publicKey)
  GUARD not entry → false
  account.setSequenceNumber(entry.data.account.seqNum)
  → true
```

### pickAccountPair

```
pickAccountPair(numAccounts, offset, ledgerNum,
                sourceAccountId):
  sourceAccount = findAccount(sourceAccountId, ledgerNum)
  ASSERT: not herder.sourceAccountPending(
    sourceAccount.publicKey)

  destAccountId = rand_uniform(0, numAccounts-1) + offset
  destAccount = findAccount(destAccountId, ledgerNum)

  → (sourceAccount, destAccount)
```

### findAccount

```
findAccount(accountId, ledgerNum):
  "Load account and cache it"
  res = mAccounts.find(accountId)
  if not found:
    if accountId == ROOT_ACCOUNT_ID:
      newAccount = app.getRoot()
    else:
      sn = ledgerNum << 32
      name = "TestAccount-{accountId}"
      newAccount = TestAccount(app, getAccount(name), sn)
      if not runInOverlayOnlyMode
         AND not loadAccount(newAccount):
        error "Account {accountId} must exist in the DB"
    mAccounts[accountId] = newAccount
  else:
    newAccount = res.value

  → newAccount
```

### createAccounts

```
createAccounts(start, count, ledgerNum,
               initialAccounts):
  ops = []
  sn = ledgerNum << 32
  balance = initialAccounts
    ? mMinBalance * 10000000
    : mMinBalance * 100

  for i in start..(start + count):
    name = "TestAccount-{i}"
    account = TestAccount(app, getAccount(name), sn)
    ops.append(createAccount(account.publicKey, balance))
    "Cache newly created account"
    mAccounts[i] = account

  → ops
```

### createTransactionFramePtr

```
createTransactionFramePtr(from, ops, maxGeneratedFeeRate):
  txf = transactionFromOperations(
    app, from.secretKey, from.nextSequenceNumber(),
    ops, generateFee(maxGeneratedFeeRate, ops.size))
  → txf
```

### createTransactionFramePtr (with byteCount)

```
createTransactionFramePtr(from, ops,
                          maxGeneratedFeeRate, byteCount):
  if byteCount:
    → paddedTransactionFromOperations(
        app, from.secretKey, from.nextSequenceNumber(),
        ops, generateFee(...), byteCount)
  else:
    → transactionFromOperations(
        app, from.secretKey, from.nextSequenceNumber(),
        ops, generateFee(...))
```

### paymentTransaction

```
paymentTransaction(numAccounts, offset, ledgerNum,
                   sourceAccount, byteCount,
                   maxGeneratedFeeRate):
  (from, to) = pickAccountPair(
    numAccounts, offset, ledgerNum, sourceAccount)
  amount = 1
  paymentOps = [payment(to.publicKey, amount)]
  → (from, createTransactionFramePtr(
      from, paymentOps, maxGeneratedFeeRate, byteCount))
```

**Calls**: `pickAccountPair`, `createTransactionFramePtr`

### createUploadWasmTransaction

```
createUploadWasmTransaction(ledgerNum, accountId,
    wasm, contractCodeLedgerKey,
    maxGeneratedFeeRate, uploadResources):
  account = findAccount(accountId, ledgerNum)

  if not uploadResources:
    uploadResources = {
      instructions: 2_500_000,
      diskReadBytes: wasm.size + 500,
      writeBytes: wasm.size + 500
    }

  op = Operation(INVOKE_HOST_FUNCTION)
  op.hostFunction.type = UPLOAD_CONTRACT_WASM
  op.hostFunction.wasm = wasm

  uploadResources.footprint.readWrite =
    [contractCodeLedgerKey]

  resourceFee = sorobanResourceFee(
    app, uploadResources, 5000 + wasm.size, 100)
  resourceFee += 50_000_000

  tx = sorobanTransactionFrameFromOps(
    networkID, account, [op], {}, uploadResources,
    generateFee(...), resourceFee)

  → (account, tx)
```

**Calls**: `findAccount`, `sorobanResourceFee`, `sorobanTransactionFrameFromOps`

### createContractTransaction

```
createContractTransaction(ledgerNum, accountId,
    codeKey, contractOverheadBytes, salt,
    maxGeneratedFeeRate):
  account = findAccount(accountId, ledgerNum)
  createResources = {
    instructions: 1_000_000,
    diskReadBytes: contractOverheadBytes,
    writeBytes: 300
  }

  contractIDPreimage = makeContractIDPreimage(
    account, salt)
  tx = makeSorobanCreateContractTx(
    app, account, contractIDPreimage,
    makeWasmExecutable(codeKey.hash),
    createResources, generateFee(...))

  → (account, tx)
```

**Calls**: `makeSorobanCreateContractTx`

### createSACTransaction

```
createSACTransaction(ledgerNum, accountId, asset,
                     maxGeneratedFeeRate):
  account = accountId
    ? findAccount(accountId, ledgerNum)
    : app.getRoot()
  createResources = {
    instructions: 1_000_000,
    diskReadBytes: 200, writeBytes: 300
  }

  contractIDPreimage = makeContractIDPreimage(asset)
  tx = makeSorobanCreateContractTx(
    app, account, contractIDPreimage,
    makeAssetExecutable(asset),
    createResources, generateFee(...))

  → (account, tx)
```

### Helper: increaseOpSize

```
increaseOpSize(op, increaseUpToBytes):
  GUARD increaseUpToBytes == 0 → return

  auth = SorobanAuthorizationEntry(SOURCE_ACCOUNT)
  val = SCVal(SCV_BYTES)
  overheadBytes = xdr_size(auth) + xdr_size(val)

  if overheadBytes > increaseUpToBytes:
    increaseUpToBytes = 0
  else:
    increaseUpToBytes -= overheadBytes

  val.bytes.resize(increaseUpToBytes)
  auth.rootInvocation.function.contractFn.args = [val]
  op.auth = [auth]
```

### invokeSorobanLoadTransaction

"Approximate instruction measurements from loadgen
contract. baseInstructionCount is for VM instantiation
and additional cushion. Some TXs will fail due to
exceeding resource limitations, but failures are rare
and happen at apply time, generating significant load."

```
invokeSorobanLoadTransaction(ledgerNum, accountId,
    instance, contractOverheadBytes,
    maxGeneratedFeeRate):
  CONST baseInstructionCount = 2_500_000
  CONST instructionsPerGuestCycle = 80
  CONST instructionsPerHostCycle = 5030
  CONST instructionsPerKbWritten = 50000
  CONST instructionsPerPaddingByte = 100

  account = findAccount(accountId, ledgerNum)

  resources.footprint.readOnly = instance.readOnlyKeys

  "Sample number of data entries from distribution"
  numEntries = sampleDiscrete(
    LOADGEN_NUM_DATA_ENTRIES,
    LOADGEN_NUM_DATA_ENTRIES_DISTRIBUTION,
    DEFAULT_NUM_DATA_ENTRIES)
  for i in 0..numEntries:
    lk = contractDataKey(instance.contractID,
      makeU32(i), PERSISTENT)
    resources.footprint.readWrite.append(lk)

  totalKbWriteBytes = sampleDiscrete(
    LOADGEN_IO_KILOBYTES, ..., DEFAULT_IO_KILOBYTES)
  if totalKbWriteBytes < numEntries:
    totalKbWriteBytes = numEntries

  totalWriteBytes =
    totalKbWriteBytes * 1024 + numEntries * 100
  if numEntries == 0:
    totalWriteBytes = 0

  kiloBytesPerEntry = numEntries > 0
    ? max(1, (totalWriteBytes - contractOverheadBytes)
          / numEntries / 1024)
    : 0

  "Approximate TX size and padding"
  CONST baselineTxOverheadBytes = 260
  txOverheadBytes = baselineTxOverheadBytes
    + xdr_size(resources)
  desiredTxBytes = sampleDiscrete(
    LOADGEN_TX_SIZE_BYTES, ..., DEFAULT_TX_SIZE_BYTES)
  paddingBytes = max(0,
    desiredTxBytes - txOverheadBytes)

  instructionsForStorageAndAuth =
    (numEntries + kiloBytesPerEntry)
      * instructionsPerKbWritten
    + instructionsPerPaddingByte * paddingBytes

  "Pick random number of cycles"
  targetInstructions = sampleDiscrete(
    LOADGEN_INSTRUCTIONS, ..., DEFAULT_INSTRUCTIONS)
  targetInstructions = max(0,
    targetInstructions - baseInstructionCount
    - instructionsForStorageAndAuth)

  guestCyclesMax =
    targetInstructions / instructionsPerGuestCycle
  guestCycles = rand_uniform(0, guestCyclesMax)

  "Rest consumed by host cycles"
  targetInstructions -=
    guestCycles * instructionsPerGuestCycle
  hostCycles =
    targetInstructions / instructionsPerHostCycle

  op = invoke_contract(
    instance.contractID, "do_work",
    args=[guestCycles, hostCycles,
          numEntries, kiloBytesPerEntry])

  resources.diskReadBytes =
    footprintSize(readOnly) + footprintSize(readWrite)
  resources.writeBytes = totalWriteBytes

  increaseOpSize(op, paddingBytes)

  resources.instructions =
    baseInstructionCount
    + hostCycles * instructionsPerHostCycle
    + guestCycles * instructionsPerGuestCycle
    + instructionsForStorageAndAuth

  resourceFee = sorobanResourceFee(
    app, resources, txOverheadBytes + paddingBytes, 40)
  resourceFee += 10_000_000

  "Refresh sequence number to avoid txBAD_SEQ"
  account.loadSequenceNumber()

  tx = sorobanTransactionFrameFromOps(
    networkID, account, [op], {}, resources,
    generateFee(...), resourceFee)
  → (account, tx)
```

**Calls**: `sampleDiscrete`, `increaseOpSize`, `sorobanResourceFee`

### invokeSorobanLoadTransactionV2

"V2 with tighter instruction estimates based on
linear functions. Uses guest cycles only because
U256 add host function model overestimates."

```
invokeSorobanLoadTransactionV2(ledgerNum, accountId,
    instance, dataEntryCount, dataEntrySize,
    maxGeneratedFeeRate):
  CONST baseInstructionCount = 737_119
  CONST baselineTxSizeBytes = 256
  CONST eventSize = 80
  CONST instructionsPerGuestCycle = 40
  CONST instructionsPerHostCycle = 4_875
  CONST instructionsPerAuthByte = 35
  CONST instructionsPerEvent = 8_500

  resources.footprint.readOnly = instance.readOnlyKeys

  "Simulate disk reads via autorestore"
  archiveEntriesToRestore = 0
  if mPrePopulatedArchivedEntries != 0:
    archiveEntriesToRestore = sampleDiscrete(
      APPLY_LOAD_NUM_DISK_READ_ENTRIES, ...)

  rwEntries = sampleDiscrete(
    APPLY_LOAD_NUM_RW_ENTRIES, ...)
  "Subtract archive entries since restoration = write"
  rwEntries = max(0, rwEntries - archiveEntriesToRestore)

  ASSERT: dataEntryCount > rwEntries

  "Generate unique random RW entry keys"
  usedEntries = set()
  generateEntries(entryCount, footprint):
    for i in 0..entryCount:
      entryId = uniform(0, dataEntryCount-1)
      if entryId not in usedEntries:
        usedEntries.add(entryId)
        lk = contractDataKey(instance.contractID,
          makeU64(entryId), PERSISTENT)
        footprint.append(lk)
      else:
        retry

  generateEntries(rwEntries, footprint.readWrite)

  "Add archived entries for autorestore"
  archivedIndexes = []
  if archiveEntriesToRestore > 0:
    endIndex = mNextKeyToRestore
               + archiveEntriesToRestore
    GUARD endIndex > mPrePopulatedArchivedEntries
      → error "Ran out of hot archive entries"
    for mNextKeyToRestore in range(endIndex):
      lk = ApplyLoad::getKeyForArchivedEntry(
        mNextKeyToRestore)
      footprint.readWrite.append(lk)
      archivedIndexes.append(index)

  txOverheadBytes = baselineTxSizeBytes
    + xdr_size(resources)
  desiredTxBytes = sampleDiscrete(
    APPLY_LOAD_TX_SIZE_BYTES, ...)
  paddingBytes = max(0,
    desiredTxBytes - txOverheadBytes)

  entriesWriteSize =
    dataEntrySize * (rwEntries + archiveEntriesToRestore)

  eventCount = sampleDiscrete(
    APPLY_LOAD_EVENT_COUNT, ...)
  targetInstructions = sampleDiscrete(
    APPLY_LOAD_INSTRUCTIONS, ...)

  numEntries = rwEntries + archiveEntriesToRestore
               + instance.readOnlyKeys.size

  "O(n^2) storage build model from empirical data"
  CONST instructionsPerEntryByte = 44
  instructionsForEntries =
    205 * numEntries^2 + 12000 * numEntries + 65485

  instructionsWithoutCpuLoad =
    baseInstructionCount
    + instructionsPerAuthByte * paddingBytes
    + instructionsPerEntryByte * entriesWriteSize
    + instructionsForEntries
    + eventCount * instructionsPerEvent

  targetInstructions = max(0,
    targetInstructions - instructionsWithoutCpuLoad)

  "Use guestCycles only due to U256 add model issue"
  guestCycles =
    targetInstructions / instructionsPerGuestCycle
  targetInstructions -=
    guestCycles * instructionsPerGuestCycle
  hostCycles = 0

  op = invoke_contract(
    instance.contractID, "do_cpu_only_work",
    args=[guestCycles, hostCycles, eventCount])

  resources.writeBytes = entriesWriteSize
  resources.diskReadBytes =
    dataEntrySize * archiveEntriesToRestore

  increaseOpSize(op, paddingBytes)

  resources.instructions =
    instructionsWithoutCpuLoad
    + hostCycles * instructionsPerHostCycle
    + guestCycles * instructionsPerGuestCycle

  resourceFee = sorobanResourceFee(
    app, resources, txOverheadBytes + paddingBytes,
    eventSize * eventCount)
  "Add extra buffer for restoration operations"
  resourceFee +=
    1_000_000 + archiveEntriesToRestore * 100_000

  "Refresh sequence number to avoid txBAD_SEQ"
  account = findAccount(accountId, ledgerNum)
  account.loadSequenceNumber()

  tx = sorobanTransactionFrameFromOps(
    networkID, account, [op], {}, resources,
    generateFee(...), resourceFee,
    nullopt, nullopt,
    archivedIndexes or nullopt)
  → (account, tx)
```

**Calls**: `ApplyLoad::getKeyForArchivedEntry`, `sampleDiscrete`, `increaseOpSize`, `sorobanResourceFee`

### invokeSACPayment

```
invokeSACPayment(ledgerNum, fromAccountId, toAddress,
                 instance, amount,
                 maxGeneratedFeeRate):
  fromAccount = findAccount(fromAccountId, ledgerNum)
  fromAccount.loadSequenceNumber()

  fromVal = SCVal(ADDRESS,
    makeAccountAddress(fromAccount.publicKey))
  toVal = SCVal(ADDRESS, toAddress)

  op = invoke_contract(
    instance.contractID, "transfer",
    args=[fromVal, toVal, makeI128(amount)])

  resources = {
    writeBytes: 800, diskReadBytes: 800,
    instructions: 250_000
  }
  resources.footprint.readOnly = instance.readOnlyKeys

  "Add source account to RW footprint"
  fromKey = LedgerKey(ACCOUNT, fromAccount.publicKey)
  resources.footprint.readWrite.append(fromKey)

  if toAddress.type == SC_ADDRESS_TYPE_CONTRACT:
    balanceKey = LedgerKey(CONTRACT_DATA) {
      contract: instance.contractID,
      key: vec("Balance", toVal),
      durability: PERSISTENT
    }
    resources.footprint.readWrite.append(balanceKey)
  else if toAddress.type == SC_ADDRESS_TYPE_ACCOUNT:
    toKey = LedgerKey(ACCOUNT, toAddress.accountId)
    resources.footprint.readWrite.append(toKey)
  else:
    error "Unsupported address type for SAC payment"

  "Add auth for source account"
  invocation = {
    function: SOROBAN_AUTHORIZED_FUNCTION_CONTRACT_FN,
    contractFn: op.invokeContract
  }
  credentials = SOROBAN_CREDENTIALS_SOURCE_ACCOUNT
  op.auth = [(credentials, invocation)]

  resourceFee = sorobanResourceFee(
    app, resources, 350, 200)
  resourceFee += 1_000_000

  tx = sorobanTransactionFrameFromOps(
    networkID, fromAccount, [op], {}, resources,
    generateFee(...), resourceFee)
  → (fromAccount, tx)
```

**Calls**: `sorobanResourceFee`, `sorobanTransactionFrameFromOps`

### getAccounts / getApplySorobanSuccess / getApplySorobanFailure

```
getAccounts(): → mAccounts
getApplySorobanSuccess(): → mApplySorobanSuccess
getApplySorobanFailure(): → mApplySorobanFailure
```

### reset

```
reset():
  mAccounts.clear()
```

### getAccount

```
getAccount(accountId):
  res = mAccounts.find(accountId)
  GUARD not found → null
  → res.value
```

### addAccount

```
addAccount(accountId, account):
  mAccounts[accountId] = account
```

### getConfigUpgradeSetKey

```
getConfigUpgradeSetKey(upgradeCfg, contractId):
  upgradeBytes =
    getConfigUpgradeSetFromLoadConfig(upgradeCfg)
  upgradeHash = sha256(upgradeBytes)

  upgradeSetKey = ConfigUpgradeSetKey {
    contentHash: upgradeHash,
    contractID: contractId
  }
  → upgradeSetKey
```

### getConfigUpgradeSetFromLoadConfig

"Iterates all ConfigSettingID enum values and applies
upgrade config overrides to produce an upgrade set."

```
getConfigUpgradeSetFromLoadConfig(upgradeCfg):
  updatedEntries = []
  ls = LedgerSnapshot(mApp)

  for each configType in ConfigSettingID enum values:
    if isNonUpgradeableConfigSettingEntry(type):
      continue

    entry = ls.load(configSettingKey(type))
    "Skip parallel/cost/scp if not yet upgraded"
    if (type in [PARALLEL_COMPUTE, LEDGER_COST_EXT,
                 SCP_TIMING]) AND not entry:
      continue

    setting = entry.data.configSetting
    updated = true

    switch type:
      CONTRACT_MAX_SIZE_BYTES:
        if upgradeCfg.maxContractSizeBytes:
          setting = upgradeCfg.maxContractSizeBytes
      CONTRACT_COMPUTE_V0:
        "Apply ledgerMaxInstructions, txMaxInstructions,
         feeRatePerInstructionsIncrement, txMemoryLimit"
      CONTRACT_COST_PARAMS_CPU_INSTRUCTIONS:
        if upgradeCfg.cpuCostParams:
          setting = upgradeCfg.cpuCostParams
        else: updated = false
      CONTRACT_COST_PARAMS_MEMORY_BYTES:
        if upgradeCfg.memCostParams:
          setting = upgradeCfg.memCostParams
        else: updated = false
      CONTRACT_LEDGER_COST_V0:
        "Apply all ledger cost fields:
         ledgerMaxDiskReadEntries, ledgerMaxDiskReadBytes,
         ledgerMaxWriteLedgerEntries, ledgerMaxWriteBytes,
         txMaxDiskReadEntries, txMaxDiskReadBytes,
         txMaxWriteLedgerEntries, txMaxWriteBytes,
         feeDiskReadLedgerEntry, feeWriteLedgerEntry,
         feeDiskRead1KB, rentFee1KBSorobanStateSizeLow,
         rentFee1KBSorobanStateSizeHigh"
      CONTRACT_HISTORICAL_DATA_V0:
        "Apply feeHistorical1KB"
      CONTRACT_EVENTS_V0:
        "Apply txMaxContractEventsSizeBytes"
      CONTRACT_BANDWIDTH_V0:
        "Apply ledgerMaxTransactionsSizeBytes,
         txMaxSizeBytes, feeTransactionSize1KB"
      CONTRACT_DATA_KEY_SIZE_BYTES:
        "Apply maxContractDataKeySizeBytes"
      CONTRACT_DATA_ENTRY_SIZE_BYTES:
        "Apply maxContractDataEntrySizeBytes"
      STATE_ARCHIVAL:
        "Apply maxEntryTTL, minTemporaryTTL,
         minPersistentTTL, persistentRentRateDenominator,
         tempRentRateDenominator, maxEntriesToArchive,
         liveSorobanStateSizeWindowSampleSize,
         liveSorobanStateSizeWindowSamplePeriod,
         evictionScanSize, startingEvictionScanLevel"
      CONTRACT_EXECUTION_LANES:
        "Apply ledgerMaxTxCount"
      CONTRACT_PARALLEL_COMPUTE_V0:
        "Apply ledgerMaxDependentTxClusters"
      CONTRACT_LEDGER_COST_EXT_V0:
        "Apply txMaxFootprintEntries, feeFlatRateWrite1KB"
      SCP_TIMING:
        "Apply ledgerTargetCloseTimeMilliseconds,
         nominationTimeoutInitialMilliseconds,
         nominationTimeoutIncrementMilliseconds,
         ballotTimeoutInitialMilliseconds,
         ballotTimeoutIncrementMilliseconds"
      default:
        ASSERT: false

    if updated:
      updatedEntries.append(setting)

  upgradeSet = ConfigUpgradeSet {
    updatedEntry: updatedEntries
  }
  → xdr_to_opaque(upgradeSet)
```

### invokeSorobanCreateUpgradeTransaction

```
invokeSorobanCreateUpgradeTransaction(ledgerNum,
    accountId, upgradeBytes, codeKey, instanceKey,
    maxGeneratedFeeRate, resources):
  account = findAccount(accountId, ledgerNum)
  contractID = instanceKey.contractData.contract

  upgradeLK = LedgerKey(CONTRACT_DATA) {
    durability: TEMPORARY,
    contract: contractID,
    key: SCV_BYTES(xdr_to_opaque(sha256(upgradeBytes)))
  }

  if not resources:
    resources = {
      instructions: 2_500_000,
      diskReadBytes: 3_100,
      writeBytes: 3_100
    }

  resources.footprint.readOnly = [instanceKey, codeKey]
  resources.footprint.readWrite = [upgradeLK]

  b = SCVal(SCV_BYTES, upgradeBytes)
  op = invoke_contract(
    contractID, "write", args=[b])

  resourceFee = sorobanResourceFee(
    app, resources, 1000, 40)
  resourceFee += 20_000_000

  tx = sorobanTransactionFrameFromOps(
    networkID, account, [op], {}, resources,
    generateFee(...), resourceFee)
  → (account, tx)
```

### sorobanRandomWasmTransaction

```
sorobanRandomWasmTransaction(ledgerNum, accountId,
                             inclusionFee):
  (resources, wasmSize) = sorobanRandomUploadResources()

  account = findAccount(accountId, ledgerNum)
  uploadOp = createUploadWasmOperation(wasmSize)

  contractCodeLedgerKey = LedgerKey(CONTRACT_CODE,
    hash=sha256(uploadOp.hostFunction.wasm))
  resources.footprint.readWrite.append(
    contractCodeLedgerKey)

  resourceFee = sorobanResourceFee(
    app, resources, 5000 + wasmSize, 100)
  "Roughly cover the rent fee"
  resourceFee += 200_000_000

  tx = sorobanTransactionFrameFromOps(
    networkID, account, [uploadOp], {}, resources,
    inclusionFee, resourceFee)
  → (account, tx)
```

### sorobanRandomUploadResources

```
sorobanRandomUploadResources():
  wasmSize = sampleDiscrete(
    LOADGEN_WASM_BYTES, ..., DEFAULT_WASM_BYTES)

  "Estimate VM instantiation cost"
  vmCosts = sorobanNetworkConfig
    .cpuCostParams[VmInstantiation]
  CONST vmShiftTerm = 7
  CONST vmBufferPerByte = 100

  linearResult =
    (vmCosts.linearTerm * wasmSize) >> vmShiftTerm
  resources.instructions =
    vmCosts.constTerm + linearResult
    + vmBufferPerByte * wasmSize
  "Double: wasm parse charged twice (protocol 21+)"
  resources.instructions *= 2

  "Write bytes: wasm + key overhead + buffer"
  CONST keyOverhead = 40
  CONST writeBuffer = 128
  resources.writeBytes =
    wasmSize + keyOverhead + writeBuffer

  → (resources, wasmSize)
```

### invokeBatchTransfer

```
invokeBatchTransfer(ledgerNum, sourceAccountId,
    batchTransferInstance, sacInstance,
    destinations):
  sourceAccount = findAccount(sourceAccountId, ledgerNum)
  sourceAccount.loadSequenceNumber()

  "Build SAC address parameter"
  sacAddressVal = SCVal(ADDRESS, sacInstance.contractID)

  "Build destinations vector parameter"
  destVals = []
  for each dest in destinations:
    destVals.append(SCVal(ADDRESS, dest))
  destinationsVec = makeVecSCVal(destVals)

  op = invoke_contract(
    batchTransferInstance.contractID, "batch_transfer",
    args=[sacAddressVal, destinationsVec])

  batchSize = destinations.size
  resources = {
    writeBytes: 800 * batchSize,
    diskReadBytes: 800,
    instructions:
      BATCH_TRANSFER_TX_INSTRUCTIONS * batchSize
  }

  "Combine SAC and batch transfer read-only keys"
  resources.footprint.readOnly =
    batchTransferInstance.readOnlyKeys
    + sacInstance.readOnlyKeys

  getBalanceKey(address):
    → LedgerKey(CONTRACT_DATA) {
        contract: sacInstance.contractID,
        key: vec("Balance", SCVal(ADDRESS, address)),
        durability: PERSISTENT
      }

  "Add batch transfer contract XLM balance"
  resources.footprint.readWrite.append(
    getBalanceKey(batchTransferInstance.contractID))
  for each dest in destinations:
    resources.footprint.readWrite.append(
      getBalanceKey(dest))

  resourceFee = sorobanResourceFee(
    app, resources, 350, 200)
  resourceFee += 5_000_000 * batchSize

  tx = sorobanTransactionFrameFromOps(
    networkID, sourceAccount, [op], {}, resources,
    generateFee(1_000_000, 1), resourceFee)
  → (sourceAccount, tx)
```

**Calls**: `sorobanResourceFee`, `sorobanTransactionFrameFromOps`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1390  | ~520       |
| Functions     | 25     | 25         |
