## Pseudocode: stellar-core/src/scp/Slot.cpp

A single SCP consensus slot. Orchestrates nomination
and ballot protocol for one slot index, tracks
statement history, and implements federated
accept/ratify.

### Constructor

```
function Slot(slotIndex, scp):
  mSlotIndex = slotIndex
  mSCP = scp
  mBallotProtocol = BallotProtocol(self)
  mNominationProtocol = NominationProtocol(self)
  mFullyValidated = scp.localNode.isValidator
  mGotVBlocking = false
```

### processEnvelope

```
function processEnvelope(envelope, self):
  ASSERT: envelope.slotIndex == mSlotIndex

  st = envelope.statement
  prev = (getLatestMessage(st.nodeID) != null)

  if st.type == SCP_ST_NOMINATE:
    res = nominationProtocol.processEnvelope(
      envelope)
      REF: NominationProtocol::processEnvelope
  else:
    res = ballotProtocol.processEnvelope(
      envelope, self)
      REF: BallotProtocol::processEnvelope

  if not prev and res == VALID:
    maybeSetGotVBlocking()

  → res
```

### setStateFromEnvelope

```
function setStateFromEnvelope(env):
  e = env.envelope
  GUARD e.nodeID != localNodeID
    or e.slotIndex != mSlotIndex → log, return

  prev = (getLatestMessage(e.nodeID) != null)

  if e.type == SCP_ST_NOMINATE:
    nominationProtocol.setStateFromEnvelope(env)
  else:
    ballotProtocol.setStateFromEnvelope(env)

  if not prev:
    maybeSetGotVBlocking()
```

### getLatestMessage

```
function getLatestMessage(nodeID):
  m = ballotProtocol.getLatestMessage(nodeID)
  if m == null:
    m = nominationProtocol.getLatestMessage(nodeID)
  → m
```

### getLatestMessagesSend

```
function getLatestMessagesSend():
  res = []
  if mFullyValidated:
    e = nominationProtocol.lastMessageSend
    if e: res.append(e)
    e = ballotProtocol.lastMessageSend
    if e: res.append(e)
  → res
```

### isNewerNominationOrBallotSt

```
function isNewerNominationOrBallotSt(oldSt, newSt):
  oldNom = (oldSt.type == SCP_ST_NOMINATE)
  newNom = (newSt.type == SCP_ST_NOMINATE)

  GUARD oldNom != newNom → false

  if oldNom:
    → NominationProtocol.isNewerStatement(
        oldSt, newSt)
  else:
    → BallotProtocol.isNewerStatement(
        oldSt, newSt)
```

### processCurrentState

```
function processCurrentState(f, forceSelf):
  nominationProtocol.processCurrentState(
    f, forceSelf)
  and then (short-circuit)
  ballotProtocol.processCurrentState(f, forceSelf)
```

### nominate / stopNomination / bumpState

```
function nominate(value, previousValue, timedout):
  → nominationProtocol.nominate(
      value, previousValue, timedout)

function stopNomination():
  nominationProtocol.stopNomination()

function bumpState(value, force):
  → ballotProtocol.bumpState(value, force)

function abandonBallot():
  → ballotProtocol.abandonBallot(0)
```

### createEnvelope

```
function createEnvelope(statement):
  envelope.statement = statement
  envelope.statement.nodeID = localNodeID
  envelope.statement.slotIndex = slotIndex
  driver.signEnvelope(envelope)
  → envelope
```

### getCompanionQuorumSetHashFromStatement

```
function getCompanionQuorumSetHashFromStatement(st):
  switch st.type:
    case PREPARE:  → st.prepare.quorumSetHash
    case CONFIRM:  → st.confirm.quorumSetHash
    case EXTERNALIZE:
      → st.externalize.commitQuorumSetHash
    case NOMINATE: → st.nominate.quorumSetHash
```

### getStatementValues

```
function getStatementValues(st):
  if st.type == SCP_ST_NOMINATE:
    → NominationProtocol.getStatementValues(st)
  else:
    → BallotProtocol.getStatementValues(st)
```

### getQuorumSetFromStatement

```
function getQuorumSetFromStatement(st):
  if st.type == SCP_ST_EXTERNALIZE:
    → getSingletonQSet(st.nodeID)
      REF: LocalNode::getSingletonQSet
  else:
    h = quorumSetHash from statement
    → driver.getQSet(h)
```

### federatedAccept

```
function federatedAccept(voted, accepted, envs):
  "Checks if the nodes that claimed to accept
   the statement form a v-blocking set"
  if isVBlocking(localNode.qSet, envs, accepted):
    → true
    REF: LocalNode::isVBlocking

  "Checks if the set of nodes that accepted or
   voted for it form a quorum"
  ratifyFilter = accepted(st) or voted(st)
  if isQuorum(localNode.qSet, envs,
      getQuorumSetFromStatement, ratifyFilter):
    → true
    REF: LocalNode::isQuorum

  → false
```

### federatedRatify

```
function federatedRatify(voted, envs):
  → isQuorum(localNode.qSet, envs,
      getQuorumSetFromStatement, voted)
    REF: LocalNode::isQuorum
```

### maybeSetGotVBlocking

```
function maybeSetGotVBlocking():
  if mGotVBlocking: return

  nodes = []
  for each nodeID in localNode.qSet (all nodes):
    if getLatestMessage(nodeID) exists:
      nodes.append(nodeID)

  mGotVBlocking = isVBlocking(qSet, nodes)
    REF: LocalNode::isVBlocking
```

### getState

```
function getState(node, selfAlreadyMovedOn):
  b = ballotProtocol.getState(node,
    selfAlreadyMovedOn)
  if b != NO_INFO: → b
  → nominationProtocol.getState(node,
    selfAlreadyMovedOn)
```

### recordStatement

```
function recordStatement(st):
  mStatementsHistory.append(
    {timestamp: now, statement: st,
     validated: mFullyValidated})
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 450    | 158        |
| Functions     | 22     | 22         |
