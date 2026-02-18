## Pseudocode: stellar-core/src/scp/SCP.cpp

Top-level SCP controller. Manages known slots, routes
envelopes to the correct Slot, and provides quorum info
reporting.

CONST NUM_SLOTS_TO_CHECK_FOR_REPORTING = (impl)

### Constructor

```
function SCP(driver, nodeID, isValidator, qSetLocal):
  mDriver = driver
  mLocalNode = new LocalNode(
    nodeID, isValidator, qSetLocal, driver)
    REF: LocalNode::LocalNode
```

### receiveEnvelope

```
function receiveEnvelope(envelope):
  slotIndex = envelope.statement.slotIndex
  → getSlot(slotIndex, create=true)
      .processEnvelope(envelope, self=false)
    REF: Slot::processEnvelope
```

### nominate

```
function nominate(slotIndex, value, previousValue):
  ASSERT: isValidator()
  → getSlot(slotIndex, create=true)
      .nominate(value, previousValue, timedout=false)
    REF: Slot::nominate
```

### stopNomination

```
function stopNomination(slotIndex):
  slot = getSlot(slotIndex, create=false)
  if slot: slot.stopNomination()
```

### getSlot

```
function getSlot(slotIndex, create):
  if slotIndex in mKnownSlots:
    → mKnownSlots[slotIndex]
  else if create:
    slot = new Slot(slotIndex, self)
    mKnownSlots[slotIndex] = slot
    → slot
  else:
    → null
```

### purgeSlots

```
function purgeSlots(maxSlotIndex, slotToKeep):
  for each slot in mKnownSlots
      where index < maxSlotIndex:
    if slot.index == slotToKeep:
      skip
    else:
      erase slot
```

### getState

```
function getState(node, slotIndex):
  for k in 0..NUM_SLOTS_TO_CHECK_FOR_REPORTING:
    if slotIndex <= k: break
    slot = getSlot(slotIndex - k, create=false)
    if slot:
      selfAlreadyMovedOn = (k > 0)
      s = slot.getState(node, selfAlreadyMovedOn)
      if s != NO_INFO: → s

  "We have no messages from this node in N slots"
  → MISSING
```

### getJsonQuorumInfo

```
function getJsonQuorumInfo(id, summary, fullKeys,
    index):
  if mKnownSlots is empty: → empty
  if index == 0: index = last known slot

  slot = getSlot(index, create=false)
  if not slot: → empty

  ret = slot.getJsonQuorumInfo(id, summary, fullKeys)
  qSet = localNode.quorumSet

  "Categorize each node's state"
  for each node in qSet (all nodes):
    state = getState(node, index)
    if summary:
      increment counter for state category
    else:
      append node key to category list

  if summary:
    disagree/missing/delayed/agree = counts
  ret["ledger"] = index
  → ret
```

### getMissingNodes

```
function getMissingNodes(id, index):
  if index == 0: index = last known slot
  if getSlot(index, false):
    qSet = localNode.quorumSet
    for each node in qSet:
      if getState(node, index) == MISSING:
        result.add(node)
  → result
```

### isNewerNominationOrBallotSt

```
function isNewerNominationOrBallotSt(oldSt, newSt):
  GUARD oldSt.slotIndex != newSt.slotIndex
    or oldSt.nodeID != newSt.nodeID → false

  slot = getSlot(oldSt.slotIndex, create=false)
  if slot:
    → slot.isNewerNominationOrBallotSt(oldSt, newSt)
  → false
```

### Slot delegation methods

```
function setStateFromEnvelope(slotIndex, e):
  slot = getSlot(slotIndex, create=true)
  slot.setStateFromEnvelope(e)

function processCurrentState(slotIndex, f, forceSelf):
  slot = getSlot(slotIndex, create=false)
  if slot: slot.processCurrentState(f, forceSelf)

function getLatestMessagesSend(slotIndex):
  slot = getSlot(slotIndex, create=false)
  → slot ? slot.getLatestMessagesSend() : []

function getExternalizingState(slotIndex):
  slot = getSlot(slotIndex, create=false)
  → slot ? slot.getExternalizingState() : []

function isSlotFullyValidated(slotIndex):
  slot = getSlot(slotIndex, create=false)
  → slot ? slot.isFullyValidated() : false

function gotVBlocking(slotIndex):
  slot = getSlot(slotIndex, create=false)
  → slot ? slot.gotVBlocking() : false
```

### Iteration helpers

```
function processSlotsAscendingFrom(startingSlot, f):
  for each slot from startingSlot ascending:
    if not f(slot.index): break

function processSlotsDescendingFrom(startingSlot, f):
  for each slot from startingSlot descending:
    if not f(slot.index): break
```

### getLatestMessage

```
function getLatestMessage(nodeID):
  for each slot in mKnownSlots (newest first):
    res = slot.getLatestMessage(nodeID)
    if res != null: → res
  → null
```

### envToStr

```
function envToStr(st, fullKeys):
  qSetHash = getCompanionQuorumSetHash(st)
  nodeId = driver.toStrKey(st.nodeID, fullKeys)

  switch st.type:
    case PREPARE:
      format: "PREPARE | D: qSetHash |
        b: ballot | p: prepared |
        p': preparedPrime | c.n | h.n"
    case CONFIRM:
      format: "CONFIRM | D: qSetHash |
        b: ballot | p.n | c.n | h.n"
    case EXTERNALIZE:
      format: "EXTERNALIZE | c: commit |
        h.n | (lastD): qSetHash"
    case NOMINATE:
      format: "NOMINATE | D: qSetHash |
        X: {votes} | Y: {accepted}"
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 510    | 162        |
| Functions     | 25     | 25         |
