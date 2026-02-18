## Pseudocode: stellar-core/src/bucket/MergeKey.cpp

Identifies a unique bucket merge by its inputs: curr hash, snap hash,
shadow hashes, and whether tombstone entries are kept.

### MergeKey (constructor)

```
MergeKey(keepTombstoneEntries, currHash,
    snapHash, shadowHashes):
  mKeepTombstoneEntries = keepTombstoneEntries
  mInputCurrBucket = currHash
  mInputSnapBucket = snapHash
  mInputShadowBuckets = shadowHashes
```

### operator==

```
operator==(other):
  → mKeepTombstoneEntries == other.keepTombstoneEntries
    AND mInputCurrBucket == other.inputCurrBucket
    AND mInputSnapBucket == other.inputSnapBucket
    AND mInputShadowBuckets == other.inputShadowBuckets
```

### hash (std::hash specialization)

```
hash(key):
  s = string(key.keepTombstoneEntries)
    + "," + hex(key.inputCurrBucket)
    + "," + hex(key.inputSnapBucket)
  for each shadow in key.inputShadowBuckets:
    s += hex(shadow) + ","
  → hash(s)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~50    | ~25        |
| Functions     | 4      | 3          |
