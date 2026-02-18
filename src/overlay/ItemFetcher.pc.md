## Pseudocode: stellar-core/src/overlay/ItemFetcher.cpp

Tracks pending fetches of SCP items (tx sets, quorum sets)
by hash. Each hash gets a Tracker that manages retries
across peers. When an item arrives, all waiting envelopes
are delivered to the Herder.

### constructor

```
ItemFetcher(app, askPeer):
  mApp = app
  mAskPeer = askPeer
```

### fetch

```
fetch(itemHash, envelope):
  entry = mTrackers.find(itemHash)
  if entry not found:
    "not being tracked"
    tracker = new Tracker(app, itemHash, mAskPeer)
                          REF: Tracker::Tracker
    mTrackers[itemHash] = tracker
    tracker.listen(envelope)
    tracker.tryNextPeer()
  else:
    entry.tracker.listen(envelope)
```

**Calls**: `Tracker::listen`, `Tracker::tryNextPeer`

### stopFetch

```
stopFetch(itemHash, envelope):
  entry = mTrackers.find(itemHash)
  GUARD entry not found              → return

  tracker = entry.tracker
  tracker.discard(envelope)
  if tracker.empty():
    "stop the timer, no one is waiting for it"
    tracker.cancel()
```

**Calls**: `Tracker::discard`, `Tracker::cancel`

### getLastSeenSlotIndex

```
getLastSeenSlotIndex(itemHash):
  entry = mTrackers.find(itemHash)
  GUARD entry not found              → 0
  → entry.tracker.getLastSeenSlotIndex()
```

### fetchingFor

```
fetchingFor(itemHash):
  entry = mTrackers.find(itemHash)
  GUARD entry not found              → empty list

  waiting = entry.tracker.waitingEnvelopes()
  → [envelope for (hash, envelope) in waiting]
```

### stopFetchingBelow

```
stopFetchingBelow(slotIndex, slotToKeep):
  "only perform from top of stack to avoid
   evil side effects"
  post on main thread:
    stopFetchingBelowInternal(slotIndex, slotToKeep)
```

### stopFetchingBelowInternal

```
stopFetchingBelowInternal(slotIndex, slotToKeep):
  for each (hash, tracker) in mTrackers:
    if not tracker.clearEnvelopesBelow(
        slotIndex, slotToKeep):
      erase this entry from mTrackers
```

**Calls**: `Tracker::clearEnvelopesBelow`

### doesntHave

```
doesntHave(itemHash, peer):
  entry = mTrackers.find(itemHash)
  GUARD entry not found              → return
  entry.tracker.doesntHave(peer)
```

**Calls**: `Tracker::doesntHave`

### recv

"this code can safely be called even if
 recvSCPEnvelope ends up calling recv on the
 same itemHash"

```
recv(itemHash, timer):
  entry = mTrackers.find(itemHash)
  GUARD entry not found              → return

  tracker = entry.tracker
  timer.update(tracker.getDuration())

  while not tracker.empty():
    app.herder.recvSCPEnvelope(tracker.pop())
                          REF: Herder::recvSCPEnvelope

  "stop requesting the item as we have it"
  tracker.resetLastSeenSlotIndex()
  tracker.cancel()
```

**Calls**: `Herder::recvSCPEnvelope`, `Tracker::cancel`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 120    | 62         |
| Functions     | 8      | 8          |
