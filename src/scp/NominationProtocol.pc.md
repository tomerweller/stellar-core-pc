## Pseudocode: stellar-core/src/scp/NominationProtocol.cpp

Implements the SCP nomination protocol — the first phase of
Stellar Consensus Protocol where nodes nominate candidate
values. Nodes vote, accept, and promote values to candidate
status through federated voting, with round-based leader
election driving value selection.

---

### NominationProtocol (constructor)

```
NominationProtocol(slot):
  mSlot = slot
  mRoundNumber = 0
  mNominationStarted = false
  mTimerExpCount = 0
```

---

### isNewerStatement (by nodeID)

```
isNewerStatement(nodeID, st):
  old = mLatestNominations.find(nodeID)
  if old not found:
    → true
  → isNewerStatement(old.nominate(), st)
```

---

### Helper: isSubsetHelper

```
isSubsetHelper(p, v, notEqual):
  if p.size <= v.size:
    res = v includes all elements of p
    if res:
      notEqual = (p.size != v.size)
    else:
      notEqual = true
  else:
    notEqual = true
    res = false
  → res
```

---

### validateValue

```
validateValue(v):
  → driver.validateValue(slotIndex, v, true)
```

**Calls**: `SCPDriver::validateValue`  REF: SCPDriver::validateValue

---

### extractValidValue

```
extractValidValue(value):
  → driver.extractValidValue(slotIndex, value)
```

**Calls**: `SCPDriver::extractValidValue`  REF: SCPDriver::extractValidValue

---

### isNewerStatement (by nomination content)

```
isNewerStatement(oldst, st):
  grows = false

  if isSubsetHelper(oldst.votes, st.votes, g):
    grows = g
    if isSubsetHelper(oldst.accepted, st.accepted, g):
      grows = grows OR g
      "true only if one of the sets grew"
      → grows

  → false
```

---

### isSane

```
isSane(st):
  nom = st.pledges.nominate()

  GUARD (nom.votes.size + nom.accepted.size) == 0
    → false

  GUARD nom.votes is not strictly sorted
    → false

  GUARD nom.accepted is not strictly sorted
    → false

  → true
```

---

### recordEnvelope

"only called after a call to isNewerStatement
so safe to replace the mLatestNomination"

```
recordEnvelope(env):
  nodeID = env.statement.nodeID
  if nodeID not in mLatestNominations:
    mLatestNominations.insert(nodeID, env)
  else:
    mLatestNominations[nodeID] = env
  slot.recordStatement(env.statement)
```

**Calls**: `Slot::recordStatement`  REF: Slot::recordStatement

---

### emitNomination

```
emitNomination():
  st.nodeID = localNode.getNodeID()
  st.pledges.type = SCP_ST_NOMINATE
  nom.quorumSetHash = localNode.getQuorumSetHash()

  for each v in mVotes:
    nom.votes.append(v.getValue())
  for each a in mAccepted:
    nom.accepted.append(a.getValue())

  envelope = slot.createEnvelope(st)
  envW = driver.wrapEnvelope(envelope)

  result = slot.processEnvelope(envW, self=true)
  if result == VALID:
    if mLastEnvelope is null
       OR isNewerStatement(
            mLastEnvelope.nominate(), st.nominate()):
      mLastEnvelope = envW
      if slot.isFullyValidated():
        driver.emitEnvelope(envelope)
  else:
    "there is a bug in the application if it queued
     up a statement for itself that it considers
     invalid"
    raise "moved to a bad state (nomination)"
```

**Calls**: `Slot::createEnvelope`, `Slot::processEnvelope`, `SCPDriver::emitEnvelope`

---

### acceptPredicate

```
acceptPredicate(v, st):
  nom = st.pledges.nominate()
  → v is in nom.accepted
```

---

### applyAll

```
applyAll(nom, processor):
  for each v in nom.votes:
    processor(v)

  NOTE: "accepted" should be a subset of "votes",
        so this should no-op
  for each a in nom.accepted:
    if a not in nom.votes:
      processor(a)
```

---

### updateRoundLeaders

```
updateRoundLeaders():
  myQSet = localNode.getQuorumSet()
  localID = localNode.getNodeID()
  normalizeQSet(myQSet, exclude=localID)

  maxLeaderCount = 1  "includes self"
  NOTE: "node IDs here are unique (sane),
        so we can count by enumeration"
  forAllNodes(myQSet, lambda(cur):
    maxLeaderCount++
    → true)

  while mRoundLeaders.size < maxLeaderCount:
    newRoundLeaders = set()
    newRoundLeaders.insert(localID)
    topPriority = getNodePriority(localID, myQSet)

    forAllNodes(myQSet, lambda(cur):
      w = getNodePriority(cur, myQSet)
      if w > topPriority:
        topPriority = w
        newRoundLeaders.clear()
      if w == topPriority AND w > 0:
        newRoundLeaders.insert(cur)
      → true)

    if topPriority == 0:
      "No one had priority, all nodes would
       choose themselves resulting in timeout.
       Clear to allow fast timeout and retry."
      newRoundLeaders.clear()

    "Expand mRoundLeaders with newly computed"
    oldSize = mRoundLeaders.size
    mRoundLeaders.insert(newRoundLeaders...)

    if oldSize != mRoundLeaders.size:
      → return  "new leaders found"
    else:
      mRoundNumber++
      "fast timeout (would no-op)"
```

**Calls**: `getNodePriority`, `LocalNode::forAllNodes`, `normalizeQSet`

---

### hashNode

```
hashNode(isPriority, nodeID):
  ASSERT: mPreviousValue is not empty
  → driver.computeHashNode(
      slotIndex, mPreviousValue,
      isPriority, mRoundNumber, nodeID)
```

**Calls**: `SCPDriver::computeHashNode`

---

### hashValue

```
hashValue(value):
  ASSERT: mPreviousValue is not empty
  → driver.computeValueHash(
      slotIndex, mPreviousValue,
      mRoundNumber, value)
```

**Calls**: `SCPDriver::computeValueHash`

---

### getNodePriority

```
getNodePriority(nodeID, qset):
  w = driver.getNodeWeight(
    nodeID, qset,
    isLocal=(nodeID == localNode.getNodeID()))

  "if w > 0; w is inclusive here as
   0 <= hashNode <= UINT64_MAX"
  if w > 0 AND hashNode(false, nodeID) <= w:
    → hashNode(true, nodeID)
  else:
    → 0
```

**Calls**: `SCPDriver::getNodeWeight`, `hashNode`

---

### getNewValueFromNomination

"pick the highest value we don't have from the
leader, sorted using hashValue"

```
getNewValueFromNomination(nom):
  newVote = null
  newHash = 0
  foundValidValue = false

  pickValue = lambda(value):
    vl = validateValue(value)
    if vl == kFullyValidatedValue:
      valueToNominate = wrapValue(value)
    else:
      valueToNominate = extractValidValue(value)

    if valueToNominate is not null:
      foundValidValue = true
      if valueToNominate not in mVotes:
        curHash = hashValue(
          valueToNominate.getValue())
        if curHash >= newHash:
          newHash = curHash
          newVote = valueToNominate

  "First try accepted values"
  for each val in nom.accepted:
    pickValue(val)

  "Move on to votes if we have not found
   a valid accepted value"
  if not foundValidValue:
    for each val in nom.votes:
      pickValue(val)

  → newVote
```

**Calls**: `validateValue`, `extractValidValue`, `hashValue`

---

### processEnvelope

```
processEnvelope(envelope):
  st = envelope.statement
  nom = st.pledges.nominate()

  GUARD not isNewerStatement(st.nodeID, nom)
    → INVALID
  GUARD not isSane(st) → INVALID

  recordEnvelope(envelope)

  if mNominationStarted:
    modified = false
    newCandidates = false

    "Attempts to promote votes to accepted"
    for each v in nom.votes:
      vw = wrapValue(v)
      if vw in mAccepted:
        continue  "already accepted"

      if federatedAccept(
           vote_predicate = v in st.nominate().votes,
           accept_predicate = acceptPredicate(v),
           mLatestNominations):

        vl = validateValue(v)
        if vl == kFullyValidatedValue:
          MUTATE mAccepted insert vw
          MUTATE mVotes insert vw
          modified = true
        else:
          "the value made it pretty far: see if we
           can vote for a variation we consider valid"
          toVote = extractValidValue(v)
          if toVote is not null:
            if mVotes.insert(toVote) is new:
              modified = true

    "Attempts to promote accepted to candidates"
    for each a in mAccepted:
      if a in mCandidates:
        continue

      if federatedRatify(
           acceptPredicate(a.getValue()),
           mLatestNominations):
        MUTATE mCandidates insert a
        newCandidates = true
        "As soon as v has a candidate value,
         it must cease voting to nominate x
         for any new values x"
        driver.stopTimer(
          slotIndex, NOMINATION_TIMER)

    "Only take round leader votes if still
     looking for candidates"
    if mCandidates is empty
       AND st.nodeID in mRoundLeaders:
      newVote = getNewValueFromNomination(nom)
      if newVote is not null:
        MUTATE mVotes insert newVote
        modified = true
        driver.nominatingValue(
          slotIndex, newVote.getValue())

    if modified:
      emitNomination()

    if newCandidates:
      mLatestCompositeCandidate =
        driver.combineCandidates(
          slotIndex, mCandidates)
      driver.updatedCandidateValue(
        slotIndex,
        mLatestCompositeCandidate.getValue())
      slot.bumpState(
        mLatestCompositeCandidate.getValue(),
        false)

  → VALID
```

**Calls**: `recordEnvelope`, `Slot::federatedAccept`, `Slot::federatedRatify`, `validateValue`, `extractValidValue`, `getNewValueFromNomination`, `emitNomination`, `SCPDriver::combineCandidates`, `SCPDriver::updatedCandidateValue`, `Slot::bumpState`

---

### getStatementValues

```
getStatementValues(st):
  res = []
  applyAll(st.nominate(), lambda(v):
    res.append(v))
  → res
```

---

### nominate

"attempts to nominate a value for consensus"

"As soon as v has a candidate value, however,
it must cease voting to nominate x for any
new values x"

```
nominate(value, previousValue, timedout):
  GUARD mCandidates is not empty
    → false "already have a candidate"

  updated = false

  if timedout:
    mTimerExpCount++

  GUARD timedout AND not mNominationStarted
    → false "timed out before starting"

  mNominationStarted = true
  mPreviousValue = previousValue
  mRoundNumber++
  updateRoundLeaders()

  timeout = driver.computeTimeout(
    mRoundNumber, isNomination=true)

  "Add values from other round leaders"
  for each leader in mRoundLeaders:
    it = mLatestNominations.find(leader)
    if it found:
      lnmV = getNewValueFromNomination(
        it.statement.nominate())
      if lnmV is not null:
        mVotes.insert(lnmV)
        updated = true
        driver.nominatingValue(
          slotIndex, lnmV.getValue())

  "If we're leader, add our value if no votes yet"
  if localNode.getNodeID() in mRoundLeaders
     AND mVotes is empty:
    if mVotes.insert(value) is new:
      updated = true
      driver.nominatingValue(
        slotIndex, value.getValue())

  driver.setupTimer(
    slotIndex, NOMINATION_TIMER, timeout,
    lambda(): slot.nominate(
      value, previousValue, true))

  if updated:
    emitNomination()

  → updated
```

**Calls**: `updateRoundLeaders`, `getNewValueFromNomination`, `emitNomination`, `SCPDriver::computeTimeout`, `SCPDriver::setupTimer`, `SCPDriver::nominatingValue`

---

### stopNomination

```
stopNomination():
  mNominationStarted = false
```

---

### getLeaders

```
getLeaders():
  → mRoundLeaders
```

---

### getJsonInfo

```
getJsonInfo():
  ret.roundnumber = mRoundNumber
  ret.started = mNominationStarted
  ret.X = [v.getValue() for v in mVotes]
  ret.Y = [v.getValue() for v in mAccepted]
  ret.Z = [v.getValue() for v in mCandidates]
  → ret
```

---

### getState

```
getState(nodeID, selfAlreadyMovedOn):
  state = AGREE

  if nodeID == localNode.getNodeID():
    "always mark myself as AGREE"
    → AGREE

  enoughTimeHasPassed =
    mTimerExpCount >= NUM_TIMEOUTS_THRESHOLD
    OR selfAlreadyMovedOn

  it = mLatestNominations.find(nodeID)
  if it not found:
    if enoughTimeHasPassed:
      → MISSING
    else:
      "Not enough time to call this node missing"
      → NO_INFO

  "We have information on this node"
  if enoughTimeHasPassed AND mLastEnvelope exists:
    other_accepted = it.nominate().accepted
    my_accepted = mLastEnvelope.nominate().accepted

    isSubset = isSubsetHelper(
      other_accepted, my_accepted, notEq)
    if isSubset:
      if notEq:
        "I've accepted values they haven't"
        → DELAYED
    else:
      "They accepted a value I haven't;
       likely I'll never accept it"
      → DISAGREE

  → state  (AGREE)
```

---

### setStateFromEnvelope

```
setStateFromEnvelope(e):
  GUARD mNominationStarted
    → raise "Cannot set state after nomination
             is started"

  recordEnvelope(e)
  nom = e.statement.nominate()

  for each a in nom.accepted:
    MUTATE mAccepted insert wrapValue(a)
  for each v in nom.votes:
    MUTATE mVotes insert wrapValue(v)

  mLastEnvelope = e
```

---

### processCurrentState

```
processCurrentState(callback, forceSelf):
  for each (nodeID, env) in mLatestNominations:
    "only return messages for self if slot
     is fully validated"
    if forceSelf
       OR nodeID != localNodeID
       OR slot.isFullyValidated():
      if not callback(env.getEnvelope()):
        → false
  → true
```

---

### getLatestMessage

```
getLatestMessage(id):
  it = mLatestNominations.find(id)
  if it found:
    → it.getEnvelope()
  → null
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~720   | ~310       |
| Functions     | 22     | 22         |
