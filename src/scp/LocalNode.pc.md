## Pseudocode: stellar-core/src/scp/LocalNode.cpp

Local SCP node: quorum set management, quorum/v-blocking
checks, and serialization.

### Constructor

```
function LocalNode(nodeID, isValidator, qSet, driver):
  mNodeID = nodeID
  mIsValidator = isValidator
  mQSet = qSet
  mDriver = driver

  normalizeQSet(mQSet)
    REF: QuorumSetUtils::normalizeQSet
  mQSetHash = driver.hash(xdr_serialize(mQSet))

  mSingleQSet = buildSingletonQSet(nodeID)
  gSingleQSetHash = driver.hash(
    xdr_serialize(mSingleQSet))
```

### buildSingletonQSet

```
function buildSingletonQSet(nodeID):
  qSet.threshold = 1
  qSet.validators = [nodeID]
  → qSet
```

### updateQuorumSet

```
function updateQuorumSet(qSet):
  mQSetHash = driver.hash(xdr_serialize(qSet))
  mQSet = qSet
```

### forAllNodes

```
function forAllNodes(qset, proc):
  for each validator in qset.validators:
    if not proc(validator): → false
  for each inner in qset.innerSets:
    if not forAllNodes(inner, proc): → false
  → true
```

### isQuorumSlice

```
function isQuorumSlice(qSet, nodeSet):
  → isQuorumSliceInternal(qSet, nodeSet)
```

### Helper: isQuorumSliceInternal

```
function isQuorumSliceInternal(qset, nodeSet):
  thresholdLeft = qset.threshold

  for each validator in qset.validators:
    if validator in nodeSet:
      thresholdLeft--
      if thresholdLeft <= 0: → true

  for each inner in qset.innerSets:
    if isQuorumSliceInternal(inner, nodeSet):
      thresholdLeft--
      if thresholdLeft <= 0: → true

  → false
```

### isVBlocking (nodeSet variant)

```
function isVBlocking(qSet, nodeSet):
  → isVBlockingInternal(qSet, nodeSet)
```

### Helper: isVBlockingInternal

"called recursively"

```
function isVBlockingInternal(qset, nodeSet):
  "There is no v-blocking set for empty"
  if qset.threshold == 0: → false

  leftTillBlock = (1 + validators.size
    + innerSets.size) - threshold

  for each validator in qset.validators:
    if validator in nodeSet:
      leftTillBlock--
      if leftTillBlock <= 0: → true

  for each inner in qset.innerSets:
    if isVBlockingInternal(inner, nodeSet):
      leftTillBlock--
      if leftTillBlock <= 0: → true

  → false
```

### isVBlocking (map+filter variant)

```
function isVBlocking(qSet, map, filter):
  pNodes = [nodeID for (nodeID, env) in map
            where filter(env.statement)]
  → isVBlocking(qSet, pNodes)
```

### isQuorum

```
function isQuorum(qSet, map, qfun, filter):
  pNodes = [nodeID for (nodeID, env) in map
            where filter(env.statement)]

  "Iteratively prune nodes that are not in
   their own quorum slice"
  do:
    count = pNodes.size
    fNodes = [n for n in pNodes
      where qfun(n.statement) != null
        and isQuorumSlice(qfun(n.statement),
                          pNodes)]
    pNodes = fNodes
  while count != pNodes.size

  → isQuorumSlice(qSet, pNodes)
```

### findClosestVBlocking (map+filter variant)

```
function findClosestVBlocking(qset, map,
    filter, excluded):
  s = {nodeID for (nodeID, env) in map
       where filter(env.statement)}
  → findClosestVBlocking(qset, s, excluded)
```

### findClosestVBlocking (set variant)

```
function findClosestVBlocking(qset, nodes,
    excluded):
  leftTillBlock = (1 + validators.size
    + innerSets.size) - threshold

  res = []

  "first, compute how many top level items
   need to be blocked"
  for each validator in qset.validators:
    if excluded and validator == excluded:
      skip
    if validator not in nodes:
      leftTillBlock--
      if leftTillBlock == 0:
        "already blocked"
        → []
    else:
      res.append(validator)

  resInternals = multiset sorted by size

  for each inner in qset.innerSets:
    v = findClosestVBlocking(inner, nodes,
      excluded)    // recursive
    if v.size == 0:
      leftTillBlock--
      if leftTillBlock == 0:
        "already blocked"
        → []
    else:
      resInternals.add(v)

  "use the top level validators to get closer"
  if res.size > leftTillBlock:
    res.resize(leftTillBlock)
  leftTillBlock -= res.size

  "use subsets to get closer, using the
   smallest ones first"
  for each subset in resInternals
      while leftTillBlock > 0:
    res.append(subset)
    leftTillBlock--

  → res
```

### toJson

```
function toJson(qSet, keyRenderer):
  ret["t"] = qSet.threshold
  for each validator in qSet.validators:
    entries.append(keyRenderer(validator))
  for each inner in qSet.innerSets:
    entries.append(toJson(inner, keyRenderer))
  → ret
```

### fromJson

```
function fromJson(qSetJson):
  GUARD not an object → error
  GUARD missing "t" or not uint → error
  GUARD missing "v" or not array → error

  ret.threshold = qSetJson["t"]
  for each entry in qSetJson["v"]:
    if entry is string:
      ret.validators.append(fromStrKey(entry))
    else if entry is object:
      ret.innerSets.append(fromJson(entry))
    else:
      → error "must be string or object"
  → ret
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 420    | 158        |
| Functions     | 15     | 15         |
