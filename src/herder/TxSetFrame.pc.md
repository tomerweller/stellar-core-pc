## Pseudocode: stellar-core/src/herder/TxSetFrame.cpp

Transaction set framing: wire-format parsing, validation, construction,
surge pricing application, and apply-order sorting for both legacy
(pre-Soroban) and generalized (v1) transaction sets. Supports sequential
(Classic) and parallel (Soroban) execution phases.

---

### Helper: getTxSetPhaseName

```
switch phase:
  CLASSIC → "classic"
  SOROBAN → "soroban"
  default → error
```

---

### Helper: validateSequentialPhaseXDRStructure

"Validate ordering and uniqueness of v0 components in a sequential phase."

```
GUARD components not sorted by baseFee
  (nullopt < any value)                  → false

GUARD adjacent components share same baseFee
  (both nullopt or both equal)           → false

for each component in phase.v0Components:
  GUARD component.txs is empty           → false

→ true
```

---

### Helper: validateParallelComponent

```
for each stage in component.executionStages:
  GUARD stage is empty                   → false
  for each cluster in stage:
    GUARD cluster is empty               → false
→ true
```

---

### Helper: validateTxSetXDRStructure

```
CONST MAX_PHASE = 1

GUARD txSet.v() != 1                     → false
GUARD phases.size() != PHASE_COUNT (2)   → false

for each phase (phaseId = 0..1):
  GUARD phase.v() > MAX_PHASE            → false

  if phase.v() == 1:
    GUARD phaseId != SOROBAN             → false
    GUARD !validateParallelComponent(
      phase.parallelTxsComponent())      → false
  else:
    GUARD !validateSequentialPhaseXDRStructure(
      phase)                             → false

→ true
```

---

### Helper: ApplyTxSorter

"We want to XOR the tx hash with the set hash.
This way people can't predict the order that txs will be applied in"

```
struct ApplyTxSorter:
  mSetHash = Hash

  operator()(tx1, tx2):
    "need to use the hash of whole tx here since multiple txs
    could have the same Contents"
    → lessThanXored(tx1.fullHash, tx2.fullHash, mSetHash)
```

---

### Helper: computeNonGeneralizedTxSetContentsHash

```
hasher = SHA256()
hasher.add(xdrTxSet.previousLedgerHash)
for each tx in xdrTxSet.txs:
  hasher.add(xdr_to_opaque(tx))
→ hasher.finish()
```

---

### Helper: computePerOpFee

"Note: Soroban txs also use this functionality for simplicity,
as it's a no-op (all Soroban txs have 1 op max)"

```
@version(≥SOROBAN_PROTOCOL_VERSION):
  rounding = ROUND_DOWN
@version(<SOROBAN_PROTOCOL_VERSION):
  rounding = ROUND_UP

txOps = tx.getNumOperations()
→ bigDivideOrThrow(tx.inclusionFee, 1, txOps, rounding)
```

---

### Helper: transactionsToTransactionSetXDR

```
sortedTxs = sortTxsInHashOrder(txs)
    REF: TxSetUtils::sortTxsInHashOrder
for each tx in sortedTxs:
  txSet.txs[n] = tx.envelope
txSet.previousLedgerHash = previousLedgerHash
```

---

### Helper: sequentialPhaseToXdr

```
xdrPhase.v(0)

count txs per unique baseFee → feeTxCount
reserve one component per unique baseFee

for each (fee, txCount) in feeTxCount:
  create component TXSET_COMP_TXS_MAYBE_DISCOUNTED_FEE
  if fee exists:
    component.baseFee = fee
  componentPerBid[fee] = &component.txs

sortedTxs = sortTxsInHashOrder(txs)
    REF: TxSetUtils::sortTxsInHashOrder
for each tx in sortedTxs:
  append tx.envelope to componentPerBid[inclusionFeeMap[tx]]
```

---

### Helper: parallelPhaseToXdr

```
xdrPhase.v(1)

baseFee = first entry in inclusionFeeMap (if non-empty)
"We currently don't support multi-component parallel
perPhaseTxs, so make sure all txs have the same base fee."
ASSERT: all fees in inclusionFeeMap == baseFee

component = xdrPhase.parallelTxsComponent()
if baseFee exists:
  component.baseFee = baseFee

sortedTxs = sortParallelTxsInHashOrder(stages)
    REF: TxSetUtils::sortParallelTxsInHashOrder
for each stage in sortedTxs:
  for each cluster in stage:
    for each tx in cluster:
      append tx.envelope to xdrCluster
```

---

### Helper: transactionsToGeneralizedTransactionSetXDR

```
generalizedTxSet.v(1)
generalizedTxSet.previousLedgerHash = previousLedgerHash
for each phase in phases:
  phase.toXDR(generalizedTxSet.phases[i])
```

---

### sortedForApplySequential

```
txQueues = buildAccountTxQueues(txs)
    REF: TxSetUtils::buildAccountTxQueues

"build txBatches: i-th element contains each i-th transaction
for accounts with a transaction in the transaction set"
while txQueues not empty:
  batch = new batch
  for each queue in txQueues:
    add queue.topTx to batch
    pop top tx from queue
    if queue empty: remove it
  append batch to txBatches

for each batch:
  "randomize each batch using the hash of the transaction set
  as a way to randomize even more"
  sort batch using ApplyTxSorter(txSetHash)
  append all txs from batch to retList

→ retList
```

---

### sortedForApplyParallel

```
sortedStages = copy of stages
sorter = ApplyTxSorter(txSetHash)

for each stage in sortedStages:
  for each cluster in stage:
    sort cluster using sorter
  "There is no need to shuffle clusters in the stage, as they
  are independent, so the apply order doesn't matter even if
  the clusters are being applied sequentially."

sort stages by first tx in first cluster using sorter
  ASSERT: each stage and its first cluster are non-empty

→ sortedStages
```

---

### Helper: addWireTxsToList

```
for each env in xdrTxs:
  tx = makeTransactionFromWire(networkID, env)
      REF: TransactionFrameBase::makeTransactionFromWire
  GUARD !tx.XDRProvidesValidFee()        → false
  append tx to txList

GUARD new segment not sorted by hash     → false
→ true
```

---

### Helper: computeLaneBaseFee

```
laneBaseFee = [ledgerHeader.baseFee] * numLanes
minBaseFee = min(lowestLaneFee)

for each lane:
  "If generic lane is full, then any transaction had to compete
  with not included transactions"
  if hadTxNotFittingLane[GENERIC_LANE]:
    laneBaseFee[lane] = minBaseFee

  "If limited lane is full, then the transactions in this lane
  also had to compete with each other"
  if lane != GENERIC_LANE
     and hadTxNotFittingLane[lane]:
    laneBaseFee[lane] = lowestLaneFee[lane]

→ laneBaseFee
```

---

### Helper: createSurgePricingLaneConfig

```
ASSERT: threadIsMain()
ASSERT: !app.getLedgerManager().isApplying()

if phase == CLASSIC:
  maxOps = Resource(lastMaxTxSetSizeOps, classicByteAllowance)
  if MAX_DEX_TX_OPERATIONS_IN_TX_SET configured:
    "DEX operations limit implies that DEX transactions should
    compete with each other in a separate fee lane"
    dexOpsLimit = Resource(dexLimit, MAX_CLASSIC_BYTE_ALLOWANCE)
  → DexLimitingLaneConfig(maxOps, dexOpsLimit)
      REF: DexLimitingLaneConfig

else (SOROBAN):
  limits = maxLedgerResources(isSoroban=true)
      REF: LedgerManager::maxLedgerResources
  @version(≥PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION):
    "instructions are accounted for by the build logic,
    not by the surge pricing config"
    limits.INSTRUCTIONS = INT64_MAX

  byteLimit = min(sorobanByteAllowance,
                  limits.TX_BYTE_SIZE)
  limits.TX_BYTE_SIZE = byteLimit
  → SorobanGenericLaneConfig(limits)
      REF: SorobanGenericLaneConfig
```

---

### Helper: buildSurgePricedSequentialPhase

```
→ SurgePricingPriorityQueue::getMostTopTxsWithinLimits(
    txs, surgePricingLaneConfig,
    hadTxNotFittingLane, ledgerVersion)
    REF: SurgePricingPriorityQueue::getMostTopTxsWithinLimits
```

---

### applySurgePricing

```
surgePricingLaneConfig = createSurgePricingLaneConfig(phase, app)

isParallelSoroban = (phase == SOROBAN)
  and @version(≥PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION)

if isParallelSoroban:
  includedTxs = buildSurgePricedParallelSorobanPhase(
    txs, config, sorobanNetworkConfig,
    surgePricingLaneConfig, hadTxNotFittingLane,
    ledgerVersion)
    REF: buildSurgePricedParallelSorobanPhase
else:
  includedTxs = buildSurgePricedSequentialPhase(
    txs, surgePricingLaneConfig,
    hadTxNotFittingLane, ledgerVersion)

"Compute per-lane lowest fee among included txs"
for each tx in includedTxs:
  lane = surgePricingLaneConfig.getLane(tx)
  perOpFee = computePerOpFee(tx, ledgerVersion)
  lowestLaneFee[lane] = min(lowestLaneFee[lane], perOpFee)

laneBaseFee = computeLaneBaseFee(phase, lclHeader,
  surgePricingLaneConfig, lowestLaneFee,
  hadTxNotFittingLane)

"Assign each tx its lane's base fee"
for each tx in includedTxs:
  inclusionFeeMap[tx] =
    laneBaseFee[surgePricingLaneConfig.getLane(tx)]

→ (includedTxs, inclusionFeeMap)
```

---

### Helper: countOps

```
→ sum of tx.getNumOperations() for all txs
```

---

### Helper: computeBaseFeeForLegacyTxSet

```
lowestBaseFee = min per-op fee across all txs
baseFee = lclHeader.baseFee

@version(≥11):
  surgeOpsCutoff = max(0, maxTxSetSize - MAX_OPS_PER_TX)
  if countOps(txs) > surgeOpsCutoff:
    baseFee = lowestBaseFee

→ baseFee
```

---

### Helper: checkFeeMap

```
for each (tx, fee) in feeMap:
  if fee is nullopt: continue
  GUARD fee < lclHeader.baseFee          → false
  GUARD tx.inclusionFee <
    getMinInclusionFee(tx, lclHeader, fee)
      REF: getMinInclusionFee           → false
→ true
```

---

### TxSetXDRFrame::TxSetXDRFrame (TransactionSet)

```
mXDRTxSet = xdrTxSet
mEncodedSize = xdr_argpack_size(xdrTxSet)
mHash = computeNonGeneralizedTxSetContentsHash(xdrTxSet)
```

---

### TxSetXDRFrame::TxSetXDRFrame (GeneralizedTransactionSet)

```
mXDRTxSet = xdrTxSet
mEncodedSize = xdr_argpack_size(xdrTxSet)
mHash = xdrSha256(xdrTxSet)
```

---

### TxSetXDRFrame::makeFromWire (TransactionSet)

```
→ new TxSetXDRFrame(xdrTxSet)
```

---

### TxSetXDRFrame::makeFromWire (GeneralizedTransactionSet)

```
→ new TxSetXDRFrame(xdrTxSet)
```

---

### TxSetXDRFrame::makeFromStoredTxSet

```
if storedSet.v() == 0:
  → makeFromWire(storedSet.txSet())
→ makeFromWire(storedSet.generalizedTxSet())
```

---

### makeTxSetFromTransactions (without invalidTxs out-param)

```
→ delegate to makeTxSetFromTransactions(
    txPhases, app, lowerBound, upperBound,
    invalidTxs=[empty])
```

---

### makeTxSetFromTransactions (with invalidTxs out-param)

```
ASSERT: threadIsMain()
ASSERT: !app.isApplying()
ASSERT: txPhases.size() == invalidTxs.size()
ASSERT: txPhases.size() <= PHASE_COUNT

for each phase i:
  GUARD not all txs match expected type
    (Soroban for phase 1, Classic for phase 0) → error

  validatedTxs = trimInvalid(phaseTxs, app,
    lowerBound, upperBound, invalid)
    REF: TxSetUtils::trimInvalid

  (includedTxs, inclusionFeeMap) =
    applySurgePricing(phaseType, validatedTxs, app)

  create TxSetPhaseFrame from includedTxs
  append to validatedPhases

"Preliminary applicable frame - we don't know the
contents hash yet"
preliminaryFrame = ApplicableTxSetFrame(
  app, lclHeader, validatedPhases, nullopt)

"Do the roundtrip through XDR to ensure we never build
an incorrect tx set for nomination."
outputTxSet = preliminaryFrame.toWireTxSetFrame()
outputApplicable = outputTxSet.prepareForApply(app, lclHeader)

GUARD outputApplicable is null           → error

"Make sure no transactions were lost during the roundtrip"
GUARD phase count mismatch               → error
GUARD tx count mismatch in any phase     → error

valid = outputApplicable.checkValidInternal(
  app, lowerBound, upperBound, txsAreValidated=true)
GUARD !valid                             → error

→ (outputTxSet, outputApplicable)
```

---

### TxSetXDRFrame::makeEmpty

```
@version(≥SOROBAN_PROTOCOL_VERSION):
  @version(≥PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION):
    isParallelSoroban = true
  @version(<PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION):
    isParallelSoroban = false

  emptyPhases = [
    makeEmpty(CLASSIC, parallel=false),
    makeEmpty(SOROBAN, parallel=isParallelSoroban)
  ]
  serialize to GeneralizedTransactionSet
  → makeFromWire(generalizedTxSet)

@version(<SOROBAN_PROTOCOL_VERSION):
  serialize empty list to TransactionSet
  → makeFromWire(txSet)
```

---

### TxSetXDRFrame::makeFromHistoryTransactions

```
txSet = transactionsToTransactionSetXDR(txs, prevHash)
→ makeFromWire(txSet)
```

---

### TxSetXDRFrame::prepareForApply

```
if isGeneralizedTxSet():
  GUARD !validateTxSetXDRStructure(xdrTxSet) → null

  for each xdrPhase:
    maybePhase = TxSetPhaseFrame::makeFromWire(
      phaseId, networkID, xdrPhase)
    GUARD maybePhase is nullopt              → null
    append to phaseFrames
else:
  maybePhase = TxSetPhaseFrame::makeFromWireLegacy(
    lclHeader, networkID, xdrTxSet.txs)
  GUARD maybePhase is nullopt                → null
  append to phaseFrames

→ new ApplicableTxSetFrame(app, isGeneralized,
    previousLedgerHash, phaseFrames, mHash)
```

---

### TxSetXDRFrame::isGeneralizedTxSet

```
→ mXDRTxSet holds GeneralizedTransactionSet variant
```

---

### TxSetXDRFrame::getContentsHash

```
→ mHash
```

---

### TxSetXDRFrame::previousLedgerHash

```
if isGeneralizedTxSet():
  → generalizedTxSet.v1TxSet().previousLedgerHash
→ txSet.previousLedgerHash
```

---

### TxSetXDRFrame::sizeTxTotal

```
if isGeneralizedTxSet():
  for each phase:
    if phase.v() == 0:
      sum component.txs.size()
    if phase.v() == 1:
      sum cluster.size() across stages
  → totalSize
else:
  → txSet.txs.size()
```

---

### TxSetXDRFrame::sizeOpTotalForLogging

```
accumulateTxsFn = count ops per envelope type:
  TX_V0: tx.v0().tx.operations.size()
  TX:    tx.v1().tx.operations.size()
  FEE_BUMP: 1 + innerTx.operations.size()

if isGeneralizedTxSet():
  for each phase:
    if phase.v() == 0:
      accumulate over component txs
    if phase.v() == 1:
      accumulate over stage/cluster txs
else:
  accumulate over txSet.txs

→ totalSize
```

---

### TxSetXDRFrame::createTransactionFrames

```
if isGeneralizedTxSet():
  for each phase:
    if phase.v() == 0:
      for each component → for each tx:
        append makeTransactionFromWire(networkID, tx)
            REF: TransactionFrameBase::makeTransactionFromWire
    if phase.v() == 1:
      for each stage → cluster → tx:
        append makeTransactionFromWire(networkID, tx)
else:
  for each tx in txSet.txs:
    append makeTransactionFromWire(networkID, tx)

→ phaseTxs
```

---

### TxSetXDRFrame::encodedSize

```
→ mEncodedSize
```

---

### TxSetXDRFrame::toXDR (TransactionSet)

```
ASSERT: !isGeneralizedTxSet()
txSet = mXDRTxSet (TransactionSet variant)
```

---

### TxSetXDRFrame::toXDR (GeneralizedTransactionSet)

```
ASSERT: isGeneralizedTxSet()
txSet = mXDRTxSet (GeneralizedTransactionSet variant)
```

---

### TxSetXDRFrame::storeXDR

```
if isGeneralizedTxSet():
  storedSet.v(1)
  storedSet.generalizedTxSet() = mXDRTxSet
else:
  storedSet.v(0)
  storedSet.txSet() = mXDRTxSet
```

---

### TxSetPhaseFrame::Iterator (constructor, operators)

```
Iterator(stages, stageIndex):
  mStages = stages
  mStageIndex = stageIndex
  mClusterIndex = 0
  mTxIndex = 0

operator*():
  → mStages[mStageIndex][mClusterIndex][mTxIndex]

operator++():
  advance mTxIndex
  if mTxIndex >= cluster.size():
    mTxIndex = 0, advance mClusterIndex
    if mClusterIndex >= stage.size():
      mClusterIndex = 0, advance mStageIndex
  → self

operator==():
  → same stageIndex, clusterIndex, txIndex,
    and same stages pointer
```

---

### TxSetPhaseFrame::makeFromWire

```
inclusionFeeMap = new map

switch xdrPhase.v():
  case 0 (sequential):
    for each component in v0Components:
      baseFee = component.baseFee (or nullopt)
      GUARD !addWireTxsToList(networkID,
        component.txs, txList)           → nullopt
      assign baseFee to all new txs in inclusionFeeMap
    → TxSetPhaseFrame(phase, txList, inclusionFeeMap)

  case 1 (parallel):
    baseFee = parallelTxsComponent.baseFee (or nullopt)
    for each xdrStage:
      for each xdrCluster:
        for each env:
          tx = makeTransactionFromWire(networkID, env)
              REF: TransactionFrameBase::makeTransactionFromWire
          GUARD !tx.XDRProvidesValidFee()  → nullopt
          inclusionFeeMap[tx] = baseFee
        GUARD cluster not sorted by hash   → nullopt
      GUARD stage clusters not sorted
        by first tx hash                   → nullopt
    GUARD stages not sorted
      by first cluster's first tx hash     → nullopt
    → TxSetPhaseFrame(phase, stages, inclusionFeeMap)

  default:
    ASSERT: false (unreachable)
```

---

### TxSetPhaseFrame::makeFromWireLegacy

```
GUARD !addWireTxsToList(networkID,
  xdrTxs, txList)                        → nullopt

baseFee = computeBaseFeeForLegacyTxSet(lclHeader, txList)
for each tx in txList:
  inclusionFeeMap[tx] = baseFee

→ TxSetPhaseFrame(CLASSIC, txList, inclusionFeeMap)
```

---

### TxSetPhaseFrame::makeEmpty

```
if isParallel:
  → TxSetPhaseFrame(phase, TxStageFrameList{}, emptyMap)
→ TxSetPhaseFrame(phase, TxFrameList{}, emptyMap)
```

---

### TxSetPhaseFrame constructors

```
TxSetPhaseFrame(phase, TxFrameList txs, inclusionFeeMap):
  mIsParallel = false
  if txs not empty:
    mStages = [[txs]]  "wrap in single stage, single cluster"

TxSetPhaseFrame(phase, TxStageFrameList txs, inclusionFeeMap):
  mIsParallel = true
  mStages = txs
```

---

### TxSetPhaseFrame::begin / end

```
begin() → Iterator(mStages, 0)
end()   → Iterator(mStages, mStages.size())
```

---

### TxSetPhaseFrame::sizeTx

```
→ distance(begin(), end())
```

---

### TxSetPhaseFrame::sizeOp

```
→ sum of tx.getNumOperations() for all txs
```

---

### TxSetPhaseFrame::size

```
switch mPhase:
  CLASSIC:
    @version(≥11): → sizeOp()
    @version(<11): → sizeTx()
  SOROBAN:
    → sizeOp()
```

---

### TxSetPhaseFrame::empty

```
→ sizeTx() == 0
```

---

### TxSetPhaseFrame::isParallel

```
→ mIsParallel
```

---

### TxSetPhaseFrame::getParallelStages

```
ASSERT: isParallel()
→ mStages
```

---

### TxSetPhaseFrame::getSequentialTxs

```
ASSERT: !isParallel()
if mStages empty:
  → empty list
→ mStages[0][0]
```

---

### TxSetPhaseFrame::toXDR

```
if isParallel():
  parallelPhaseToXdr(mStages, inclusionFeeMap, xdrPhase)
else:
  sequentialPhaseToXdr(getSequentialTxs(),
    inclusionFeeMap, xdrPhase)
```

---

### TxSetPhaseFrame::getInclusionFeeMap

```
→ *mInclusionFeeMap
```

---

### TxSetPhaseFrame::sortedForApply

```
if isParallel():
  → TxSetPhaseFrame(mPhase,
      sortedForApplyParallel(mStages, txSetHash),
      mInclusionFeeMap)
else:
  → TxSetPhaseFrame(mPhase,
      sortedForApplySequential(getSequentialTxs(), txSetHash),
      mInclusionFeeMap)
```

---

### TxSetPhaseFrame::checkValid

```
GUARD !checkFeeMap(inclusionFeeMap, lcl.header)
                                         → false

"Ensure that the phase contains only the transactions
of expected kind (Soroban or classic)."
for each tx in phase:
  GUARD tx.isSoroban() != isSoroban      → false

if isSoroban:
  GUARD !checkValidSoroban(
    lclHeader, sorobanConfig)            → false
else:
  GUARD !checkValidClassic(lclHeader)    → false

if txsAreValidated:
  → true

→ txsAreValid(app, lowerBound, upperBound)
```

---

### TxSetPhaseFrame::checkValidClassic

```
GUARD isParallel()
  "classic phase can't be parallel"      → false

GUARD size(lclHeader) > maxTxSetSize
  "too many classic txs"                 → false

→ true
```

---

### TxSetPhaseFrame::checkValidSoroban

```
needParallel = @version(≥PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION)
GUARD isParallel() != needParallel
  "Soroban phase parallel support does
  not match the current protocol"        → false

totalResources = getTotalResources(ledgerVersion)
GUARD totalResources is nullopt
  "total Soroban resources overflow"     → false

maxResources = sorobanConfig.maxLedgerResources()
@version(≥PARALLEL_SOROBAN_PHASE_PROTOCOL_VERSION):
  "instruction limit validation is more complex
  for parallel phase"
  maxResources.INSTRUCTIONS = INT64_MAX

GUARD anyGreater(totalResources, maxResources)
  "needed resources exceed ledger limits" → false

if !isParallel():
  → true

stages = getParallelStages()

"Verify that number of clusters is not exceeded per stage"
for each stage in stages:
  GUARD stage.size() >
    sorobanConfig.ledgerMaxDependentTxClusters()
                                         → false

"Verify that 'sequential' instructions don't exceed the
ledger-wide limit.
Every stage may have multiple clusters and its runtime is
considered to be bounded by the slowest cluster."
totalInstructions = 0
for each stage:
  stageInstructions = 0
  for each cluster:
    clusterInstructions = 0
    for each tx:
      GUARD clusterInstructions + tx.instructions
        overflows int64                  → false
      clusterInstructions += tx.sorobanResources().instructions
    stageInstructions = max(stageInstructions,
                            clusterInstructions)
  GUARD totalInstructions + stageInstructions
    overflows int64                      → false
  totalInstructions += stageInstructions

GUARD totalInstructions >
  sorobanConfig.ledgerMaxInstructions()  → false

"Verify that there are no read-write conflicts between
clusters within every stage."
for each stage:
  stageReadOnlyKeys = {}
  stageReadWriteKeys = {}
  for each cluster:
    for each tx:
      for each key in footprint.readOnly:
        GUARD key in stageReadWriteKeys
          "cluster footprint conflicts"  → false
        collect as clusterReadOnlyKey
      for each key in footprint.readWrite:
        GUARD key in stageReadOnlyKeys
          or key in stageReadWriteKeys
          "cluster footprint conflicts"  → false
        collect as clusterReadWriteKey
    merge clusterReadOnlyKeys into stageReadOnlyKeys
    merge clusterReadWriteKeys into stageReadWriteKeys

→ true
```

---

### TxSetPhaseFrame::txsAreValid

"This assumes that the overall phase structure validation has
already been done, specifically that there are no transactions
that belong to the same source account."

```
"This is done so minSeqLedgerGap is validated against the next
ledgerSeq, which is what will be used at apply time"
ls = LedgerSnapshot(app)
ls.ledgerSeq = lastClosedLedgerNum + 1

for each tx in phase:
  txResult = tx.checkValid(app, ls, 0,
    lowerBound, upperBound, diagnostics=disabled)
      REF: TransactionFrameBase::checkValid
  GUARD !txResult.isSuccess()            → false

→ true
```

---

### TxSetPhaseFrame::getTotalResources

```
total = emptyResource (Soroban or Classic)
for each tx in phase:
  resources = tx.getResources(
    useByteLimitInClassic=false, ledgerVersion)
  if total.canAdd(resources):
    total += resources
  else:
    → nullopt
→ total
```

---

### ApplicableTxSetFrame constructors

```
ApplicableTxSetFrame(app, isGeneralized, prevHash,
                     phases, contentsHash):
  mIsGeneralized = isGeneralized
  mPreviousLedgerHash = previousLedgerHash
  mPhases = phases
  mContentsHash = contentsHash
  "When applying in the background, the same check is
  performed in closeLedger already"
  if threadIsMain():
    ASSERT: previousLedgerHash == lcl.hash

ApplicableTxSetFrame(app, lclHeader, phases, contentsHash):
  → delegate with isGeneralized =
      @version(≥SOROBAN_PROTOCOL_VERSION)
```

---

### ApplicableTxSetFrame::getContentsHash

```
ASSERT: mContentsHash has value
→ *mContentsHash
```

---

### ApplicableTxSetFrame::getPhase

```
ASSERT: phase index < mPhases.size()
→ mPhases[phase]
```

---

### ApplicableTxSetFrame::getPhases

```
→ mPhases
```

---

### ApplicableTxSetFrame::getPhasesInApplyOrder

```
if mApplyOrderPhases is empty:
  for each phase in mPhases:
    append phase.sortedForApply(getContentsHash())
→ mApplyOrderPhases
```

---

### ApplicableTxSetFrame::checkValid

```
"For public-facing methods, always do full validation"
→ checkValidInternal(app, lowerBound, upperBound,
    txsAreValidated=false)
```

---

### ApplicableTxSetFrame::checkValidInternal

"need to make sure every account that is submitting a tx has
enough to pay the fees of all the tx it has submitted in this
set; check seq num"

```
ASSERT: threadIsMain()

GUARD lcl.hash != mPreviousLedgerHash   → false

needGeneralized =
  @version(≥SOROBAN_PROTOCOL_VERSION)
GUARD needGeneralized != isGeneralizedTxSet()
                                         → false

if isGeneralizedTxSet():
  ASSERT: mPhases.size() == PHASE_COUNT
else:
  ASSERT: mPhases.size() == 1

if needGeneralized:
  "Ensure the tx set does not contain multiple txs
  per source account"
  seenAccounts = {}
  for each phase → for each tx:
    GUARD tx.sourceID already in seenAccounts
      "multiple txs per source account"  → false

for each phase:
  GUARD !phase.checkValid(app, lowerBound,
    upperBound, txsAreValidated)         → false

→ true
```

---

### ApplicableTxSetFrame::size

```
if phaseType specified:
  → mPhases[phaseType].size(lh)
→ sum of phase.size(lh) for all phases
```

---

### ApplicableTxSetFrame::sizeOp

```
→ mPhases[phase].sizeOp()
```

---

### ApplicableTxSetFrame::sizeOpTotal

```
→ sum of phase.sizeOp() for all phases
```

---

### ApplicableTxSetFrame::sizeTx

```
→ mPhases[phase].sizeTx()
```

---

### ApplicableTxSetFrame::sizeTxTotal

```
→ sum of phase.sizeTx() for all phases
```

---

### ApplicableTxSetFrame::getTxBaseFee

```
for each phase:
  if tx found in phase.inclusionFeeMap:
    → fee
→ error "Transaction not found in tx set"
```

---

### ApplicableTxSetFrame::getTotalFees

```
total = 0
for each phase → for each tx:
  total += tx.getFee(lh, getTxBaseFee(tx), true)
→ total
```

---

### ApplicableTxSetFrame::getTotalInclusionFees

```
total = 0
for each phase → for each tx:
  total += tx.getInclusionFee()
→ total
```

---

### ApplicableTxSetFrame::summary

```
if empty: → "empty tx set"

if !isGeneralizedTxSet():
  → "txs:{sizeTxTotal}, ops:{sizeOpTotal},
     base_fee:{first fee in classic phase map}"

for each phase:
  group txs by fee → componentStats(txCount, opCount)
  format as "{discounted txs:N, ops:N, base_fee:N}"
  or "{non-discounted txs:N, ops:N}"
→ "{phase_name} phase: {components}"
```

---

### ApplicableTxSetFrame::toXDR (TransactionSet)

```
ASSERT: !isGeneralizedTxSet()
ASSERT: mPhases.size() == 1
transactionsToTransactionSetXDR(
  mPhases[0].getSequentialTxs(),
  mPreviousLedgerHash, txSet)
```

---

### ApplicableTxSetFrame::toXDR (GeneralizedTransactionSet)

```
ASSERT: isGeneralizedTxSet()
ASSERT: mPhases.size() <= PHASE_COUNT
transactionsToGeneralizedTransactionSetXDR(
  mPhases, mPreviousLedgerHash, generalizedTxSet)
```

---

### ApplicableTxSetFrame::toWireTxSetFrame

```
if mIsGeneralized:
  serialize to GeneralizedTransactionSet
  → TxSetXDRFrame::makeFromWire(xdrTxSet)
else:
  serialize to TransactionSet
  → TxSetXDRFrame::makeFromWire(xdrTxSet)
```

---

### ApplicableTxSetFrame::isGeneralizedTxSet

```
→ mIsGeneralized
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~2100  | ~550       |
| Functions     | 55     | 55         |
