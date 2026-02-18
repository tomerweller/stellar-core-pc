## Pseudocode: stellar-core/src/herder/QuorumIntersectionCheckerImpl.cpp

Implements quorum intersection checking for the Stellar network. Uses
bitset-encoded quorum graphs and strongly connected component (SCC)
analysis to enumerate minimal quorums and detect whether any pair of
disjoint quorums exists. Also provides criticality analysis to find
node groups whose misconfiguration could break intersection.

CONST MAX_CACHED_QUORUMS_SIZE = (configurable cache size)

---

### QBitSet (constructor)

```
QBitSet(threshold, nodes, innerSets):
  mThreshold = threshold
  mNodes = nodes
  mInnerSets = innerSets
  mAllSuccessors = getSuccessors(nodes, innerSets)
```

### Helper: QBitSet::getSuccessors

```
getSuccessors(nodes, innerSets):
  out = copy of nodes
  for each inner in innerSets:
    out |= inner.mAllSuccessors
  -> out
```

---

### MinQuorumEnumerator (constructor)

```
MinQuorumEnumerator(committed, remaining,
                    scanSCC, qic):
  mCommitted = committed
  mRemaining = remaining
  mPerimeter = committed | remaining
  mScanSCC = scanSCC
  mQic = qic
```

### MinQuorumEnumerator::pickSplitNode

"Slightly tweaked variant of Lachowski's next-node function."

```
pickSplitNode(randEngine):
  inDegrees = array of zeros, size = graph size
  ASSERT: remaining is not empty
  maxNode = mRemaining.max()
  maxCount = 1
  maxDegree = 0

  for each i in mRemaining:
    "Heuristic opportunity: biasing towards
     cross-org edges seems to help"
    avail = mGraph[i].mAllSuccessors & mRemaining
    for each j in avail:
      currDegree = ++inDegrees[j]
      if currDegree >= maxDegree:
        if currDegree == maxDegree:
          "replace only probabilistically"
          maxCount++
          if rand_uniform(0, maxCount) != 0:
            continue
        else:
          "strictly greater, reset replica count"
          maxCount = 1
        maxDegree = currDegree
        maxNode = j

  -> maxNode
```

### MinQuorumEnumerator::maxCommit

```
maxCommit():
  -> mScanSCC.count() / 2
```

### MinQuorumEnumerator::anyMinQuorumHasDisjointQuorum

```
anyMinQuorumHasDisjointQuorum():
  GUARD mQic.mInterruptFlag  -> throw interrupted

  mQic.mStats.mCallsStarted++

  "Early exit 1: avoid looking further if committed
   exceeds half the SCC"
  if mCommitted.count() > maxCommit():
    mQic.mStats.mEarlyExit1s++
    -> false

  "Early exit 3: stop when committed is already
   a quorum"
  committedQuorum = mQic.contractToMaximalQuorum(
    mCommitted)
  if committedQuorum is not empty:
    if mQic.isMinimalQuorum(committedQuorum):
      "3.1: found minimal quorum, check disjoint"
      mQic.mStats.mEarlyExit31s++
      -> hasDisjointQuorum(committedQuorum)
    else:
      "3.2: non-minimal quorum, extensions
       won't be minimal either"
      mQic.mStats.mEarlyExit32s++
      -> false

  "Early exit 2: stop if no quorum exists in
   the remaining perimeter extending committed"
  extensionQuorum = mQic.contractToMaximalQuorum(
    mPerimeter)
  if extensionQuorum is not empty:
    if not mCommitted.isSubsetEq(extensionQuorum):
      "2.2: extension quorum does not
       extend committed"
      mQic.mStats.mEarlyExit22s++
      -> false
  else:
    "2.1: no extension quorum in perimeter"
    mQic.mStats.mEarlyExit21s++
    -> false

  "Principal termination: remainder is empty"
  if mRemaining is empty:
    mQic.mStats.mTerminations++
    -> false

  "Phase two: recurse into subproblems"
  split = pickSplitNode(mQic.mRand)
  mRemaining.unset(split)

  childExcluding = MinQuorumEnumerator(
    mCommitted, mRemaining, mScanSCC, mQic)
  mQic.mStats.mFirstRecursionsTaken++
  if childExcluding.anyMinQuorumHasDisjointQuorum():
    -> true

  mCommitted.set(split)
  childIncluding = MinQuorumEnumerator(
    mCommitted, mRemaining, mScanSCC, mQic)
  mQic.mStats.mSecondRecursionsTaken++
  -> childIncluding.anyMinQuorumHasDisjointQuorum()
```

**Calls**: `pickSplitNode`, `contractToMaximalQuorum`, `isMinimalQuorum`, `hasDisjointQuorum`

### MinQuorumEnumerator::hasDisjointQuorum

```
hasDisjointQuorum(nodes):
  disj = mQic.contractToMaximalQuorum(
    mScanSCC - nodes)
  if disj is not empty:
    mQic.noteFoundDisjointQuorums(nodes, disj)
  -> disj is not empty
```

**Calls**: `contractToMaximalQuorum`, `noteFoundDisjointQuorums`

---

### QuorumIntersectionCheckerImpl (constructor)

```
QuorumIntersectionCheckerImpl(qmap, cfg,
    interruptFlag, seed, quiet):
  mCfg = cfg
  mLogTrace = (trace logging enabled for SCP)
  mQuiet = quiet
  mInterruptFlag = interruptFlag
  mCachedQuorums = LRU cache of MAX_CACHED_QUORUMS_SIZE
  mRand = random engine seeded with seed
  buildGraph(qmap)
  buildSCCs()
```

**Calls**: `buildGraph`, `buildSCCs`

### QuorumIntersectionCheckerImpl::getPotentialSplit

```
getPotentialSplit():
  -> mPotentialSplit
```

### QuorumIntersectionCheckerImpl::getMaxQuorumsFound

```
getMaxQuorumsFound():
  -> mStats.mMaxQuorumsSeen
```

### QuorumIntersectionCheckerImpl::containsQuorumSlice

"This function is the innermost call in the checker
 and must be as fast as possible."

```
containsQuorumSlice(bs, qbs):
  "Quick check: enough bits in top-level nodes?"
  intersecting = bs.intersectionCount(qbs.mNodes)
  if intersecting >= qbs.mThreshold:
    -> true

  "Residual inner threshold"
  innerThreshold = qbs.mThreshold - intersecting
  if innerThreshold > qbs.mInnerSets.size():
    -> false

  "Overapproximation check: enough bits in union
   of all successor nodes?"
  if bs.intersectionCount(qbs.mAllSuccessors)
     < qbs.mThreshold:
    -> false

  "Track both success limit and fail limit"
  innerFailLimit =
    qbs.mInnerSets.size() - innerThreshold + 1
  for each inner in qbs.mInnerSets:
    if containsQuorumSlice(bs, inner):
      innerThreshold--
      if innerThreshold == 0:
        -> true
    else:
      innerFailLimit--
      if innerFailLimit == 0:
        -> false
  -> false
```

### QuorumIntersectionCheckerImpl::containsQuorumSliceForNode

```
containsQuorumSliceForNode(bs, node):
  GUARD not bs.get(node)    -> false
  -> containsQuorumSlice(bs, mGraph[node])
```

**Calls**: `containsQuorumSlice`

### QuorumIntersectionCheckerImpl::isAQuorum

```
isAQuorum(nodes):
  cached = mCachedQuorums.maybeGet(nodes)
  if cached exists:
    -> cached

  result = contractToMaximalQuorum(nodes)
             is not empty
  mCachedQuorums.put(nodes, result)
  -> result
```

**Calls**: `contractToMaximalQuorum`

### QuorumIntersectionCheckerImpl::contractToMaximalQuorum

"Find greatest fixpoint of
 f(X) = {n in X | containsQuorumSliceForNode(X, n)}"

```
contractToMaximalQuorum(nodes):
  loop:
    filtered = copy of nodes
    for each i in nodes:
      if not containsQuorumSliceForNode(filtered, i):
        filtered.unset(i)

    if filtered.count() == nodes.count()
       or filtered is empty:
      if filtered is not empty:
        mStats.mMaxQuorumsSeen++
      -> filtered

    nodes = filtered
```

**Calls**: `containsQuorumSliceForNode`

### QuorumIntersectionCheckerImpl::isMinimalQuorum

```
isMinimalQuorum(nodes):
  ASSERT: contractToMaximalQuorum(nodes) == nodes
    NOTE: debug-only check

  if nodes is empty:
    -> false

  minQ = copy of nodes
  for each i in nodes:
    minQ.unset(i)
    if isAQuorum(minQ):
      "Subquorum exists with i removed:
       not a minimal quorum"
      -> false
    minQ.set(i)

  "No subquorum found: this is minimal"
  mStats.mMinQuorumsSeen++
  -> true
```

**Calls**: `contractToMaximalQuorum`, `isAQuorum`

### QuorumIntersectionCheckerImpl::noteFoundDisjointQuorums

```
noteFoundDisjointQuorums(nodes, disj):
  mPotentialSplit.first = []
  mPotentialSplit.second = []

  for each i in nodes:
    mPotentialSplit.first.append(
      mBitNumPubKeys[i])
  for each i in disj:
    mPotentialSplit.second.append(
      mBitNumPubKeys[i])
```

### QuorumIntersectionCheckerImpl::convertSCPQuorumSet

```
convertSCPQuorumSet(sqs):
  threshold = sqs.threshold
  nodeBits = empty bitset

  for each validator v in sqs.validators:
    i = mPubKeyBitNums.find(v)
    if i not found:
      "Node v has missing QSet, treat as dead:
       not assigned a bit number, dependents
       must reach threshold using other nodes.
       This is approximation #1 of 3 plausible
       overapproximations for unknown-qset nodes."
      NOTE: skip this validator
    else:
      nodeBits.set(i)

  innerGraph = []
  for each innerSet in sqs.innerSets:
    innerGraph.append(
      convertSCPQuorumSet(innerSet))

  -> QBitSet(threshold, nodeBits, innerGraph)
```

### QuorumIntersectionCheckerImpl::buildGraph

```
buildGraph(qmap):
  clear mPubKeyBitNums, mBitNumPubKeys, mGraph

  "Phase 1: assign bit numbers to nodes with qsets"
  for each (pubkey, qset) in qmap:
    if qset exists:
      n = mBitNumPubKeys.size()
      mPubKeyBitNums[pubkey] = n
      mBitNumPubKeys.append(pubkey)

  "Phase 2: convert each node's qset to QBitSet"
  for each (pubkey, qset) in qmap:
    if qset exists:
      nodeNum = mPubKeyBitNums[pubkey]
      ASSERT: nodeNum == mGraph.size()
      qb = convertSCPQuorumSet(qset)
      mGraph.append(qb)

  mStats.mTotalNodes = mPubKeyBitNums.size()
```

**Calls**: `convertSCPQuorumSet`

### QuorumIntersectionCheckerImpl::buildSCCs

```
buildSCCs():
  mTSC.calculateSCCs(mGraph.size(),
    successor_fn = (i) -> mGraph[i].mAllSuccessors)
  mStats.mNumSCCs = mTSC.mSCCs.size()
```

### QuorumIntersectionCheckerImpl::networkEnjoysQuorumIntersection

```
networkEnjoysQuorumIntersection():
  "Stage 1: scan SCCs for quorum-containing ones.
   If two SCCs both contain quorums, they
   necessarily have disjoint min-quorums."
  foundDisjoint = false
  scanSCC = empty

  for each scc in mTSC.mSCCs:
    q = contractToMaximalQuorum(scc)
    if q is not empty:
      if scanSCC is empty:
        "First SCC with a quorum: use as scan SCC"
        scanSCC = scc
        mStats.mScanSCCSize = scanSCC.count()
      else:
        "Second SCC with a quorum: disjoint found"
        noteFoundDisjointQuorums(
          contractToMaximalQuorum(scanSCC), q)
        foundDisjoint = true
        break

  if scanSCC is empty:
    "No quorums found in any SCC
     (possible network halt)"
    -> true   NOTE: vacuously enjoys intersection

  "Stage 2: scan the SCC powerset (expensive)"
  if not foundDisjoint:
    committed = empty
    remaining = scanSCC
    mqe = MinQuorumEnumerator(
      committed, remaining, scanSCC, self)
    foundDisjoint =
      mqe.anyMinQuorumHasDisjointQuorum()

  -> not foundDisjoint
```

**Calls**: `contractToMaximalQuorum`, `noteFoundDisjointQuorums`, `MinQuorumEnumerator::anyMinQuorumHasDisjointQuorum`

---

### Helper: pointsToCandidate

```
pointsToCandidate(quorumSet, candidate):
  for each validator in quorumSet.validators:
    if validator == candidate:
      -> true
  for each innerSet in quorumSet.innerSets:
    if pointsToCandidate(innerSet, candidate):
      -> true
  -> false
```

### Helper: findCriticalityCandidates

```
findCriticalityCandidates(quorumSet,
    candidates, root):
  "Make singleton set for every validator"
  for each validator in quorumSet.validators:
    candidates.insert({validator})

  "Not-root and no innerSets => leaf group"
  if not root and quorumSet.innerSets is empty:
    inner = set of all validators in quorumSet
    candidates.insert(inner)

  "Scan innerSets recursively"
  for each innerSet in quorumSet.innerSets:
    findCriticalityCandidates(
      innerSet, candidates, false)
```

---

### QuorumMapIntersectionState::reset

```
reset(app):
  mTmpDir = app.getTmpDirManager()
    .tmpDir("qic-tmp")
  mRecalculating = false
  mInterruptFlag = false
  mCheckingQuorumMapHash = empty hash
```

### QuorumMapIntersectionState (constructor)

```
QuorumMapIntersectionState(app):
  mMetrics = app.getMetrics()
  reset(app)
```

### QuorumIntersectionChecker::create (two overloads)

```
create(quorumMap, cfg, interruptFlag, seed, quiet):
  "Overload 1: convert QuorumTracker map first"
  -> create(toQuorumIntersectionMap(quorumMap),
            cfg, interruptFlag, seed, quiet)

create(qsetMap, cfg, interruptFlag, seed, quiet):
  "Overload 2: direct construction"
  -> new QuorumIntersectionCheckerImpl(
       qsetMap, cfg, interruptFlag, seed, quiet)
```

### QuorumIntersectionChecker::getIntersectionCriticalGroups

"Search for intersection-critical groups by making
 each candidate group 'fickle' and checking whether
 intersection is broken."

"A group is 'fickle' if its threshold is 2 with
 two innerSets: one is the group itself, one contains
 everyone depending on any group member. The group
 will 'go along with anyone'."

"This models misconfiguration, not Byzantine failure.
 A fickle node participates in any quorum that asks
 but still counts as an intersecting member."

```
getIntersectionCriticalGroups(qmap, cfg,
    networkEnjoysQuorumIntersectionCB):
  candidates = empty set of node-groups
  critical = empty set of node-groups
  test_qmap = copy of qmap

  "Gather candidate groups from all qsets"
  for each (pubkey, qset) in qmap:
    if qset exists:
      findCriticalityCandidates(
        qset, candidates, true)

  for each group in candidates:
    "Build fickle qset for the group"
    fickleQSet = new SCPQuorumSet
    groupQSet.validators = group members
    groupQSet.threshold = group.size()

    pointsToGroup = set of nodes outside group
      that point to any group member
    pointsToGroupQSet.validators = pointsToGroup
    pointsToGroupQSet.threshold = 1

    fickleQSet.innerSets = [groupQSet,
                            pointsToGroupQSet]
    fickleQSet.threshold = 2

    "Install fickle qset for each group member"
    for each member in group:
      test_qmap[member] = fickleQSet

    "Check if modified config breaks intersection"
    if not networkEnjoysQuorumIntersectionCB(
        test_qmap, cfg):
      critical.insert(group)

    "Restore original qsets for next iteration"
    for each member in group:
      test_qmap[member] = qmap[member]

  -> critical
```

**Calls**: `findCriticalityCandidates`, `pointsToCandidate`, `networkEnjoysQuorumIntersectionCB`

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~957   | ~350       |
| Functions     | 22     | 22         |
