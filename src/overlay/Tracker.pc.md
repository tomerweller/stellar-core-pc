## Pseudocode: stellar-core/src/overlay/Tracker.cpp

Tracks a single SCP item (by hash) that the node needs to
fetch. Maintains a queue of envelopes waiting for the item,
and drives a peer-selection loop that biases toward
low-latency peers. Rebuilds the ask-list with exponential
back-off when all peers have been tried.

```
CONST MS_TO_WAIT_FOR_FETCH_REPLY = 1500ms
CONST MAX_REBUILD_FETCH_LIST = 10
```

### Tracker (constructor)

```
store askPeer callback, app, hash, timer
ASSERT: askPeer callback is valid
```

### ~Tracker (destructor)

```
cancel()
```

### pop

```
env = last element of waitingEnvelopes
remove last element from waitingEnvelopes
→ env
```

### clearEnvelopesBelow

"returns false if no one cares about this guy anymore"

```
for each envelope in waitingEnvelopes:
  if envelope.slotIndex < slotIndex
     AND envelope.slotIndex != slotToKeep:
    erase envelope
  else:
    advance iterator

if waitingEnvelopes is not empty:
  → true

cancel timer
clear lastAskedPeer
→ false
```

### doesntHave

```
if lastAskedPeer == peer:
  tryNextPeer()
```

### tryNextPeer

"will be called by some timer or when we get a
response saying they don't have it"

```
if lastAskedPeer exists:
  record metric: tried next peer
  clear lastAskedPeer

--- Helper: canAskPeer(p, peerHas) ---
  found = lookup p in peersAsked
  → p.isAuthenticated AND
    (not found OR (peerHas AND not already asked))

--- Helper: procPeers(peerMap, peersHave) ---
  "bias candidates toward low-latency peers"
  GROUPSIZE_MS = MS_TO_WAIT_FOR_FETCH_REPLY / 3
  for each peer p in peerMap:
    if canAskPeer(p, peersHave):
      plat = p.ping / GROUPSIZE_MS
      if plat < curBest:
        clear candidates
        curBest = plat
        add p to candidates
      else if plat == curBest:
        add p to candidates

--- Build peer set that knows about the envelope ---
for each envelope in waitingEnvelopes:
  peers = overlayManager.getPeersKnows(envelope.hash)
  for each peer in peers:
    if canAskPeer(peer, true):
      add peer to newPeersWithEnvelope

if newPeersWithEnvelope is not empty:
  procPeers(newPeersWithEnvelope, peersHave=true)
else:
  procPeers(inboundAuthenticatedPeers, peersHave=false)
  procPeers(outboundAuthenticatedPeers, peersHave=false)

--- Select random candidate ---
if candidates not empty:
  lastAskedPeer = random element from candidates

--- Schedule next attempt ---
if lastAskedPeer is null:
  "asked all peers, reset list and try again"
  numListRebuild++
  clear peersAsked
  nextTry = MS_TO_WAIT_FOR_FETCH_REPLY
           * min(MAX_REBUILD_FETCH_LIST, numListRebuild)
else:
  record lastAskedPeer in peersAsked
    (with flag = peerWithEnvelopeSelected)
  askPeer(lastAskedPeer, itemHash)
  nextTry = MS_TO_WAIT_FOR_FETCH_REPLY

schedule timer(nextTry) → tryNextPeer()
```

**Calls**: `OverlayManager::getPeersKnows`, `OverlayManager::getInboundAuthenticatedPeers`, `OverlayManager::getOutboundAuthenticatedPeers`

### listen

```
update lastSeenSlotIndex = max(env.slotIndex,
                               lastSeenSlotIndex)

GUARD envelope already in waitingEnvelopes → return

"hash here is BLAKE2 of StellarMessage because that
is what the floodmap is keyed by"
append (blake2(SCP_MESSAGE wrapping env), env)
  to waitingEnvelopes
```

### discard

```
remove all envelopes matching env
  from waitingEnvelopes
```

### cancel

```
cancel timer
reset lastSeenSlotIndex = 0
```

### getDuration

```
→ fetchTime.checkElapsedTime()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~250   | ~100       |
| Functions     | 9      | 9          |
