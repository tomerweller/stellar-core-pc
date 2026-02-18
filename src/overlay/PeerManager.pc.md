## Pseudocode: stellar-core/src/overlay/PeerManager.cpp

Persists peer addresses in a SQLite database with failure
counts, next-attempt times, and peer type. Provides random
peer loading for gossip and connection attempts, and manages
back-off logic for failed connections.

```
CONST BATCH_SIZE = 1000
CONST MAX_FAILURES = 10
CONST SECONDS_PER_BACKOFF = 10
CONST MAX_BACKOFF_EXPONENT = 10

enum PeerRecordFlags:
  PEER_RECORD_FLAGS_PREFERRED = 1
```

### Helper: ipToXdr

```
split ip string on "."
for each of 4 octets:
  ret[n] = parsed octet value
if n != 4:
  error "ipToXdr: failed"
```

### toXdr

```
result.port = address.port
result.ip.type = IPv4
ipToXdr(address.ip, result.ip.ipv4)
result.numFailures = 0
→ result
```

### PeerManager (constructor)

```
create outboundPeersToSend =
  RandomPeerSource(maxFailures(MAX_FAILURES, outbound=true))
create inboundPeersToSend =
  RandomPeerSource(maxFailures(MAX_FAILURES, outbound=false))
```

### loadRandomPeers

```
size = max(size, BATCH_SIZE)

--- Build WHERE clause from query ---
conditions = []
if query.useNextAttempt:
  add "nextattempt <= :nextattempt"
if query.maxNumFailures has value:
  add "numfailures <= :maxFailures"
if query.typeFilter == ANY_OUTBOUND:
  add "type != :inboundType"
else:
  add "type = :type"

ASSERT: conditions not empty
where = join conditions with " AND "

count = countPeers(where, bindings)
if count == 0:
  → empty list

maxOffset = count > size ? count - size : 0
offset = random(0, maxOffset)
result = loadPeers(size, offset, where, bindings)
shuffle(result)
→ result
```

**Calls**: `countPeers`, `loadPeers`

### removePeersWithManyFailures

```
ASSERT: threadIsMain()
sql = "DELETE FROM peers
       WHERE numfailures >= :minNumFailures"
if address provided:
  sql += " AND ip = :ip"
execute sql
```

### getPeersToSend

```
keep = peer → not private AND peer != address

peers = outboundPeersToSend.getRandomPeers(size, keep)
if peers.size < size:
  inbound = inboundPeersToSend.getRandomPeers(
    size - peers.size, keep)
  append inbound to peers

→ peers
```

**Calls**: `RandomPeerSource::getRandomPeers`

### load

```
sql = "SELECT numfailures, nextattempt, type
       FROM peers WHERE ip = :ip AND port = :port"
execute sql

if not found in database:
  result.nextAttempt = now
  result.type = INBOUND

→ (result, inDatabase)
```

### store

```
if inDatabase:
  sql = "UPDATE peers SET nextattempt=:v1,
         numfailures=:v2, type=:v3
         WHERE ip=:v4 AND port=:v5"
else:
  sql = "INSERT INTO peers
         (nextattempt, numfailures, type, ip, port)
         VALUES (:v1, :v2, :v3, :v4, :v5)"

execute sql
if affected_rows != 1:
  log error "PeerManager::store failed"
```

### update (TypeUpdate)

```
switch type:
  ENSURE_OUTBOUND:
    if peer.type == INBOUND:
      MUTATE peer.type = OUTBOUND
  SET_PREFERRED:
    MUTATE peer.type = PREFERRED
  ENSURE_NOT_PREFERRED:
    if peer.type == PREFERRED:
      MUTATE peer.type = OUTBOUND
  default:
    error "unsupported TypeUpdate"
```

### Helper: computeBackoff

```
backoffCount = min(MAX_BACKOFF_EXPONENT, numFailures)
nsecs = random() % ((1 << backoffCount)
                     * SECONDS_PER_BACKOFF) + 1
→ nsecs seconds
```

### update (BackOffUpdate)

```
switch backOff:
  HARD_RESET:
    MUTATE peer.numFailures = 0
    MUTATE peer.nextAttempt = now

  RESET:
    MUTATE peer.numFailures = 0
    MUTATE peer.nextAttempt = now + computeBackoff(0)

  INCREASE:
    MUTATE peer.numFailures += 1
    MUTATE peer.nextAttempt =
      now + computeBackoff(peer.numFailures)

  default:
    error "unsupported BackOffUpdate"
```

### ensureExists

```
(record, inDatabase) = load(address)
if not inDatabase:
  store(address, record, inDatabase=false)
```

### Helper: getTypeUpdate

```
isPreferredInDB = (peer.type == PREFERRED)

switch observedType:
  PREFERRED:
    → SET_PREFERRED

  OUTBOUND:
    if isPreferredInDB AND preferredTypeKnown:
      "Downgrade to outbound if peer is
       definitely not preferred"
      → ENSURE_NOT_PREFERRED
    else:
      "Maybe upgrade to outbound, or keep preferred"
      → ENSURE_OUTBOUND

  INBOUND:
    "Either keep inbound type, or downgrade
     preferred to outbound"
    → ENSURE_NOT_PREFERRED

  default:
    error "unsupported PeerType"
```

### update (address, PeerType, preferredTypeKnown)

```
(record, inDb) = load(address)
typeUpdate = getTypeUpdate(record, observedType,
                           preferredTypeKnown)
update(record, typeUpdate)
store(address, record, inDb)
```

### update (address, BackOffUpdate)

```
(record, inDb) = load(address)
update(record, backOff)
store(address, record, inDb)
```

### update (address, PeerType, preferredTypeKnown, BackOffUpdate)

```
(record, inDb) = load(address)
typeUpdate = getTypeUpdate(record, observedType,
                           preferredTypeKnown)
update(record, typeUpdate)
update(record, backOff)
store(address, record, inDb)
```

### countPeers

```
sql = "SELECT COUNT(*) FROM peers WHERE " + where
bind parameters
execute sql
→ count
```

### loadPeers

```
sql = "SELECT ip, port FROM peers
       WHERE " + where + " LIMIT :limit OFFSET :offset"
bind parameters
execute sql
for each row:
  if ip not empty AND port > 0:
    append PeerBareAddress(ip, port) to result
→ result
```

### dropAll

```
execute "DROP TABLE IF EXISTS peers"
execute kSQLCreateStatement
```

### loadAllPeers

```
sql = "SELECT ip, port, nextattempt,
       numfailures, type FROM peers"
execute sql
for each row:
  append (PeerBareAddress(ip, port), record) to result
→ result
```

### storePeers

```
begin transaction
for each (address, record) in peers:
  store(address, record, inDatabase=false)
commit transaction
```

### kSQLCreateStatement

```
"CREATE TABLE peers (
  ip            VARCHAR(15) NOT NULL,
  port          INT ... CHECK (port > 0 AND port <= 65535),
  nextattempt   TIMESTAMP NOT NULL,
  numfailures   INT ... CHECK (numfailures >= 0),
  type          INT NOT NULL,
  PRIMARY KEY (ip, port)
)"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~620   | ~195       |
| Functions     | 18     | 18         |
