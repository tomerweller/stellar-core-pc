## Pseudocode: stellar-core/src/scp/BallotProtocol.cpp

The SCP ballot protocol implementation. Drives federated
voting through four phases: accept-prepared, confirm-prepared,
accept-commit, confirm-commit (externalize). Implements the
ballot protocol from the SCP whitepaper (Feb 2016).

CONST MAX_ADVANCE_SLOT_RECURSION = 50
  // max transitions from processing one message

STATE_MACHINE: BallotProtocol
  STATES: [PREPARE, CONFIRM, EXTERNALIZE]
  TRANSITIONS:
    PREPARE → CONFIRM: setAcceptCommit (accept commit)
    CONFIRM → EXTERNALIZE: setConfirmCommit (confirm commit)
    EXTERNALIZE → (terminal)

Fields:
  mSlot              — owning Slot reference
  mHeardFromQuorum   — bool, heard from quorum at current counter
  mPhase             — current SCP phase
  mCurrentBallot     — current ballot (b)
  mPrepared          — highest accepted-prepared ballot (p)
  mPreparedPrime     — 2nd highest prepared, incompatible with p (p')
  mHighBallot        — highest confirmed-prepared ballot (h)
  mCommit            — lowest confirmed-prepared / commit ballot (c)
  mValueOverride     — locked value once confirmed prepared
  mLatestEnvelopes   — map<NodeID, envelope> of latest per-node
  mLastEnvelope      — last envelope we processed for self
  mLastEnvelopeEmit  — last envelope we actually emitted
  mCurrentMessageLevel — recursion depth counter
  mTimerExpCount     — number of timer expirations

---

### Constructor

```
BallotProtocol(slot):
  mSlot = slot
  mHeardFromQuorum = false
  mPhase = SCP_PHASE_PREPARE
  mCurrentMessageLevel = 0
  mTimerExpCount = 0
```

---

### isNewerStatement (by NodeID)

```
isNewerStatement(nodeID, st):
  old = mLatestEnvelopes.find(nodeID)
  if old not found:
    → true
  → isNewerStatement(old.statement, st)
```

---

### isNewerStatement (by statement pair)

"total ordering described in SCP paper."

```
isNewerStatement(oldst, st):
  t = st.pledges.type

  "statement type (PREPARE < CONFIRM < EXTERNALIZE)"
  if oldst.type != t:
    → oldst.type < t

  if t == EXTERNALIZE:
    "can't have duplicate EXTERNALIZE statements"
    → false

  if t == CONFIRM:
    "sorted by (b, p, p', h) (p' = 0 implicitly)"
    comp = compareBallots(oldC.ballot, c.ballot)
    if comp < 0: → true
    if comp == 0:
      if oldC.nPrepared == c.nPrepared:
        → oldC.nH < c.nH
      else:
        → oldC.nPrepared < c.nPrepared

  if t == PREPARE:
    "Lexicographical order: (b, p, p', h)"
    comp = compareBallots(old.ballot, new.ballot)
    if comp < 0: → true
    if comp == 0:
      comp = compareBallots(old.prepared, new.prepared)
      if comp < 0: → true
      if comp == 0:
        comp = compareBallots(old.preparedPrime,
                              new.preparedPrime)
        if comp < 0: → true
        if comp == 0:
          → old.nH < new.nH

  → false
```

---

### recordEnvelope

```
recordEnvelope(env):
  upsert mLatestEnvelopes[env.nodeID] = env
  mSlot.recordStatement(env.statement)
```

**Calls**: `Slot::recordStatement`

---

### processEnvelope

```
processEnvelope(envelope, self):
  ASSERT: envelope.slotIndex == mSlot.slotIndex

  GUARD not isStatementSane(statement, self)
    → INVALID
  GUARD not isNewerStatement(nodeID, statement)
    → INVALID

  validationRes = validateValues(statement)
  GUARD validationRes == kInvalidValue
    → INVALID

  if mPhase != EXTERNALIZE:
    if validationRes == kMaybeValidValue:
      mSlot.setFullyValidated(false)
    recordEnvelope(envelope)
    advanceSlot(statement)
    → VALID

  "note: this handles also our own messages"
  "in particular our final EXTERNALIZE message"
  ASSERT: mPhase == EXTERNALIZE
  if mCommit.ballot.value ==
     getWorkingBallot(statement).value:
    recordEnvelope(envelope)
    → VALID

  → INVALID
```

**Calls**: `isStatementSane`, `isNewerStatement`, `validateValues`, `recordEnvelope`, `advanceSlot`, `getWorkingBallot`

---

### isStatementSane

```
isStatementSane(st, self):
  qSet = mSlot.getQuorumSetFromStatement(st)
  GUARD qSet is null or not sane → false

  switch st.type:
    case PREPARE:
      "self is allowed to have b = 0
       (as long as it never gets emitted)"
      GUARD not self and p.ballot.counter == 0
        → false
      GUARD p' and p exist and
            not areBallotsLessAndIncompatible(p', p)
        → false
      GUARD nH != 0 and
            (not p or nH > p.counter)
        → false
      "c != 0 -> c <= h <= b"
      GUARD nC != 0 and
            not (nH != 0 and b.counter >= nH >= nC)
        → false

    case CONFIRM:
      "c <= h <= b"
      GUARD c.ballot.counter == 0    → false
      GUARD c.nH > c.ballot.counter  → false
      GUARD c.nCommit > c.nH         → false

    case EXTERNALIZE:
      GUARD e.commit.counter == 0    → false
      GUARD e.nH < e.commit.counter  → false

  → true
```

**Calls**: `Slot::getQuorumSetFromStatement`, `isQuorumSetSane`

---

### abandonBallot

```
abandonBallot(n):
  v = mSlot.getLatestCompositeCandidate()
  if v is null or empty:
    if mCurrentBallot:
      v = mCurrentBallot.value
  GUARD v is null or empty → false

  if n == 0:
    → bumpState(v, force=true)
  else:
    → bumpState(v, n)
```

**Calls**: `bumpState`

---

### bumpState (force variant)

```
bumpState(value, force):
  if not force and mCurrentBallot:
    → false
  n = mCurrentBallot
      ? mCurrentBallot.counter + 1
      : 1
  → bumpState(value, n)
```

---

### bumpState (counter variant)

```
bumpState(value, n):
  GUARD mPhase not in {PREPARE, CONFIRM}
    → false

  newb.counter = n
  if mValueOverride:
    "we use the value that we saw confirmed
     prepared or that we at least voted to
     commit to"
    newb.value = mValueOverride.value
  else:
    newb.value = value

  updated = updateCurrentValue(newb)
  if updated:
    emitCurrentStateStatement()
    checkHeardFromQuorum()
  → updated
```

**Calls**: `updateCurrentValue`, `emitCurrentStateStatement`, `checkHeardFromQuorum`

---

### updateCurrentValue

"updates the local state based to the specified ballot
 (that could be a prepared ballot) enforcing invariants"

```
updateCurrentValue(ballot):
  GUARD mPhase not in {PREPARE, CONFIRM}
    → false

  if not mCurrentBallot:
    bumpToBallot(ballot, check=true)
    → true (after checkInvariants)

  ASSERT: compareBallots(mCurrentBallot, ballot) <= 0

  if mCommit and not compatible(mCommit, ballot):
    → false

  comp = compareBallots(mCurrentBallot, ballot)
  if comp < 0:
    bumpToBallot(ballot, check=true)
    checkInvariants()
    → true
  if comp > 0:
    "attempt to bump to a smaller value"
    → false

  checkInvariants()
  → false
```

**Calls**: `bumpToBallot`, `checkInvariants`

---

### bumpToBallot

```
bumpToBallot(ballot, check):
  "bumpToBallot should be never called once
   we committed."
  ASSERT: mPhase != EXTERNALIZE

  if check:
    "We should move mCurrentBallot monotonically only"
    ASSERT: not mCurrentBallot or
            compareBallots(ballot, mCurrentBallot) >= 0

  gotBumped = not mCurrentBallot or
    mCurrentBallot.counter != ballot.counter

  if not mCurrentBallot:
    driver.startedBallotProtocol(slotIndex, ballot)

  MUTATE mCurrentBallot = makeBallot(ballot)

  "invariant: h.value = b.value"
  if mHighBallot and not compatible(
       mCurrentBallot, mHighBallot):
    MUTATE mHighBallot = null
    "invariant: c set only when h is set"
    MUTATE mCommit = null

  if gotBumped:
    MUTATE mHeardFromQuorum = false
```

**Calls**: `SCPDriver::startedBallotProtocol`

---

### startBallotProtocolTimer

```
startBallotProtocolTimer():
  timeout = driver.computeTimeout(
    mCurrentBallot.counter, isNomination=false)
  driver.setupTimer(slotIndex, BALLOT_PROTOCOL_TIMER,
    timeout, → ballotProtocolTimerExpired)
```

---

### stopBallotProtocolTimer

```
stopBallotProtocolTimer():
  driver.setupTimer(slotIndex, BALLOT_PROTOCOL_TIMER,
    zero, null)
```

---

### ballotProtocolTimerExpired

```
ballotProtocolTimerExpired():
  mTimerExpCount++
  abandonBallot(0)
```

---

### createStatement

```
createStatement(type):
  checkInvariants()

  switch type:
    case PREPARE:
      p.quorumSetHash = localNode.quorumSetHash
      if mCurrentBallot: p.ballot = mCurrentBallot
      if mCommit:    p.nC = mCommit.counter
      if mPrepared:  p.prepared = mPrepared
      if mPreparedPrime: p.preparedPrime = mPreparedPrime
      if mHighBallot: p.nH = mHighBallot.counter

    case CONFIRM:
      c.quorumSetHash = localNode.quorumSetHash
      c.ballot = mCurrentBallot
      c.nPrepared = mPrepared.counter
      c.nCommit = mCommit.counter
      c.nH = mHighBallot.counter

    case EXTERNALIZE:
      e.commit = mCommit
      e.nH = mHighBallot.counter
      e.commitQuorumSetHash = localNode.quorumSetHash

  → statement
```

---

### emitCurrentStateStatement

```
emitCurrentStateStatement():
  t = phase_to_statement_type(mPhase)

  statement = createStatement(t)
  envelope = mSlot.createEnvelope(statement)

  canEmit = mCurrentBallot != null

  "if we generate the same envelope, don't process
   it again. this can occur when updating h in
   PREPARE phase as statements only keep track of
   h.n (but h.x could be different)"
  lastEnv = mLatestEnvelopes.find(localNodeID)

  if lastEnv not found or lastEnv != envelope:
    envW = driver.wrapEnvelope(envelope)
    if mSlot.processEnvelope(envW, self=true) == VALID:
      if canEmit and (no mLastEnvelope or
          isNewerStatement(mLastEnvelope, envelope)):
        mLastEnvelope = envW
        "this will no-op if invoked from advanceSlot
         as advanceSlot consolidates all messages sent"
        sendLatestEnvelope()
    else:
      "there is a bug in the application if it
       queued up a statement for itself that it
       considers invalid"
      ABORT "moved to a bad state (ballot protocol)"
```

**Calls**: `createStatement`, `Slot::createEnvelope`, `Slot::processEnvelope`, `sendLatestEnvelope`

---

### checkInvariants

```
checkInvariants():
  switch mPhase:
    case PREPARE: (no extra checks)
    case CONFIRM, EXTERNALIZE:
      ASSERT: mCurrentBallot exists
      ASSERT: mPrepared exists
      ASSERT: mCommit exists
      ASSERT: mHighBallot exists

  if mCurrentBallot:
    ASSERT: mCurrentBallot.counter != 0
  if mPrepared and mPreparedPrime:
    ASSERT: areBallotsLessAndIncompatible(
              mPreparedPrime, mPrepared)
  if mHighBallot:
    ASSERT: mCurrentBallot exists
    ASSERT: areBallotsLessAndCompatible(
              mHighBallot, mCurrentBallot)
  if mCommit:
    ASSERT: mCurrentBallot exists
    ASSERT: areBallotsLessAndCompatible(
              mCommit, mHighBallot)
    ASSERT: areBallotsLessAndCompatible(
              mHighBallot, mCurrentBallot)
```

---

### getPrepareCandidates

```
getPrepareCandidates(hint):
  "collect hint ballots by statement type"
  switch hint.type:
    case PREPARE:
      add prep.ballot, prep.prepared, prep.preparedPrime
    case CONFIRM:
      add (con.nPrepared, con.ballot.value)
      add (UINT32_MAX, con.ballot.value)
    case EXTERNALIZE:
      add (UINT32_MAX, ext.commit.value)

  candidates = {}
  "process hint ballots from highest to lowest"
  while hintBallots not empty:
    topVote = pop highest from hintBallots

    "find candidates that may have been prepared"
    for each (node, envelope) in mLatestEnvelopes:
      switch envelope.type:
        case PREPARE:
          if lessAndCompatible(prep.ballot, topVote):
            add prep.ballot
          if prep.prepared and
             lessAndCompatible(prepared, topVote):
            add prepared
          if prep.preparedPrime and
             lessAndCompatible(preparedPrime, topVote):
            add preparedPrime
        case CONFIRM:
          if compatible(topVote, con.ballot):
            add topVote
            if con.nPrepared < topVote.counter:
              add (con.nPrepared, topVote.value)
        case EXTERNALIZE:
          if compatible(topVote, ext.commit):
            add topVote

  → candidates
```

---

### updateCurrentIfNeeded

```
updateCurrentIfNeeded(h):
  if not mCurrentBallot or
     compareBallots(mCurrentBallot, h) < 0:
    bumpToBallot(h, check=true)
    → true
  → false
```

---

### attemptAcceptPrepared

```
attemptAcceptPrepared(hint):
  GUARD mPhase not in {PREPARE, CONFIRM}
    → false

  candidates = getPrepareCandidates(hint)

  "see if we can accept any, starting with highest"
  for each ballot in candidates (descending):
    if mPhase == CONFIRM:
      "only consider the ballot if it may help us
       increase p (note: at this point, p ~ c)"
      if not lessAndCompatible(mPrepared, ballot):
        continue
      ASSERT: compatible(mCommit, ballot)

    "if ballot <= p' ballot is neither a candidate
     for p nor p'"
    if mPreparedPrime and
       compareBallots(ballot, mPreparedPrime) <= 0:
      continue

    if mPrepared:
      "if ballot is already covered by p, skip"
      if lessAndCompatible(ballot, mPrepared):
        continue

    accepted = federatedAccept(
      voted: node voted/accepted ballot,
      accepted: hasPreparedBallot(ballot, st))
    if accepted:
      → setAcceptPrepared(ballot)

  → false
```

**Calls**: `getPrepareCandidates`, `federatedAccept`, `hasPreparedBallot`, `setAcceptPrepared`

---

### setAcceptPrepared

```
setAcceptPrepared(ballot):
  didWork = setPrepared(ballot)

  "check if we also need to clear 'c'"
  if mCommit and mHighBallot:
    if (mPrepared and lessAndIncompatible(
          mHighBallot, mPrepared))
       or (mPreparedPrime and lessAndIncompatible(
          mHighBallot, mPreparedPrime)):
      ASSERT: mPhase == PREPARE
      MUTATE mCommit = null
      didWork = true

  if didWork:
    driver.acceptedBallotPrepared(slotIndex, ballot)
    emitCurrentStateStatement()
  → didWork
```

**Calls**: `setPrepared`, `SCPDriver::acceptedBallotPrepared`, `emitCurrentStateStatement`

---

### attemptConfirmPrepared

```
attemptConfirmPrepared(hint):
  GUARD mPhase != PREPARE       → false
  GUARD mPrepared is null       → false

  candidates = getPrepareCandidates(hint)

  "find highest ballot that is ratified prepared"
  newH = null
  for each ballot in candidates (descending):
    if mHighBallot and
       compareBallots(mHighBallot, ballot) >= 0:
      break

    ratified = federatedRatify(
      hasPreparedBallot(ballot, st))
    if ratified:
      newH = ballot
      break

  if newH not found:
    → false

  "step (3) from the paper: find newC"
  newC = (0, "")
  b = mCurrentBallot or empty ballot
  if not mCommit and
     (not mPrepared or
      not lessAndIncompatible(newH, mPrepared)) and
     (not mPreparedPrime or
      not lessAndIncompatible(newH, mPreparedPrime)):
    "continue where we left off (cur is at newH)"
    for each ballot in candidates (descending, cont):
      if compareBallots(ballot, b) < 0:
        break
      "c and h must be compatible"
      if not lessAndCompatible(ballot, newH):
        continue
      ratified = federatedRatify(
        hasPreparedBallot(ballot, st))
      if ratified:
        newC = ballot
      else:
        break

  → setConfirmPrepared(newC, newH)
```

**Calls**: `getPrepareCandidates`, `federatedRatify`, `hasPreparedBallot`, `setConfirmPrepared`

---

### Helper: commitPredicate

```
commitPredicate(ballot, check_interval, st):
  switch st.type:
    case PREPARE:
      → false
    case CONFIRM:
      if compatible(ballot, c.ballot):
        → c.nCommit <= check.first
          and check.second <= c.nH
    case EXTERNALIZE:
      if compatible(ballot, e.commit):
        → e.commit.counter <= check.first
  → false
```

---

### setConfirmPrepared

```
setConfirmPrepared(newC, newH):
  didWork = false

  "remember newH's value"
  MUTATE mValueOverride = wrap(newH.value)

  "we don't set c/h if we're not on a
   compatible ballot"
  if not mCurrentBallot or
     compatible(mCurrentBallot, newH):
    if not mHighBallot or
       compareBallots(newH, mHighBallot) > 0:
      MUTATE mHighBallot = makeBallot(newH)
      didWork = true

    if newC.counter != 0:
      ASSERT: mCommit is null
      MUTATE mCommit = makeBallot(newC)
      didWork = true

    if didWork:
      driver.confirmedBallotPrepared(slotIndex, newH)

  "always perform step (8) with the computed
   value of h"
  didWork = updateCurrentIfNeeded(newH) or didWork

  if didWork:
    emitCurrentStateStatement()
  → didWork
```

**Calls**: `updateCurrentIfNeeded`, `SCPDriver::confirmedBallotPrepared`, `emitCurrentStateStatement`

---

### findExtendedInterval

```
findExtendedInterval(candidate, boundaries, pred):
  "iterate through interesting boundaries,
   starting from the top"
  for each b in boundaries (descending):
    if candidate.first == 0:
      "first, find the high bound"
      cur = (b, b)
    else if b > candidate.second:
      continue  // invalid
    else:
      cur = (b, candidate.second)

    if pred(cur):
      candidate = cur
    else if candidate.first != 0:
      "could not extend further"
      break
```

---

### getCommitBoundariesFromStatements

```
getCommitBoundariesFromStatements(ballot):
  boundaries = {}
  for each envelope in mLatestEnvelopes:
    switch envelope.type:
      case PREPARE:
        if compatible(ballot, p.ballot):
          if p.nC != 0:
            add p.nC, p.nH
      case CONFIRM:
        if compatible(ballot, c.ballot):
          add c.nCommit, c.nH
      case EXTERNALIZE:
        if compatible(ballot, e.commit):
          add e.commit.counter, e.nH, UINT32_MAX
  → boundaries
```

---

### attemptAcceptCommit

```
attemptAcceptCommit(hint):
  GUARD mPhase not in {PREPARE, CONFIRM}
    → false

  "extracts value from hint"
  switch hint.type:
    case PREPARE:
      GUARD prep.nC == 0 → false
      ballot = (prep.nH, prep.ballot.value)
    case CONFIRM:
      ballot = (con.nH, con.ballot.value)
    case EXTERNALIZE:
      ballot = (ext.nH, ext.commit.value)

  if mPhase == CONFIRM:
    GUARD not compatible(ballot, mHighBallot)
      → false

  pred = (cur_interval) →
    federatedAccept(
      voted: node voted commit on cur_interval,
      accepted: commitPredicate(ballot, cur, st))

  boundaries = getCommitBoundariesFromStatements(ballot)
  GUARD boundaries empty → false

  candidate = (0, 0)
  findExtendedInterval(candidate, boundaries, pred)

  if candidate.first != 0:
    if mPhase != CONFIRM or
       candidate.second > mHighBallot.counter:
      c = (candidate.first, ballot.value)
      h = (candidate.second, ballot.value)
      → setAcceptCommit(c, h)

  → false
```

**Calls**: `getCommitBoundariesFromStatements`, `findExtendedInterval`, `federatedAccept`, `commitPredicate`, `setAcceptCommit`

---

### setAcceptCommit

```
setAcceptCommit(c, h):
  didWork = false

  "remember h's value"
  MUTATE mValueOverride = wrap(h.value)

  if not mHighBallot or not mCommit or
     mHighBallot != h or mCommit != c:
    MUTATE mCommit = makeBallot(c)
    MUTATE mHighBallot = makeBallot(h)
    didWork = true

  if mPhase == PREPARE:
    MUTATE mPhase = CONFIRM
    if mCurrentBallot and
       not lessAndCompatible(h, mCurrentBallot):
      bumpToBallot(h, check=false)
    MUTATE mPreparedPrime = null
    didWork = true

  if didWork:
    updateCurrentIfNeeded(mHighBallot)
    driver.acceptedCommit(slotIndex, h)
    emitCurrentStateStatement()
  → didWork
```

**Calls**: `bumpToBallot`, `updateCurrentIfNeeded`, `SCPDriver::acceptedCommit`, `emitCurrentStateStatement`

---

### Helper: statementBallotCounter

```
statementBallotCounter(st):
  switch st.type:
    case PREPARE:     → prep.ballot.counter
    case CONFIRM:     → con.ballot.counter
    case EXTERNALIZE: → UINT32_MAX
```

---

### Helper: hasVBlockingSubsetStrictlyAheadOf

```
hasVBlockingSubsetStrictlyAheadOf(localNode, map, n):
  → LocalNode.isVBlocking(
      localNode.quorumSet, map,
      filter: statementBallotCounter(st) > n)
```

REF: LocalNode::isVBlocking

---

### attemptBump

"Step 9 from the paper (Feb 2016):"
"If ∃ S ⊆ M such that the set of senders {v_m | m ∈ S}
 is v-blocking and ∀m ∈ S, b_m.n > b_v.n, then set
 b <- <n, z> where n is the lowest counter for which
 no such S exists."

```
attemptBump():
  GUARD mPhase not in {PREPARE, CONFIRM}
    → false

  localCounter = mCurrentBallot
    ? mCurrentBallot.counter : 0

  "First check to see if this condition applies
   at all."
  if not hasVBlockingSubsetStrictlyAheadOf(
       localNode, mLatestEnvelopes, localCounter):
    → false

  "Collect all possible counters we might need
   to advance to."
  allCounters = {}
  for each envelope in mLatestEnvelopes:
    c = statementBallotCounter(envelope)
    if c > localCounter:
      allCounters.insert(c)

  "find minimal n at which no v-blocking subset
   is strictly ahead"
  for each n in allCounters (ascending):
    if not hasVBlockingSubsetStrictlyAheadOf(
         localNode, mLatestEnvelopes, n):
      → abandonBallot(n)

  → false
```

**Calls**: `hasVBlockingSubsetStrictlyAheadOf`, `abandonBallot`

---

### attemptConfirmCommit

```
attemptConfirmCommit(hint):
  GUARD mPhase != CONFIRM         → false
  GUARD not mHighBallot or not mCommit → false

  "extracts value from hint"
  switch hint.type:
    case PREPARE:     → false
    case CONFIRM:
      ballot = (con.nH, con.ballot.value)
    case EXTERNALIZE:
      ballot = (ext.nH, ext.commit.value)

  GUARD not compatible(ballot, mCommit) → false

  boundaries = getCommitBoundariesFromStatements(
    ballot)
  candidate = (0, 0)

  pred = (cur_interval) →
    federatedRatify(
      commitPredicate(ballot, cur, st))

  findExtendedInterval(candidate, boundaries, pred)

  if candidate.first != 0:
    c = (candidate.first, ballot.value)
    h = (candidate.second, ballot.value)
    → setConfirmCommit(c, h)

  → false
```

**Calls**: `getCommitBoundariesFromStatements`, `findExtendedInterval`, `federatedRatify`, `commitPredicate`, `setConfirmCommit`

---

### setConfirmCommit

```
setConfirmCommit(c, h):
  MUTATE mCommit = makeBallot(c)
  MUTATE mHighBallot = makeBallot(h)
  updateCurrentIfNeeded(mHighBallot)

  MUTATE mPhase = EXTERNALIZE

  emitCurrentStateStatement()
  mSlot.stopNomination()

  driver.valueExternalized(slotIndex,
    mCommit.ballot.value)
  → true
```

**Calls**: `updateCurrentIfNeeded`, `emitCurrentStateStatement`, `Slot::stopNomination`, `SCPDriver::valueExternalized`

---

### Helper: hasPreparedBallot

```
hasPreparedBallot(ballot, st):
  switch st.type:
    case PREPARE:
      → (p.prepared and
         lessAndCompatible(ballot, p.prepared))
        or (p.preparedPrime and
         lessAndCompatible(ballot, p.preparedPrime))
    case CONFIRM:
      prepared = (c.nPrepared, c.ballot.value)
      → lessAndCompatible(ballot, prepared)
    case EXTERNALIZE:
      → compatible(ballot, e.commit)
```

---

### getCompanionQuorumSetHashFromStatement

```
getCompanionQuorumSetHashFromStatement(st):
  switch st.type:
    case PREPARE:     → prep.quorumSetHash
    case CONFIRM:     → con.quorumSetHash
    case EXTERNALIZE: → ext.commitQuorumSetHash
```

---

### getWorkingBallot

```
getWorkingBallot(st):
  switch st.type:
    case PREPARE:     → prep.ballot
    case CONFIRM:     → (con.nCommit, con.ballot.value)
    case EXTERNALIZE: → ext.commit
```

---

### setPrepared

"p and p' are the two highest prepared and
 incompatible ballots"

```
setPrepared(ballot):
  didWork = false
  if mPrepared exists:
    comp = compareBallots(mPrepared, ballot)
    if comp < 0:
      "as we're replacing p, we see if we
       should also replace p'"
      if not compatible(mPrepared, ballot):
        MUTATE mPreparedPrime = copy of mPrepared
      MUTATE mPrepared = makeBallot(ballot)
      didWork = true
    else if comp > 0:
      "check if we should update only p'"
      if not mPreparedPrime or
         (compareBallots(mPreparedPrime, ballot) < 0
          and not compatible(mPrepared, ballot)):
        MUTATE mPreparedPrime = makeBallot(ballot)
        didWork = true
  else:
    MUTATE mPrepared = makeBallot(ballot)
    didWork = true
  → didWork
```

---

### compareBallots (optional pointers)

```
compareBallots(b1_opt, b2_opt):
  if both exist:    → compareBallots(b1, b2)
  if only b1:       → 1
  if only b2:       → -1
  if neither:       → 0
```

---

### compareBallots (values)

```
compareBallots(b1, b2):
  "ballots are also strictly ordered by value"
  if b1.counter < b2.counter: → -1
  if b1.counter > b2.counter: → 1
  if b1.value < b2.value:     → -1
  if b1.value > b2.value:     → 1
  → 0
```

---

### Helper: areBallotsCompatible

```
areBallotsCompatible(b1, b2):
  → b1.value == b2.value
```

---

### Helper: areBallotsLessAndIncompatible

```
areBallotsLessAndIncompatible(b1, b2):
  → compareBallots(b1, b2) <= 0
    and not compatible(b1, b2)
```

---

### Helper: areBallotsLessAndCompatible

```
areBallotsLessAndCompatible(b1, b2):
  → compareBallots(b1, b2) <= 0
    and compatible(b1, b2)
```

---

### setStateFromEnvelope

```
setStateFromEnvelope(e):
  GUARD mCurrentBallot exists
    → ABORT "Cannot set state after starting
             ballot protocol"

  recordEnvelope(e)
  mLastEnvelope = e
  mLastEnvelopeEmit = mLastEnvelope

  switch e.type:
    case PREPARE:
      bumpToBallot(prep.ballot, check=true)
      if prep.prepared:
        mPrepared = makeBallot(prepared)
      if prep.preparedPrime:
        mPreparedPrime = makeBallot(preparedPrime)
      if prep.nH:
        mHighBallot = makeBallot(nH, b.value)
      if prep.nC:
        mCommit = makeBallot(nC, b.value)
      MUTATE mPhase = PREPARE

    case CONFIRM:
      bumpToBallot(c.ballot, check=true)
      mPrepared = makeBallot(c.nPrepared, v)
      mHighBallot = makeBallot(c.nH, v)
      mCommit = makeBallot(c.nCommit, v)
      MUTATE mPhase = CONFIRM

    case EXTERNALIZE:
      bumpToBallot((UINT32_MAX, v), check=true)
      mPrepared = makeBallot(UINT32_MAX, v)
      mHighBallot = makeBallot(ext.nH, v)
      mCommit = makeBallot(ext.commit)
      MUTATE mPhase = EXTERNALIZE
```

---

### processCurrentState

```
processCurrentState(f, forceSelf):
  for each (nodeID, envelope) in mLatestEnvelopes:
    "only return messages for self if the slot
     is fully validated"
    if forceSelf or nodeID != localNodeID
       or mSlot.isFullyValidated():
      if not f(envelope):
        → false
  → true
```

---

### getLatestMessage

```
getLatestMessage(id):
  it = mLatestEnvelopes.find(id)
  if found: → envelope pointer
  → null
```

---

### getExternalizingState

```
getExternalizingState():
  if mPhase != EXTERNALIZE:
    → empty

  res = []
  for each (nodeID, envelope) in mLatestEnvelopes:
    if nodeID != localNodeID:
      "good approximation: statements with the
       value that externalized"
      if compatible(getWorkingBallot(st),
                    mCommit.ballot):
        add envelope to res
    else if mSlot.isFullyValidated():
      add envelope to res
  → res
```

---

### advanceSlot

```
advanceSlot(hint):
  mCurrentMessageLevel++

  GUARD mCurrentMessageLevel >= MAX_ADVANCE_SLOT_RECURSION
    → ABORT "maximum number of transitions reached"

  "attempt* methods will queue up messages, causing
   advanceSlot to be called recursively"
  "done in order so that we follow the steps from
   the white paper in order allowing the state
   to be updated properly"

  didWork = false
  didWork = attemptAcceptPrepared(hint) or didWork
  didWork = attemptConfirmPrepared(hint) or didWork
  didWork = attemptAcceptCommit(hint) or didWork
  didWork = attemptConfirmCommit(hint) or didWork

  "only bump after we're done with everything else"
  if mCurrentMessageLevel == 1:
    do:
      "attemptBump may invoke advanceSlot recursively"
      didBump = attemptBump()
      didWork = didBump or didWork
    while didBump

    checkHeardFromQuorum()

  mCurrentMessageLevel--

  if didWork:
    sendLatestEnvelope()
```

**Calls**: `attemptAcceptPrepared`, `attemptConfirmPrepared`, `attemptAcceptCommit`, `attemptConfirmCommit`, `attemptBump`, `checkHeardFromQuorum`, `sendLatestEnvelope`

---

### getStatementValues

```
getStatementValues(st):
  values = {}
  switch st.type:
    case PREPARE:
      if prep.ballot.counter != 0:
        add prep.ballot.value
      if prep.prepared:  add prepared.value
      if prep.preparedPrime: add preparedPrime.value
    case CONFIRM:
      add con.ballot.value
    case EXTERNALIZE:
      add ext.commit.value
  → values
```

---

### validateValues

```
validateValues(st):
  values = getStatementValues(st)
  if values empty:
    → kInvalidValue

  res = accumulate over values:
    start with kFullyValidatedValue
    for each value:
      if current level > kInvalidValue:
        tr = driver.validateValue(slotIndex, v, false)
        level = min(tr, level)
  → res
```

**Calls**: `getStatementValues`, `SCPDriver::validateValue`

---

### sendLatestEnvelope

```
sendLatestEnvelope():
  "emit current envelope if needed"
  if mCurrentMessageLevel == 0 and
     mLastEnvelope exists and
     mSlot.isFullyValidated():
    if not mLastEnvelopeEmit or
       mLastEnvelope != mLastEnvelopeEmit:
      mLastEnvelopeEmit = mLastEnvelope
      driver.emitEnvelope(mLastEnvelopeEmit)
```

**Calls**: `SCPDriver::emitEnvelope`

---

### federatedAccept

```
federatedAccept(voted, accepted):
  → mSlot.federatedAccept(
      voted, accepted, mLatestEnvelopes)
```

REF: Slot::federatedAccept

---

### federatedRatify

```
federatedRatify(voted):
  → mSlot.federatedRatify(voted, mLatestEnvelopes)
```

REF: Slot::federatedRatify

---

### checkHeardFromQuorum

"this method is safe to call regardless of the
 transitions of the other nodes on the network:
 we guarantee that other nodes can only transition
 to higher counters (messages are ignored upstream)
 therefore the local node will not flip flop between
 'seen' and 'not seen' for a given counter"

```
checkHeardFromQuorum():
  if not mCurrentBallot:
    return

  if LocalNode.isQuorum(
       localNode.quorumSet, mLatestEnvelopes,
       getQuorumSetFromStatement,
       filter: if PREPARE then
         mCurrentBallot.counter <= prep.ballot.counter
       else true):
    oldHQ = mHeardFromQuorum
    MUTATE mHeardFromQuorum = true
    if not oldHQ:
      "if we transition from not heard -> heard,
       we start the timer"
      driver.ballotDidHearFromQuorum(
        slotIndex, mCurrentBallot)
      if mPhase != EXTERNALIZE:
        startBallotProtocolTimer()
    if mPhase == EXTERNALIZE:
      stopBallotProtocolTimer()
  else:
    MUTATE mHeardFromQuorum = false
    stopBallotProtocolTimer()
```

**Calls**: `LocalNode::isQuorum`, `SCPDriver::ballotDidHearFromQuorum`, `startBallotProtocolTimer`, `stopBallotProtocolTimer`

---

### getState

```
getState(nodeID, selfAlreadyMovedOn):
  if nodeID == localNodeID:
    → AGREE

  it = mLatestEnvelopes.find(nodeID)
  if not found:
    if mTimerExpCount >= NUM_TIMEOUTS_THRESHOLD
       or selfAlreadyMovedOn:
      → MISSING
    else:
      → NO_INFO

  if mLastEnvelopeEmit:
    externalized = st.type == EXTERNALIZE
    confirmedCommit = st.type == CONFIRM and
      st.confirm.ballot.counter == UINT32_MAX
    if mPhase == EXTERNALIZE and
       (not externalized or not confirmedCommit)
       and selfAlreadyMovedOn:
      → DELAYED

    selfAcceptedConfirm =
      mPhase in {CONFIRM, EXTERNALIZE}
    otherAcceptedConfirm =
      st.type in {CONFIRM, EXTERNALIZE}

    if selfAcceptedConfirm and otherAcceptedConfirm
       and not compatible(
         getWorkingBallot(st),
         getWorkingBallot(selfSt)):
      "n has accepted to commit a different
       value than mine!"
      → DISAGREE

  → AGREE
```

---

### getJsonQuorumInfo

```
getJsonQuorumInfo(id, summary, fullKeys):
  stateit = mLatestEnvelopes.find(id)
  if not found:
    phase = "unknown"
    if id == localNodeID:
      qSetHash = localNode.quorumSetHash
  else:
    extract phase, ballot, qSetHash from statement

  qSet = driver.getQSet(qSetHash)
  if not qSet:
    phase = "expired"
    → ret

  f = LocalNode.findClosestVBlocking(
    qSet, mLatestEnvelopes,
    filter: compatible(getWorkingBallot(st), b),
    excludeNode: id)

  ret["fail_at"] = f.size
  if not summary:
    ret["fail_with"] = f as string keys
    ret["value"] = localNode.toJson(qSet, fullKeys)
  ret["hash"] = hexAbbrev(qSetHash)
  → ret
```

REF: LocalNode::findClosestVBlocking

---

### getLocalState

```
getLocalState():
  → formatted string:
    "i: {slot} | {phase} | b: {current}
     | p: {prepared} | p': {preparedPrime}
     | h: {high} | c: {commit}
     | M: {envelopes.size}"
```

---

### getJsonInfo

```
getJsonInfo():
  ret["heard"] = mHeardFromQuorum
  ret["ballot"] = ballotToStr(mCurrentBallot)
  ret["phase"] = phaseNames[mPhase]
  ret["state"] = getLocalState()
  → ret
```

---

### makeBallot

```
makeBallot(ballot):
  → new SCPBallotWrapper(
      ballot.counter, driver.wrapValue(ballot.value))
```

---

### ballotToStr

```
ballotToStr(ballot):
  if ballot exists:
    → scp.ballotToStr(ballot)
  → "(<null_ballot>)"
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~2200  | ~700       |
| Functions     | 42     | 42         |
