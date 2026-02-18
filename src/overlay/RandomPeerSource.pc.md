## Pseudocode: stellar-core/src/overlay/RandomPeerSource.cpp

Provides a cached source of random peers from the peer
database, filtered by query criteria (max failures, peer
type, next-attempt cutoff).

### maxFailures

```
maxFailures(maxFailures, requireOutbound):
  filter = if requireOutbound:
             ANY_OUTBOUND
           else:
             INBOUND_ONLY
  → PeerQuery{
      useNextAttempt = false,
      maxFailures,
      filter
    }
```

### Helper: peerTypeToFilter

```
peerTypeToFilter(peerType):
  if peerType == INBOUND:
    → INBOUND_ONLY
  if peerType == OUTBOUND:
    → OUTBOUND_ONLY
  if peerType == PREFERRED:
    → PREFERRED_ONLY
  else:
    error "unsupported PeerType"
```

### nextAttemptCutoff

```
nextAttemptCutoff(requireExactType):
  → PeerQuery{
      useNextAttempt = true,
      maxFailures = REALLY_DEAD_NUM_FAILURES_CUTOFF,
      filter = peerTypeToFilter(requireExactType)
    }
```

### constructor

```
RandomPeerSource(peerManager, peerQuery):
  mPeerManager = peerManager
  mPeerQuery = peerQuery
```

### getRandomPeers

```
getRandomPeers(size, pred):
  GUARD size == 0           → empty list

  "refill cache if insufficient"
  if mPeerCache.size < size:
    mPeerCache = mPeerManager.loadRandomPeers(
      mPeerQuery, size
    )                     REF: PeerManager::loadRandomPeers

  result = []
  consumed_up_to = begin of mPeerCache
  for each addr in mPeerCache
      while result.size < size:
    consumed_up_to = current position
    if pred(addr):
      append addr to result

  "remove consumed entries from cache"
  erase mPeerCache[begin .. consumed_up_to]
  → result
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 55     | 42         |
| Functions     | 5      | 5          |
