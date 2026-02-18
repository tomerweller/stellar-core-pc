## Pseudocode: stellar-core/src/overlay/Floodgate.cpp

Tracks which peers have seen each flooded message via
a hash-indexed FloodRecord map. Broadcasts unseen messages
to peers, using pull-mode (adverts) for transactions and
push-mode for other message types.

### FloodRecord constructor

```
FloodRecord(ledger, peer):
  mLedgerSeq = ledger
  if peer is not null:
    mPeersTold.insert(peer.toString())
```

### Floodgate constructor

```
Floodgate(app):
  mApp = app
  mFloodMapSize = counter("overlay.memory.flood-known")
  mSendFromBroadcast
    = meter("overlay.flood.broadcast")
  mMessagesAdvertised
    = meter("overlay.flood.advertised")
  mShuttingDown = false
```

### clearBelow

"remove old flood records"

```
clearBelow(maxLedger):
  for each (hash, record) in mFloodMap:
    if record.mLedgerSeq < maxLedger:
      erase this entry
  mFloodMapSize.set(mFloodMap.size)
```

### addRecord

```
addRecord(peer, index):
  GUARD mShuttingDown              → false

  entry = mFloodMap.find(index)
  if entry not found:
    "never seen this message"
    mFloodMap[index] = new FloodRecord(
      herder.trackingConsensusLedgerIndex(), peer
    )                   REF: Herder::trackingConsensusLedgerIndex
    mFloodMapSize.set(mFloodMap.size)
    → true
  else:
    entry.mPeersTold.insert(peer.toString())
    → false
```

### broadcast

"send message to anyone you haven't gotten it from"

```
broadcast(msg, hash):
  ASSERT: threadIsMain()
  GUARD mShuttingDown              → false

  if msg.type == TRANSACTION:
    "Must pass hash when broadcasting transactions"
    ASSERT: hash has value

  index = blake2(msg)

  entry = mFloodMap.find(index)
  if entry not found:
    "no one sent us this message, start from scratch"
    fr = new FloodRecord(
      herder.trackingConsensusLedgerIndex(),
      null
    )
    mFloodMap[index] = fr
    mFloodMapSize.set(mFloodMap.size)
  else:
    fr = entry

  peersTold = fr.mPeersTold

  "make a copy, peers may be modified during iteration"
  peers = overlayManager.getAuthenticatedPeers()
                    REF: OverlayManager::getAuthenticatedPeers

  broadcasted = false
  for each peer in peers:
    pullMode = (msg.type == TRANSACTION)

    if peersTold.insert(peer.toString()) is new:
      if pullMode:
        if peer.sendAdvert(hash):
          mark mMessagesAdvertised
      else:
        mark mSendFromBroadcast

        if msg.type == SCP_MESSAGE:
          peer.sendMessage(msg, log=!broadcasted)
        else:
          "async — peer may be dropped by send time"
          post on main thread:
            peer.sendMessage(msg, log=!broadcasted)

      broadcasted = true

  → broadcasted
```

**Calls**: `Peer::sendAdvert`, `Peer::sendMessage`

### getPeersKnows

```
getPeersKnows(h):
  result = {}
  record = mFloodMap.find(h)
  GUARD record not found           → empty set

  ids = record.mPeersTold
  peers = overlayManager.getAuthenticatedPeers()
  for each peer in peers:
    if ids contains peer.toString():
      add peer to result
  → result
```

### shutdown

```
shutdown():
  mShuttingDown = true
  mFloodMap.clear()
```

### forgetRecord

```
forgetRecord(h):
  mFloodMap.erase(h)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 150    | 82         |
| Functions     | 7      | 7          |
