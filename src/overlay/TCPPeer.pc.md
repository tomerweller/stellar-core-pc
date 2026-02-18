## Pseudocode: stellar-core/src/overlay/TCPPeer.cpp

TCP transport layer for a single peer connection. Handles
socket setup (initiate/accept), async scatter-gather writing,
buffered synchronous + async reading with flow-control
throttling, XDR deserialization, and graceful shutdown with
delayed socket close. Supports both main-thread and
background-thread execution models.

### TCPPeer (constructor)

```
ASSERT: threadIsMain()
initialize Peer base with role
store socket, ip address
if role == REMOTE_CALLED_US:
  MUTATE liveInboundPeersCounter += 1
```

### initiate

```
ASSERT: threadIsMain()
ASSERT: address.type == IPv4

select ioContext based on
  BACKGROUND_OVERLAY_PROCESSING config
create socket with ioContext
create TCPPeer(app, WE_CALLED_REMOTE, socket, address)
initialize peer with address

async_connect(endpoint):
  on completion:
    GUARD weak reference expired → return
    ASSERT: not main thread (or not background)
    GUARD shouldAbort → return

    if no error:
      set TCP_NODELAY on socket
      set linger(off, 0) on socket

    finalEc = first non-ok error code
    connectHandler(finalEc)

→ result
```

**Calls**: `Peer::initialize`, `Peer::connectHandler`

### accept

```
ASSERT: threadIsMain()

extract remote IP from socket
if ip is empty:
  → null

if not overlayManager.haveSpaceForConnection(ip):
  → null

set TCP_NODELAY on socket
set linger(off, 0) on socket

if no socket errors:
  create TCPPeer(app, REMOTE_CALLED_US, socket, ip)
  initialize peer with PeerBareAddress(ip, 0)

  if useBackgroundThread:
    post to overlay thread: startRead()
  else:
    startRead()
else:
  → null

→ result
```

**Calls**: `OverlayManager::haveSpaceForConnection`, `Peer::initialize`

### ~TCPPeer (destructor)

```
ASSERT: threadIsMain()
cancelTimers()
if role == REMOTE_CALLED_US:
  MUTATE liveInboundPeersCounter -= 1

if socket exists:
  cancel pending socket operations (ignore errors)
  close socket (ignore errors)
```

### sendMessage

```
ASSERT: not main thread (or not background)

create TimestampedMessage with:
  enqueuedTime = now
  message = xdrBytes
  msgPtr = msgPtr
append to writeQueue

if not currently writing:
  set writing = true
  messageSender()
```

### shutdown

"Gracefully shut down connection: pushes a FIN packet
into TCP"

```
ASSERT: not main thread (or not background)

shutdown socket (both directions, ignore errors)

schedule in background:
  close socket (ignore errors)
```

### messageSender

"Take a snapshot of writeQueue into writeBuffers as
asio::const_buffers, then issue a single multi-buffer
scatter-gather async_write"

```
ASSERT: not main thread (or not background)

if writeQueue is empty:
  set writing = false
  return

ASSERT: writeBuffers is empty

now = clock.now()
expectedLength = 0
maxQueueSize = MAX_BATCH_WRITE_COUNT
ASSERT: maxQueueSize > 0
maxTotalBytes = MAX_BATCH_WRITE_BYTES

for each timestampedMsg in writeQueue:
  set issuedTime = now
  sz = message.raw_size()
  add buffer(raw_data, sz) to writeBuffers
  expectedLength += sz
  record enqueuedTime of last write
  if expectedLength >= maxTotalBytes:
    break
  if --maxQueueSize == 0:
    break

record metric: asyncWrite

async_write(socket, writeBuffers):
  on completion(ec, length):
    ASSERT: not main thread (or not background)
    if expectedLength != length:
      drop("error during async_write")
      return

    writeHandler(ec, length, writeBuffers.size)

    --- Record write timing and collect sent messages ---
    now = clock.now()
    i = writeQueue.begin()
    sentMessages = empty FloodQueues
    while writeBuffers not empty:
      set completedTime = now
      recordWriteTiming(metrics)
      if isFloodMessage(msg):
        priority = getMessagePriority(msg)
        append msg to sentMessages[priority]
      advance i
      pop writeBuffer

    erase writeQueue[begin..i]

    "cleanup outbound queues"
    flowControl.processSentMessages(sentMessages)

    if no error:
      messageSender()   NOTE: recursive send loop
```

**Calls**: `FlowControl::processSentMessages`, `FlowControl::getMessagePriority`, `OverlayManager::isFloodMessage`

### TimestampedMessage::recordWriteTiming

```
qdelay = issuedTime - enqueuedTime
wdelay = completedTime - issuedTime
update metrics: writeQueueDelay(qdelay)
update metrics: asyncWriteDelay(wdelay)
```

### writeHandler

```
ASSERT: not main thread (or not background)

MUTATE lastWrite = now

if error:
  if isConnected:
    record metric: errorWrite
  drop("error during write")
else if bytes_transferred != 0:
  record metric: messageWrite(messages_transferred)
  record metric: byteWrite(bytes_transferred)
```

### noteErrorReadHeader

```
receivedBytes(nbytes, false)
record metric: errorRead
drop("error reading message header: " + ec.message)
```

### noteShortReadHeader

```
receivedBytes(nbytes, false)
record metric: errorRead
drop("short read of message header")
```

### noteFullyReadHeader

```
receivedBytes(HDRSZ, false)
```

### noteErrorReadBody

```
receivedBytes(nbytes, false)
record metric: errorRead
drop("error reading message body: " + ec.message)
```

### noteShortReadBody

```
receivedBytes(nbytes, false)
record metric: errorRead
drop("short read of message body")
```

### noteFullyReadBody

```
receivedBytes(nbytes, true)
```

### scheduleRead

"Post to the peer-specific Scheduler a call to
startRead; throttled to balance input across peers"

```
GUARD flowControl.isThrottled → return
ASSERT: canRead()
GUARD shouldAbort → return

if useBackgroundThread:
  post to overlay thread: startRead()
else:
  post to main thread: startRead()
```

### startRead

"Read large buffers from TCP synchronously when
possible, fall back to async_read when needed"

```
ASSERT: not main thread (or not background)
ASSERT: canRead()
GUARD shouldAbort → return

clear incomingHeader
resize incomingHeader to HDRSZ

--- Synchronous read loop ---
while socket.in_avail >= HDRSZ:
  read header synchronously
  if header read error:
    noteErrorReadHeader(); return
  if header bytes != HDRSZ:
    noteShortReadHeader(); return

  length = getIncomingMsgLength()

  if socket.in_avail >= length:
    noteFullyReadHeader()

    if length == 0:
      return   NOTE: peer will be dropped

    resize incomingBody to length
    read body synchronously
    if body read error:
      noteErrorReadBody(); return
    if body bytes != length:
      noteShortReadBody(); return

    noteFullyReadBody(length)
    if not recvMessage():
      return

    if flowControl.maybeThrottleRead():
      "Break and wait until more capacity frees up"
      return
    if not useBackgroundThread
       AND app.shouldYield():
      break
  else:
    "Header read synchronously but not enough
    data for body"
    ASSERT: canRead()
    readHeaderHandler(no_error, HDRSZ)
    return

--- After synchronous loop ---
if socket.in_avail < HDRSZ:
  record metric: asyncRead
  async_read(socket, incomingHeader):
    → readHeaderHandler(ec, length)
else:
  "Broke out early via shouldYield"
  ASSERT: threadIsMain()
  scheduleRead()
```

**Calls**: `FlowControl::maybeThrottleRead`, `Peer::recvAuthenticatedMessage`

### getIncomingMsgLength

```
ASSERT: header.size == HDRSZ

"Parse 4-byte XDR record header"
length = header[0] & 0x7F   NOTE: clear continuation bit
length = (length << 8) | header[1]
length = (length << 8) | header[2]
length = (length << 8) | header[3]

if length <= 0
   OR (not authenticated AND length > MAX_UNAUTH_MESSAGE_SIZE)
   OR length > MAX_MESSAGE_SIZE:
  record metric: errorRead
  drop("error during read")
  length = 0

→ length
```

### connected

```
startRead()
```

### readHeaderHandler

```
ASSERT: not main thread (or not background)

if error:
  noteErrorReadHeader(bytes, error)
else if bytes != HDRSZ:
  noteShortReadHeader(bytes)
else:
  noteFullyReadHeader()
  expectedLength = getIncomingMsgLength()
  if expectedLength != 0:
    resize incomingBody to expectedLength
    async_read(socket, incomingBody):
      → readBodyHandler(ec, length, expectedLength)
```

### readBodyHandler

```
ASSERT: not main thread (or not background)

if error:
  noteErrorReadBody(bytes, error)
else if bytes != expectedLength:
  noteShortReadBody(bytes)
else:
  noteFullyReadBody(bytes)
  if not recvMessage():
    return
  clear incomingHeader
  "Bounce off per-peer scheduler to balance input"
  if flowControl.maybeThrottleRead():
    return
  scheduleRead()
```

### recvMessage

```
ASSERT: not main thread (or not background)
ASSERT: canRead()

try:
  deserialize incomingBody as AuthenticatedMessage
  valid = Peer::recvAuthenticatedMessage(am)
catch xdr_runtime_error:
  errorMsg = "received corrupt XDR"
catch CryptoError:
  errorMsg = "crypto error"

if errorMsg not empty:
  schedule on appropriate thread:
    sendErrorAndDrop(ERR_DATA, errorMsg)
  → false

→ valid
```

**Calls**: `Peer::recvAuthenticatedMessage`, `Peer::sendErrorAndDrop`

### drop

"drop can be initiated from any thread and is
thread-safe"

```
"Attempts to set dropStarted to true atomically"
if dropStarted was already true:
  return   NOTE: already dropping

schedule on main thread:
  shutdownAndRemovePeer(reason, direction)
  "Close the socket with a delay"
  cancel recurrentTimer
  set recurrentTimer to 5 seconds
  on timer expiry:
    schedule in background: shutdown()
```

**Calls**: `Peer::shutdownAndRemovePeer`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~840   | ~280       |
| Functions     | 24     | 24         |
