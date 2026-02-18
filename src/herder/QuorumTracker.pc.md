## Pseudocode: stellar-core/src/herder/QuorumTracker.cpp

Tracks the transitive quorum set reachable from the local node,
computing shortest-path distances and closest validator sets via
BFS expansion.

### QuorumTracker (constructor)

```
QuorumTracker(localNodeID):
  mLocalNodeID = localNodeID
```

### isNodeDefinitelyInQuorum

```
isNodeDefinitelyInQuorum(id):
  → mQuorum contains id
```

### expand

"Expand is called from two contexts. In the first,
 it's attempting incremental updates; false means we
 need to flush and rebuild. The other context is from
 within rebuild, where false should be impossible."

```
expand(id, qSet):
  ASSERT: qSet is not null

  GUARD id not in mQuorum
      → false
      NOTE: "total stranger is an inconsistency"

  nodeInfo = mQuorum[id]

  if nodeInfo.mQuorumSet is not null:
    "already expanded; check consistency"
    → nodeInfo.mQuorumSet == qSet

  ASSERT: nodeInfo.mQuorumSet == null
  MUTATE nodeInfo mQuorumSet = qSet
  newDist = nodeInfo.mDistance + 1

  for each qNode in qSet (via LocalNode.forAllNodes):
      REF: LocalNode::forAllNodes
    insert (qNode, {null, newDist, {}}) into mQuorum
    exists = qNode was already present
    qNodeInfo = mQuorum[qNode]

    if exists:
      if qNodeInfo.mDistance < newDist:
        "shorter path exists; skip"
        continue
      else if qNodeInfo.mQuorumSet is not null:
        "already expanded; can't update safely"
        → false
      else if newDist < qNodeInfo.mDistance:
        "new shorter path; replace validators"
        clear qNodeInfo.mClosestValidators
        MUTATE qNodeInfo mDistance = newDist
      else:
        ASSERT: newDist == qNodeInfo.mDistance

    if newDist == 1:
      "base case: direct member of local qset"
      add qNode to qNodeInfo.mClosestValidators
    else:
      "inherit closest validators from parent"
      add all nodeInfo.mClosestValidators
        to qNodeInfo.mClosestValidators

  → true (all nodes processed successfully)
```

**Calls**: [rebuild](#rebuild) (called from)

### rebuild

"Perform a full rebuild of the transitive qset via BFS.
 Traversal by distance yields optimal shortest paths
 because all edge weights are identical."

```
rebuild(lookup):
  clear mQuorum
  insert (mLocalNodeID, {null, 0, {}}) into mQuorum

  backlog = deque [mLocalNodeID]

  while backlog is not empty:
    node = backlog.front

    GUARD node not in mQuorum
        → error "node not in quorum map"

    if mQuorum[node].mQuorumSet == null:
      qSet = lookup(node)
      if qSet is not null:
        for each id in qSet:
            REF: LocalNode::forAllNodes
          append id to backlog
        success = expand(node, qSet)
        GUARD not success
            → error "expand failed"
            NOTE: "closer nodes always processed first"

    pop backlog.front
```

**Calls**: [expand](#expand)

### getQuorum

```
getQuorum():
  → mQuorum (reference)
```

### findClosestValidators

```
findClosestValidators(nodeOutsideQset):
  ASSERT: isNodeDefinitelyInQuorum(nodeOutsideQset)
  → mQuorum[nodeOutsideQset].mClosestValidators
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 170    | 75         |
| Functions     | 5      | 5          |
