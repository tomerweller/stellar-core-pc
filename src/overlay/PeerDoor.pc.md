## Pseudocode: stellar-core/src/overlay/PeerDoor.cpp

Listens for inbound TCP connections and hands accepted
sockets to the overlay manager. Each accepted connection
triggers the next accept in a chain.

CONST LISTEN_QUEUE_LIMIT = 100

### constructor

```
PeerDoor(app):
  mApp = app
  mAcceptor = new TCP acceptor on app IO context
```

### start

```
start():
  ASSERT: threadIsMain()

  GUARD app.config.RUN_STANDALONE   → return

  endpoint = tcp_v4 on app.config.PEER_PORT
  mAcceptor.open(endpoint.protocol)
  mAcceptor.set_option(reuse_address = true)
  mAcceptor.bind(endpoint)
  mAcceptor.listen(LISTEN_QUEUE_LIMIT)
  acceptNextPeer()
```

### close

```
close():
  if mAcceptor.is_open:
    "ignore errors when closing"
    mAcceptor.close()
```

### acceptNextPeer

```
acceptNextPeer():
  GUARD overlayManager.isShuttingDown   → return

  ioContext = if config.BACKGROUND_OVERLAY_PROCESSING:
               app.getOverlayIOContext()
             else:
               app.clock.getIOContext()

  sock = new TCPPeer::SocketType(ioContext, BUFSZ)

  mAcceptor.async_accept(sock, callback):
    ASSERT: threadIsMain()
    if error:
      acceptNextPeer()
    else:
      handleKnock(sock)
```

**Calls**: `handleKnock`

### handleKnock

```
handleKnock(socket):
  ASSERT: threadIsMain()

  peer = TCPPeer::accept(app, socket)
                          REF: TCPPeer::accept

  "still call to update metrics"
  overlayManager.maybeAddInboundConnection(peer)
                          REF: OverlayManager::maybeAddInboundConnection

  if peer is null:
    socket.close()

  acceptNextPeer()
```

**Calls**: `TCPPeer::accept`, `OverlayManager::maybeAddInboundConnection`, `acceptNextPeer`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 68     | 42         |
| Functions     | 4      | 4          |
