## Pseudocode: stellar-core/src/herder/ParallelTxSetBuilder.cpp

Builds parallel Soroban transaction phases by partitioning
transactions into stages with conflict-aware cluster bin-packing,
optimizing for fee-maximizing stage count selection.

### Internal: ParallelPartitionConfig

```
CONST mStageCount          // from parameter
CONST mClustersPerStage    // ledgerMaxDependentTxClusters
CONST mInstructionsPerCluster =
  ledgerMaxInstructions / stageCount

instructionsPerStage():
  → mInstructionsPerCluster * mClustersPerStage
```

### Internal: BuilderTx

```
BuilderTx(txId, tx):
  mId = txId
  mInstructions = tx.sorobanResources.instructions
  mConflictTxs = empty BitSet
```

### Internal: Cluster

```
Cluster(tx):
  mInstructions = tx.mInstructions
  mConflictTxs = copy of tx.mConflictTxs
  mTxIds = { tx.mId }

merge(other):
  mInstructions += other.mInstructions
  mConflictTxs |= other.mConflictTxs
  mTxIds |= other.mTxIds
```

### Stage::tryAdd

```
tryAdd(tx):
  GUARD mInstructions + tx.mInstructions
    > instructionsPerStage() → false

  conflicting = getConflictingClusters(tx)
  newClusters = createNewClusters(tx, conflicting)
  GUARD newClusters is null → false
    NOTE: "merged cluster too large"

  if inPlaceBinPacking(newClusters.last,
      conflicting):
    mClusters = newClusters
    mInstructions += tx.mInstructions
    → true

  "Optimization: in-place is first-fit (1.7x approx).
   Full packing is first-fit-decreasing (11/9x).
   Only try full rebuild once for no-conflict case."
  if conflicting is empty:
    if mTriedCompactingBinPacking:
      → false
    mTriedCompactingBinPacking = true

  newPacking = binPacking(newClusters, binInsns)
  GUARD newPacking is null → false

  mClusters = newClusters
  mBinPacking = newPacking
  mBinInstructions = binInsns
  mInstructions += tx.mInstructions
  → true
```

**Calls**: [Stage::getConflictingClusters](#stagegetconflictingclusters), [Stage::createNewClusters](#stagecreatenewclusters), [Stage::inPlaceBinPacking](#stageinplacebinpacking), [Stage::binPacking](#stagebinpacking)

### Stage::getConflictingClusters

```
getConflictingClusters(tx):
  result = {}
  for each cluster in mClusters:
    if cluster.conflictTxs contains tx.mId:
      add cluster to result
  → result
```

### Stage::createNewClusters

```
createNewClusters(tx, txConflicts):
  newInsns = tx.mInstructions
  for each cluster in txConflicts:
    newInsns += cluster.mInstructions

  GUARD newInsns > mInstructionsPerCluster
      → null

  newCluster = Cluster(tx)
  for each cluster in txConflicts:
    newCluster.merge(cluster)

  newClusters = [non-conflicting clusters]
    + [newCluster]
  → newClusters
```

### Stage::inPlaceBinPacking

```
inPlaceBinPacking(newCluster, clustersToRemove):
  "Remove merged clusters from their bins"
  for each cluster in clustersToRemove:
    binInsns[cluster.binId] -= cluster.insns
    binPacking[cluster.binId] -= cluster.txIds

  for each binId in [0, clustersPerStage):
    if binInsns[binId] + newCluster.insns
        <= mInstructionsPerCluster:
      binInsns[binId] += newCluster.insns
      binPacking[binId] |= newCluster.txIds
      newCluster.binId = binId
      → true

  "Revert if couldn't fit"
  for each cluster in clustersToRemove:
    binInsns[cluster.binId] += cluster.insns
    binPacking[cluster.binId] |= cluster.txIds
  → false
```

### Stage::binPacking

"First-fit-decreasing bin packing heuristic
 (~11/9 approximation ratio)"

```
binPacking(clusters, binInsns):
  sort clusters by instructions descending
  bins = array of binCount empty BitSets
  binInsns = array of binCount zeros

  for each cluster in clusters:
    packed = false
    for each bin in bins:
      if binInsns[bin] + cluster.insns
          <= mInstructionsPerCluster:
        binInsns[bin] += cluster.insns
        bins[bin] |= cluster.txIds
        cluster.binId = bin
        packed = true
        break
    GUARD not packed → null

  → bins
```

### Stage::visitAllTransactions

```
visitAllTransactions(visitor):
  for each cluster in mClusters:
    for each txId in cluster.mTxIds:
      visitor(cluster.binId, txId)
```

### buildSurgePricedParallelSorobanPhaseWithStageCount

```
buildSurgePricedParallelSorobanPhaseWithStageCount(
    queue, builderTxForTx, txFrames,
    stageCount, sorobanCfg, laneConfig,
    ledgerVersion):
  partitionCfg = ParallelPartitionConfig(
    stageCount, sorobanCfg)
  stages = array of stageCount Stage objects

  visitor = lambda(tx):
    builderTx = builderTxForTx[tx]
    ASSERT: builderTx found
    for each stage in stages:
      if stage.tryAdd(builderTx):
        → PROCESSED
    "didn't fit any stage; trigger surge pricing"
    → REJECTED

  queue.popTopTxs(allowGaps=true, visitor,
    laneLeftUnused, hadTxNotFitting, ledgerVersion)
  ASSERT: hadTxNotFittingLane.size == 1
    NOTE: "single fee lane for Soroban"

  --- Build result from stage data ---
  for each stage:
    for each (clusterId, txId) via visitAll:
      map clusterId to stage cluster index
      totalInclusionFee += txFrames[txId].
        inclusionFee
      add txFrames[txId] to cluster
    ASSERT: each cluster non-empty

  "Remove trailing empty stages"
  while last stage is empty:
    pop last stage
  ASSERT: each stage non-empty

  → result
```

**Calls**: [Stage::tryAdd](#stagetry add)

### buildSurgePricedParallelSorobanPhase

```
buildSurgePricedParallelSorobanPhase(txFrames,
    cfg, sorobanCfg, laneConfig,
    hadTxNotFittingLane, ledgerVersion):

  CONST MAX_FEE_TOLERANCE = 0.999
    // "prefer well-utilized sets but lower
    //  stage count when possible"

  --- Build simplified tx representations ---
  for each (i, txFrame) in txFrames:
    builderTxs[i] = BuilderTx(i, txFrame)
    builderTxForTx[txFrame] = builderTxs[i]

  --- Compute conflict pairs ---
  "Build maps from footprint keys to txs,
   then mark RW-RW and RO-RW conflicts"
  for each tx: populate txsWithRoKey, txsWithRwKey

  for each (key, rwTxIds) in txsWithRwKey:
    mark RW-RW conflicts between all pairs
    if key also in txsWithRoKey:
      mark RO-RW conflicts between all pairs

  --- Build surge pricing queue ---
  queue = SurgePricingPriorityQueue(
    isHighestPriority=true, laneConfig, randomSeed)
  add all txFrames to queue

  --- Try each stage count in parallel ---
  for stageCount in [MIN..MAX_STAGE_COUNT]:
    spawn thread:
      results[stageCount] =
        buildSurgePricedParallelSorobanPhase-
        WithStageCount(queue, builderTxForTx,
          txFrames, stageCount, sorobanCfg,
          laneConfig, ledgerVersion)
  join all threads

  --- Select best result ---
  maxFee = max(result.totalInclusionFee)
    * MAX_FEE_TOLERANCE
  bestResult = result with fewest stages
    among those with totalInclusionFee >= maxFee
  ASSERT: bestResult exists

  → bestResult.stages
```

**Calls**: [buildSurgePricedParallelSorobanPhaseWithStageCount](#buildsurgepricedparallelsorobanphasewithstagecount)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 570    | 180        |
| Functions     | 11     | 11         |
