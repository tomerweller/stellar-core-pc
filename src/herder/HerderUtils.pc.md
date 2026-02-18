## Pseudocode: stellar-core/src/herder/HerderUtils.cpp

Utility functions for extracting StellarValues from SCP envelopes,
rendering node IDs, and parsing quorum maps from JSON files.

### getTxSetHashes

```
getTxSetHashes(envelope):
  values = getStellarValues(envelope.statement)
  → map each value to value.txSetHash
```

**Calls**: [getStellarValues](#getstellarvalues)

### getStellarValues

```
getStellarValues(statement):
  values = Slot.getStatementValues(statement)
      REF: Slot::getStatementValues
  → map each value v to deserialize<StellarValue>(v)
```

### toShortString

"Render `id` as a short, human readable string.
 If `cfg` has a value, uses `cfg` to render.
 Otherwise returns first 5 hex values of `id`."

```
toShortString(cfg, id):
  if cfg is present:
    → cfg.toShortString(id)
  else:
    → KeyUtils.toShortString(id)[0..5]
```

### toQuorumIntersectionMap

```
toQuorumIntersectionMap(qmap):
  ret = empty map
  for each (nodeID, nodeInfo) in qmap:
    ret[nodeID] = nodeInfo.mQuorumSet
  → ret
```

### parseQuorumMapFromJson

```
parseQuorumMapFromJson(jsonPath):
  GUARD file cannot be opened
      → error "Could not open file"
  GUARD JSON parse fails or not object
      → error "Failed to parse as JSON object"

  nodesJson = quorumJson["nodes"]
  GUARD nodesJson is not array
      → error "'nodes' must be an array"

  qmap = empty map
  for each nodeJson in nodesJson:
    GUARD "node" missing or not string
        → error "'node' must exist and be string"
    id = fromStrKey(nodeJson["node"])

    GUARD "qset" missing or not object
        → error "'qset' must exist and be object"

    qset = if nodeJson["qset"] is empty:
             null
           else:
             LocalNode.fromJson(nodeJson["qset"])
                 REF: LocalNode::fromJson

    inserted = qmap.tryInsert(id, qset)
    GUARD not inserted
        → error "duplicate 'node' value"

  → qmap
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 100    | 50         |
| Functions     | 5      | 5          |
