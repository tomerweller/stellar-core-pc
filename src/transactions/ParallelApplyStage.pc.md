## Pseudocode: stellar-core/src/transactions/ParallelApplyStage.cpp

Provides an iterator over `ApplyStage`, which is a collection
of clusters of transaction bundles used for parallel tx
application. The iterator walks all TxBundles across clusters
in order.

### Iterator::operator* (dereference)

```
GUARD clusterIndex ≥ clusters.size()
      OR txIndex ≥ clusters[clusterIndex].size()
  → error "iterator out of bounds"
→ clusters[clusterIndex][txIndex]
```

### Iterator::operator++ (pre-increment)

```
GUARD clusterIndex ≥ clusters.size()
  → error "iterator out of bounds"
txIndex += 1
if txIndex ≥ clusters[clusterIndex].size():
  txIndex = 0
  clusterIndex += 1
→ self
```

NOTE: When txIndex reaches the end of a cluster,
advances to the first element of the next cluster.

### Iterator::operator== (equality)

```
→ clusterIndex == other.clusterIndex
   AND txIndex == other.txIndex
   AND &clusters == &other.clusters
```

### begin

```
→ Iterator(clusters, clusterIndex=0)
```

### end

```
→ Iterator(clusters, clusterIndex=clusters.size())
```

### getCluster

```
→ clusters.at(i)
```

### numClusters

```
→ clusters.size()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 55     | 30         |
| Functions     | 7      | 7          |
