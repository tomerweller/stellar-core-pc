# Pseudocode: stellar-core/src/util/Math.cpp

## Module: Random number generation, k-means clustering, global state init

---

### getGlobalRandomEngine

"gRandomEngine is for main thread only."

```
ASSERT: threadIsMain()
→ static gRandomEngine
```

**Calls**: [threadIsMain](GlobalChecks.pc.md#threadIsMain)

### rand_fraction

```
→ uniform_real(0.0, 1.0)(getGlobalRandomEngine())
```

### rand_flip

```
→ (getGlobalRandomEngine()() & 1) as bool
```

---

### closest_cluster

```
bestCenter = MAX_DOUBLE
currDist = MAX_DOUBLE
for each center c in centers (sorted set):
  newDist = abs(c - p)
  if newDist < currDist:
    bestCenter = c
    currDist = newDist
  else:
    break   // centers are sorted, so no closer
→ bestCenter
```

### exponentialBackoff

"Cap to 512 sec or ~8 minutes"

```
CONST MAX_EXPONENT = 9
upperBound = 1 << min(MAX_EXPONENT, n)
lowerBound = if upperBound < 2 then 1
             else (upperBound / 2 + 1)
→ rand_uniform(lowerBound, upperBound) seconds
```

---

### k_meansPP

```
GUARD k == 0 → ERROR "k must be positive"
GUARD points.size < k → return set(points)

centroids = {}
backlog = copy(points)

pick random index → move to centroids

while centroids.size < k AND backlog not empty:
  for each point p in backlog:
    closest = closest_cluster(p, centroids)
    d2 = (closest - p)^2
    d2 = max(DOUBLE_MIN, d2)    // non-zero probability
    weights.push(d2)

  "Select the next centroid based on weights, furthest away"
  nextIndex = weighted_random(weights)
  move nextIndex to centroids

→ centroids
```

**Calls**: [closest_cluster](#closest_cluster)

### k_means

```
CONST MAX_RECOMPUTE_ITERATIONS = 50

"initialize centroids with k-means++"
centroids = k_meansPP(points, k)
GUARD centroids.size < k → return centroids

recalculate = true
iteration = 0

"Run until convergence or iteration depth exhaustion"
while recalculate AND iteration++ < MAX_RECOMPUTE_ITERATIONS:
  recalculate = false
  assignment = {}     // centroid → assigned points

  for each p in points:
    c = closest_cluster(p, centroids)
    assignment[c].push(p)

  newCentroids = {}
  for each (centroid, members) in assignment:
    newCentroids.insert(mean(members))

  if centroids != newCentroids:
    recalculate = true
    centroids = newCentroids

→ centroids
```

**Calls**: [k_meansPP](#k_meansPP) | [closest_cluster](#closest_cluster)

---

### initializeAllGlobalState

```
ASSERT: lastGlobalSeed == 0
seed = current time epoch count
reinitializeAllGlobalStateWithSeedInternal(seed)
"shortHash needs to be initialized with a strong random seed"
shortHash::initialize()
```

**Calls**: [reinitializeAllGlobalStateWithSeedInternal](#reinitializeAllGlobalStateWithSeedInternal)

### Helper: reinitializeAllGlobalStateWithSeedInternal

```
lastGlobalSeed = seed
PubKeyUtils::clearVerifySigCache()
PubKeyUtils::seedVerifySigCache(seed)
srand(seed)
getGlobalRandomEngine().seed(seed)
randHash::initialize()
randomEvictionCacheSeed = seed
(if BUILD_THREAD_JITTER):
  JitterInjector::initialize(seed)
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~150   | ~70        |
| Functions    | 8      | 8          |
