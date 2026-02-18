## Pseudocode: stellar-core/src/simulation/LoadGenerator.cpp

Drives synthetic load generation against a running node. Supports multiple
modes: classic payments, Soroban uploads, Soroban contract invocations,
mixed classic/soroban, pregenerated transactions, and Soroban network
upgrades. Schedules load in 100ms steps, tracks account availability, and
waits for completion with consistency checks.

CONST STEP_MSECS = 100            // scheduling interval
CONST TX_SUBMIT_MAX_TRIES = 10    // retry limit on txBAD_SEQ
CONST TIMEOUT_NUM_LEDGERS = 20    // completion timeout
CONST COMPLETION_TIMEOUT_WITHOUT_CHECKS = 4
CONST MIN_UNIQUE_ACCOUNT_MULTIPLIER = 3

STATE_MACHINE: LoadGenMode
  STATES: [PAY, SOROBAN_UPLOAD, SOROBAN_INVOKE_SETUP,
           SOROBAN_INVOKE, SOROBAN_UPGRADE_SETUP,
           SOROBAN_CREATE_UPGRADE, MIXED_CLASSIC_SOROBAN,
           PAY_PREGENERATED, SOROBAN_INVOKE_APPLY_LOAD]
  TRANSITIONS:
    SOROBAN_INVOKE_SETUP → SOROBAN_INVOKE:
      after wasm deploy + instance creation
    SOROBAN_UPGRADE_SETUP → SOROBAN_CREATE_UPGRADE:
      after upgrade contract deployed

---

### Helper: sampleDiscrete

"Sample from a discrete distribution of values with weights"

```
if values is empty:
  → defaultValue
distribution = discrete_distribution(weights)
→ values[distribution(globalRandomEngine)]
```

---

### Helper: getTxCount

```
if isSoroban:
  → metrics["herder.pending-soroban-txs.self-count"]
else:
  → metrics["herder.pending-txs.self-count"]
```

---

### LoadGenerator (constructor)

```
mTxGenerator = TxGenerator(app)
mLastSecond = 0
mTotalSubmitted = 0
initialize metrics:
  step timer, step meter, tx metrics,
  apply tx/op timers, loadgen complete/fail meters
mRoot = app.getRoot()
```

---

### getMode

```
if mode == "pay":             → PAY
if mode == "soroban_upload":  → SOROBAN_UPLOAD
if mode == "soroban_invoke_setup":
                              → SOROBAN_INVOKE_SETUP
if mode == "soroban_invoke":  → SOROBAN_INVOKE
if mode == "upgrade_setup":   → SOROBAN_UPGRADE_SETUP
if mode == "create_upgrade":  → SOROBAN_CREATE_UPGRADE
if mode == "mixed_classic_soroban":
                              → MIXED_CLASSIC_SOROBAN
if mode == "pay_pregenerated":→ PAY_PREGENERATED
if mode == "soroban_invoke_apply_load":
                              → SOROBAN_INVOKE_APPLY_LOAD
else: error "Unknown loadgen mode"
```

---

### chooseByteCount

```
if config.LOADGEN_BYTE_COUNT_FOR_TESTING is empty:
  → null
→ sampleDiscrete(
    LOADGEN_BYTE_COUNT_FOR_TESTING,
    LOADGEN_BYTE_COUNT_DISTRIBUTION_FOR_TESTING,
    0)
```

---

### getTxPerStep

```
GUARD not mStartTime →
  error "start time must be set"

elapsed = now - mStartTime (milliseconds)
txs = (elapsed * txRate) / 1000  (round down)

if spikeInterval > 0:
  txs += (elapsed_seconds / spikeInterval)
         * spikeSize

if txs <= mTotalSubmitted:
  → 0
→ txs - mTotalSubmitted
```

---

### cleanupAccounts

"Free accounts no longer used by tx queue"

```
for each accountId in mAccountsInUse:
  account = mTxGenerator.getAccounts()[accountId]
  ASSERT: account exists
  if not herder.sourceAccountPending(account.publicKey):
    move accountId to mAccountsAvailable
    remove from mAccountsInUse
```

---

### reset

"Reset everything except Soroban persistent state
and pregenerated file position"

```
mTxGenerator.reset()
clear mAccountsInUse, mAccountsAvailable
clear mContractInstances
reset mLoadTimer, mStartTime
mTotalSubmitted = 0
mWaitTillCompleteForLedgers = 0
mFailed = false
mStarted = false
mPreLoadgenApplySorobanSuccess = 0
mPreLoadgenApplySorobanFailure = 0
mTransactionsAppliedAtTheStart = 0
```

---

### resetSorobanState

```
clear mContractInstanceKeys
reset mCodeKey
mContactOverheadBytes = 0
```

---

### stop

```
if mStarted:
  if mLoadTimer:
    mLoadTimer.cancel()
  mLoadgenFail.Mark()
  reset()
```

---

### start

```
GUARD mStarted → return

mTransactionsAppliedAtTheStart =
  getTxCount(app, cfg.isSoroban())

if mode == SOROBAN_INVOKE_APPLY_LOAD
   and not runInOverlayOnlyMode:
  reset()
  error "Can only run in overlay only mode"

if cfg.txRate == 0:
  cfg.txRate = 1

"Setup config for soroban modes"
if cfg.isSoroban() and mode != SOROBAN_UPLOAD:
  sorobanCfg.nWasms = 1

  if mode == SOROBAN_UPGRADE_SETUP:
    sorobanCfg.nInstances = 1

  if mode == SOROBAN_CREATE_UPGRADE:
    sorobanCfg.nInstances = 1
    cfg.nTxs = 1

  if cfg.isSorobanSetup():
    resetSorobanState()
    "First round deploys wasms"
    cfg.nTxs = sorobanCfg.nWasms
    cfg.skipLowFeeTxs = false
    cfg.spikeInterval = 0
    cfg.spikeSize = 0

  if cfg.modeSetsUpInvoke() or cfg.modeInvokes():
    if sorobanCfg.nInstances == 0:
      sorobanCfg.nInstances = 1

if mode != PAY_PREGENERATED:
  accounts = cfg.nAccounts
  if mode == UPGRADE_SETUP or CREATE_UPGRADE:
    mAccountsAvailable.insert(ROOT_ACCOUNT_ID)
    accounts -= 1

  "Mark all accounts available"
  for i in 0..accounts:
    mAccountsAvailable.insert(i + cfg.offset)

  if cfg.modeInvokes():
    GUARD not mCodeKey →
      reset(); error "Run SOROBAN_INVOKE_SETUP first"
    ASSERT: mContractInstances is empty
    ASSERT: mAccountsAvailable.size >= nAccounts
    ASSERT: mContractInstanceKeys.size >= nInstances
    ASSERT: nAccounts >= nInstances

    "Assign contract instance to each account"
    for each accountId (0..nAccounts):
      instanceKey = mContractInstanceKeys[
        accountId % nInstances]
      instance.readOnlyKeys = [mCodeKey, instanceKey]
      instance.contractID = instanceKey.contract
      mContractInstances[accountId] = instance

ASSERT: mLoadTimer is null
mLoadTimer = new VirtualTimer

ASSERT: mStartTime is null
mStartTime = now

mPreLoadgenApplySorobanSuccess =
  mTxGenerator.getApplySorobanSuccess().count()
mPreLoadgenApplySorobanFailure =
  mTxGenerator.getApplySorobanFailure().count()

if mode == PAY_PREGENERATED:
  if not mPreloadedTransactionsFile:
    open cfg.preloadedTransactionsFile
  "Preload all accounts"
  for i in 0..cfg.nAccounts:
    mTxGenerator.addAccount(i + offset, TestAccount)

mStarted = true
```

**Calls**: `resetSorobanState`, `getTxCount`,
`TxGenerator::reset`, `TxGenerator::getApplySorobanSuccess`

---

### getConfigUpgradeSetKey

```
testingKeys = getContractInstanceKeysForTesting()
ASSERT: testingKeys.size() == 1
contractId = testingKeys[0].contractData().contract.contractId()
→ mTxGenerator.getConfigUpgradeSetKey(upgradeCfg, contractId)
```

REF: TxGenerator::getConfigUpgradeSetKey

---

### scheduleLoadGeneration

```
"Validate preconditions"
errorMsg = null

if mFailed:
  errorMsg = "Load generation failed..."

"Check enough unique accounts for tx rate"
closeTimeSec = expectedLedgerCloseTime (seconds)
if nTxs > nAccounts
   and (txRate * closeTimeSec) *
       MIN_UNIQUE_ACCOUNT_MULTIPLIER > nAccounts:
  errorMsg = "Tx rate too high, not enough accounts"

if cfg.isSoroban()
   and protocol < SOROBAN_PROTOCOL_VERSION:
  errorMsg = "Soroban requires protocol >= 20"

if cfg.modeInvokes():
  ASSERT: sorobanCfg.nInstances != 0
  if mContractInstanceKeys.size < nInstances
     or not mCodeKey:
    errorMsg = "must run SOROBAN_INVOKE_SETUP"
  else if nAccounts < nInstances:
    errorMsg = "must have more accounts than instances"

if mode == SOROBAN_CREATE_UPGRADE:
  if mContractInstanceKeys.size != 1
     or not mCodeKey:
    errorMsg = "must run SOROBAN_UPGRADE_SETUP"

if mode == PAY_PREGENERATED:
  if GENESIS_TEST_ACCOUNT_COUNT == 0:
    errorMsg = "requires non-zero account count"
  else if preloadedTransactionsFile is empty:
    errorMsg = "requires preloadedTransactionsFile"

if errorMsg:
  mLoadgenFail.Mark()
  reset()
  if cfg.isSorobanSetup():
    resetSorobanState()
  return

if app.state == APP_SYNCED_STATE:
  schedule generateLoad(cfg) in STEP_MSECS ms
else:
  "Application not in sync, inhibit load"
  schedule scheduleLoadGeneration(cfg) in 10 seconds
```

**Calls**: `generateLoad`, `reset`, `resetSorobanState`

---

### generateLoad

"Generate one step worth of load at target tx/s rate"

```
start(cfg)

"Finish if no more txs"
if not cfg.areTxsRemaining():
  if cfg.skipLowFeeTxs:
    waitTillCompleteWithoutChecks()
  else:
    waitTillComplete(cfg)
  return

txPerStep = getTxPerStep(
  cfg.txRate, cfg.spikeInterval, cfg.spikeSize)

now = app.timeNow()
"Clean up accounts every second"
if now != mLastSecond
   and mode != PAY_PREGENERATED:
  cleanupAccounts()

ledgerNum = lastClosedLedgerNum + 1
count = 0

for i in 0..txPerStep:
  if mAccountsAvailable is empty
     and mode != PAY_PREGENERATED:
    mLoadgenFail.Mark()
    reset()
    return

  sourceAccountId = 0
  if mode != PAY_PREGENERATED:
    sourceAccountId = getNextAvailableAccount(ledgerNum)

  "Select tx generator based on mode"
  switch mode:
    PAY:
      generateTx = paymentTransaction(...)
    SOROBAN_UPLOAD:
      generateTx = sorobanRandomWasmTransaction(...)
    SOROBAN_INVOKE_SETUP | SOROBAN_UPGRADE_SETUP:
      if sorobanCfg.nWasms != 0:
        nWasms -= 1
        generateTx = createUploadWasmTransaction(...)
      else:
        nInstances -= 1
        generateTx = createInstanceTransaction(...)
    SOROBAN_INVOKE:
      instance = mContractInstances[sourceAccountId]
      generateTx = invokeSorobanLoadTransaction(...)
    SOROBAN_CREATE_UPGRADE:
      ASSERT: mCodeKey and 1 instance key
      generateTx = invokeSorobanCreateUpgradeTransaction(...)
    MIXED_CLASSIC_SOROBAN:
      generateTx = createMixedClassicSorobanTransaction(...)
    PAY_PREGENERATED:
      generateTx = readTransactionFromFile(...)
    SOROBAN_INVOKE_APPLY_LOAD:
      generateTx = invokeSorobanLoadTransactionV2(...)

  try:
    if submitTx(cfg, generateTx):
      cfg.nTxs -= 1
  catch error:
    mFailed = true
    break

  if mFailed: break
  count += 1
  if nAccounts == 0 or not areTxsRemaining():
    break

"Log progress once per second"
if now != mLastSecond:
  logProgress(submitTimer, cfg)

mLastSecond = now
MUTATE mTotalSubmitted += count
scheduleLoadGeneration(cfg)
```

**Calls**: `start`, `getTxPerStep`, `cleanupAccounts`,
`getNextAvailableAccount`, `submitTx`,
`scheduleLoadGeneration`, `waitTillComplete`
REF: TxGenerator::paymentTransaction
REF: TxGenerator::sorobanRandomWasmTransaction
REF: TxGenerator::invokeSorobanLoadTransaction

---

### submitTx

```
(from, tx) = generateTx()

numTries = 0
while execute(tx, mode, code) != ADD_STATUS_PENDING:

  if mode != PAY_PREGENERATED
     and cfg.skipLowFeeTxs
     and (status == TRY_AGAIN_LATER
          or (status == ERROR and code == txINSUFFICIENT_FEE)):
    "Rollback seq num, skip low-fee tx"
    from.setSequenceNumber(lastSeqNum - 1)
    → false

  "No re-submission in PAY_PREGENERATED mode"
  if numTries >= TX_SUBMIT_MAX_TRIES
     or status != ADD_STATUS_ERROR
     or mode == PAY_PREGENERATED:
    mFailed = true
    → false

  "In case of bad seqnum, refresh from DB"
  maybeHandleFailedTx(tx, from, status, code)

  "Regenerate a new tx"
  (from, tx) = generateTx()

→ true
```

**Calls**: `execute`, `maybeHandleFailedTx`

---

### getNextAvailableAccount

"Select random available account, verify not pending"

```
do:
  ASSERT: mAccountsAvailable is not empty
  idx = random(0, mAccountsAvailable.size - 1)
  sourceAccountId = mAccountsAvailable[idx]
  remove from mAccountsAvailable
  ASSERT: insert into mAccountsInUse succeeds

  NOTE: "Race condition possible when network is
  overloaded — account may have been unbanned and
  re-queued. Resample in that case."

while herder.sourceAccountPending(
  findAccount(sourceAccountId, ledgerNum).publicKey)

→ sourceAccountId
```

---

### logProgress

```
remainingTxCount =
  if cfg.isSorobanSetup():
    sorobanCfg.nWasms + sorobanCfg.nInstances
  else:
    cfg.nTxs

etaSecs = remainingTxCount / max(1, applyTx.1min_rate)
etaHours = etaSecs / 3600
etaMins = (etaSecs % 3600) / 60

if cfg.isSoroban():
  log "Tx/s: {target}, {actual}. Pending: {remaining}.
       ETA: {h}h{m}m"
else:
  log "Tx/s: {target}, {tx_actual}/{op_actual}.
       Pending: {remaining}. ETA: {h}h{m}m"

mTxMetrics.report()
```

---

### createMixedClassicSorobanTransaction

```
dist = discrete_distribution(
  payWeight, sorobanUploadWeight, sorobanInvokeWeight)

switch dist(randomEngine):
  case 0:
    mLastMixedMode = PAY
    → mTxGenerator.paymentTransaction(...)
  case 1:
    mLastMixedMode = SOROBAN_UPLOAD
    → mTxGenerator.sorobanRandomWasmTransaction(...)
  case 2:
    mLastMixedMode = SOROBAN_INVOKE
    instance = mContractInstances[sourceAccountId]
    ASSERT: instance exists
    → mTxGenerator.invokeSorobanLoadTransaction(...)
  default:
    ASSERT: false
```

---

### createUploadWasmTransaction

```
wasm = if cfg.modeSetsUpInvoke():
  get_test_wasm_loadgen()
else:
  get_write_bytes()

wasmBytes = wasm.data
codeKey.type = CONTRACT_CODE
codeKey.hash = sha256(wasmBytes)

ASSERT: mCodeKey not set
mCodeKey = codeKey
mContactOverheadBytes = wasmBytes.size + 160

→ mTxGenerator.createUploadWasmTransaction(
    ledgerNum, sourceAccountId,
    wasmBytes, mCodeKey, maxFeeRate)
```

REF: TxGenerator::createUploadWasmTransaction

---

### createInstanceTransaction

```
salt = sha256("upgrade" + toString(++mNumCreateContractTransactionCalls))

txPair = mTxGenerator.createContractTransaction(
  ledgerNum, sourceAccountId, mCodeKey,
  mContactOverheadBytes, salt, maxFeeRate)

instanceLk = txPair.tx.sorobanResources()
  .footprint.readWrite.back()
mContractInstanceKeys.insert(instanceLk)

→ txPair
```

REF: TxGenerator::createContractTransaction

---

### maybeHandleFailedTx

"If txBAD_SEQ, refresh sequence number from tx queue or DB"

```
if status == ADD_STATUS_ERROR and code == txBAD_SEQ:
  txQueueSeqNum =
    if tx.isSoroban():
      herder.sorobanTxQueue.getInQueueSeqNum(pubKey)
    else:
      herder.txQueue.getInQueueSeqNum(pubKey)

  if txQueueSeqNum:
    sourceAccount.setSequenceNumber(txQueueSeqNum)
    return

  if not mTxGenerator.loadAccount(sourceAccount):
    error "Unable to reload account"
```

---

### checkSorobanStateSynced

```
"We don't care about success for SOROBAN_UPLOAD"
if not cfg.isSoroban()
   or mode == SOROBAN_UPLOAD:
  → empty list

result = []
snapshot = LedgerSnapshot(app)
for each lk in mContractInstanceKeys:
  if not snapshot.load(lk):
    result.add(lk)

if mCodeKey and not snapshot.load(mCodeKey):
  result.add(mCodeKey)

→ result
```

---

### checkAccountSynced

```
result = []
for each (id, account) in mTxGenerator.getAccounts():
  accountFromDB = copy of account
  reloadRes = mTxGenerator.loadAccount(accountFromDB)

  if not reloadRes:
    error "Account could not load, DB corrupted"

  if account.lastSeqNum != accountFromDB.lastSeqNum:
    result.add(account)

→ result
```

---

### checkMinimumSorobanSuccess

```
if not cfg.isSoroban():
  → true

nTxns = (applySorobanSuccess + applySorobanFailure)
        - preLoadgenSuccess - preLoadgenFailure

if nTxns == 0:
  → true  // avoid division by zero

nSuccessful = applySorobanSuccess - preLoadgenSuccess
→ (nSuccessful * 100) / nTxns >= minSorobanPercentSuccess
```

---

### waitTillComplete

```
if not mLoadTimer:
  mLoadTimer = new VirtualTimer

if app.runInOverlayOnlyMode:
  count = getTxCount(app, cfg.isSoroban())
  classicIsDone =
    (count - mTransactionsAppliedAtTheStart)
    == mTotalSubmitted
  sorobanIsDone = classicIsDone
else:
  classicIsDone = checkAccountSynced(app).empty()
  sorobanIsDone = checkSorobanStateSynced(app, cfg).empty()

if classicIsDone and sorobanIsDone and cfg.isDone():
  if checkMinimumSorobanSuccess(cfg):
    mLoadgenComplete.Mark()
    reset()
  else:
    "Failed minimum soroban success rate"
    emitFailure(resetSoroban=false)
  return

if not classicIsDone or not sorobanIsDone:
  if ++mWaitTillCompleteForLedgers >= TIMEOUT_NUM_LEDGERS:
    emitFailure(resetSoroban = not sorobanIsDone)
    return
  schedule waitTillComplete(cfg) after ledger close time

else:
  "No inconsistencies but not done yet — two-phase mode"
  ASSERT: cfg.isSorobanSetup()
  ASSERT: sorobanCfg.nWasms == 0  // all deployed
  cfg.nTxs = sorobanCfg.nInstances
  scheduleLoadGeneration(cfg)
```

**Calls**: `checkAccountSynced`, `checkSorobanStateSynced`,
`checkMinimumSorobanSuccess`, `emitFailure`,
`scheduleLoadGeneration`

---

### emitFailure

```
mLoadgenFail.Mark()
reset()
if resetSoroban:
  resetSorobanState()
```

---

### waitTillCompleteWithoutChecks

```
if not mLoadTimer:
  mLoadTimer = new VirtualTimer

if ++mWaitTillCompleteForLedgers
   == COMPLETION_TIMEOUT_WITHOUT_CHECKS:
  inconsistencies = checkAccountSynced(app)
  if not inconsistencies.empty():
    "Expected for high traffic due to tx queue
     limiter evictions"
  mLoadgenComplete.Mark()
  reset()
  return

schedule waitTillCompleteWithoutChecks()
  after ledger close time
```

---

### execute

```
"Record tx metrics by mode"
switch mode:
  PAY | PAY_PREGENERATED:
    mark native payment ops + bytes
  SOROBAN_UPLOAD:     mark upload txs
  SOROBAN_INVOKE_SETUP: mark setup invoke txs
  SOROBAN_UPGRADE_SETUP: mark setup upgrade txs
  SOROBAN_INVOKE:     mark invoke txs
  SOROBAN_CREATE_UPGRADE: mark create upgrade txs
  MIXED_CLASSIC_SOROBAN:
    switch mLastMixedMode:
      PAY:            mark payment ops + bytes
      SOROBAN_UPLOAD: mark upload txs
      SOROBAN_INVOKE: mark invoke txs
  SOROBAN_INVOKE_APPLY_LOAD: mark invoke txs

mark txnAttempted
mark txnBytes

isPregeneratedTx = (mode == PAY_PREGENERATED)
addResult = herder.recvTransaction(
  txf, true, isPregeneratedTx)

if addResult != ADD_STATUS_PENDING:
  if addResult == ADD_STATUS_ERROR:
    ASSERT: addResult.txResult exists
    code = addResult.txResult.getResultCode()
  mark txnRejected
else:
  overlayManager.broadcastMessage(msg, txf.fullHash)

→ addResult.code
```

**Calls**: `Herder::recvTransaction`,
`OverlayManager::broadcastMessage`

---

### readTransactionFromFile

```
ASSERT: mPreloadedTransactionsFile is open
if not readOne(txEnv):
  error "End of file, more transactions needed"

txFrame = TransactionFrameBase::makeTransactionFromWire(
  networkID, txEnv)

idx = mCurrPreloadedTransaction % cfg.nAccounts
acc = mTxGenerator.getAccount(idx + cfg.offset)
ASSERT: acc exists
acc.setSequenceNumber(txFrame.getSeqNum())
mCurrPreloadedTransaction += 1

→ (null, txFrame)
```

---

### GeneratedLoadConfig::isDone

```
→ (isLoad() and nTxs == 0) or
  (isSorobanSetup() and sorobanCfg.nInstances == 0)
```

---

### GeneratedLoadConfig::isSoroban

```
→ mode in {SOROBAN_INVOKE, SOROBAN_INVOKE_SETUP,
           SOROBAN_UPLOAD, SOROBAN_UPGRADE_SETUP,
           SOROBAN_CREATE_UPGRADE, MIXED_CLASSIC_SOROBAN,
           SOROBAN_INVOKE_APPLY_LOAD}
```

---

### GeneratedLoadConfig::isSorobanSetup

```
→ mode in {SOROBAN_INVOKE_SETUP, SOROBAN_UPGRADE_SETUP}
```

---

### GeneratedLoadConfig::isLoad

```
→ mode in {PAY, SOROBAN_UPLOAD, SOROBAN_INVOKE,
           SOROBAN_CREATE_UPGRADE, MIXED_CLASSIC_SOROBAN,
           PAY_PREGENERATED, SOROBAN_INVOKE_APPLY_LOAD}
```

---

### GeneratedLoadConfig::modeInvokes

```
→ mode in {SOROBAN_INVOKE, MIXED_CLASSIC_SOROBAN,
           SOROBAN_INVOKE_APPLY_LOAD}
```

---

### GeneratedLoadConfig::modeSetsUpInvoke

```
→ mode == SOROBAN_INVOKE_SETUP
```

---

### GeneratedLoadConfig::modeUploads

```
→ mode in {SOROBAN_UPLOAD, MIXED_CLASSIC_SOROBAN}
```

---

### GeneratedLoadConfig::copySorobanNetworkConfigToUpgradeConfig

"Copy all Soroban network config fields into upgrade config.
Only set when there is a diff between base and updated."

```
ASSERT: mode == SOROBAN_CREATE_UPGRADE

MUTATE upgradeCfg.maxContractSizeBytes =
  updated.maxContractSizeBytes
MUTATE upgradeCfg.maxContractDataKeySizeBytes =
  updated.maxContractDataKeySizeBytes
MUTATE upgradeCfg.maxContractDataEntrySizeBytes =
  updated.maxContractDataEntrySizeBytes

"Copy instruction limits"
MUTATE upgradeCfg.ledgerMaxInstructions =
  updated.ledgerMaxInstructions
MUTATE upgradeCfg.txMaxInstructions =
  updated.txMaxInstructions
MUTATE upgradeCfg.feeRatePerInstructionsIncrement =
  updated.feeRatePerInstructionsIncrement
MUTATE upgradeCfg.txMemoryLimit = updated.txMemoryLimit

if base.cpuCostParams != updated.cpuCostParams:
  upgradeCfg.cpuCostParams = updated.cpuCostParams
if base.memCostParams != updated.memCostParams:
  upgradeCfg.memCostParams = updated.memCostParams

"Copy disk/write limits"
MUTATE upgradeCfg ledger read/write entries/bytes
MUTATE upgradeCfg tx read/write entries/bytes
MUTATE upgradeCfg fee parameters

"Copy state archival settings"
MUTATE upgradeCfg TTL settings
  (maxEntryTTL, minTemporary, minPersistent,
   rent rate denominators)
MUTATE upgradeCfg eviction settings
  (maxEntriesToArchive, scanSize, startLevel)
MUTATE upgradeCfg window sample settings
MUTATE upgradeCfg rent fee tiers

"Copy consensus timing settings"
MUTATE upgradeCfg.ledgerMaxDependentTxClusters
MUTATE upgradeCfg timing parameters
  (target close time, nomination/ballot timeouts)
```

---

### GeneratedLoadConfig factory functions

### createSorobanInvokeSetupLoad

```
cfg.mode = SOROBAN_INVOKE_SETUP
cfg.nAccounts = nAccounts
cfg.sorobanConfig.nInstances = nInstances
cfg.txRate = txRate
→ cfg
```

---

### createSorobanUpgradeSetupLoad

```
cfg.mode = SOROBAN_UPGRADE_SETUP
cfg.nAccounts = 1
cfg.sorobanConfig.nInstances = 1
cfg.txRate = 1
→ cfg
```

---

### txLoad

```
cfg.mode = mode
cfg.nAccounts = nAccounts
cfg.nTxs = nTxs
cfg.txRate = txRate
cfg.offset = offset
cfg.maxGeneratedFeeRate = maxFee
→ cfg
```

---

### pregeneratedTxLoad

```
cfg.mode = PAY_PREGENERATED
cfg.nAccounts = nAccounts
cfg.nTxs = nTxs
cfg.txRate = txRate
cfg.offset = offset
cfg.preloadedTransactionsFile = file
cfg.skipLowFeeTxs = false
→ cfg
```

---

### Config accessors (getMutSorobanConfig, getSorobanConfig, etc.)

```
getMutSorobanConfig:
  ASSERT: isSoroban() and mode != SOROBAN_UPLOAD
  → sorobanConfig (mutable)

getSorobanConfig:
  ASSERT: isSoroban() and mode != SOROBAN_UPLOAD
  → sorobanConfig (const)

getMutSorobanUpgradeConfig:
  ASSERT: mode == SOROBAN_CREATE_UPGRADE
  → sorobanUpgradeConfig (mutable)

getSorobanUpgradeConfig:
  ASSERT: mode == SOROBAN_CREATE_UPGRADE
  → sorobanUpgradeConfig (const)

getMutMixClassicSorobanConfig:
  ASSERT: mode == MIXED_CLASSIC_SOROBAN
  → mixClassicSorobanConfig (mutable)

getMixClassicSorobanConfig:
  ASSERT: mode == MIXED_CLASSIC_SOROBAN
  → mixClassicSorobanConfig (const)

getMinSorobanPercentSuccess:
  ASSERT: isSoroban()
  → mMinSorobanPercentSuccess

setMinSorobanPercentSuccess:
  ASSERT: isSoroban()
  GUARD percent > 100 → error "must be <= 100"
  MUTATE mMinSorobanPercentSuccess = percent
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1450  | ~520       |
| Functions     | 38     | 38         |
