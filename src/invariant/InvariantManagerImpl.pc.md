## Pseudocode: stellar-core/src/invariant/InvariantManagerImpl.cpp

Central manager for registering, enabling, and running invariant
checks at various lifecycle points (operation apply, bucket apply,
ledger commit, state snapshot). Handles failure reporting and
periodic snapshot scheduling.

### getJsonInfo

```
getJsonInfo():
  lock mFailureInformationMutex
  failures = {}
  for each (name, info) in mFailureInformation:
    failures[name].last_failed_on_ledger =
      info.lastFailedOnLedger
    failures[name].last_failed_with_message =
      info.lastFailedWithMessage
  if failures not empty:
    failures["count"] = mInvariantFailureCount
  → failures
```

### getEnabledInvariants

```
getEnabledInvariants():
  → list of getName() for each in mEnabled
```

### isBucketApplyInvariantEnabled

```
isBucketApplyInvariantEnabled():
  → any invariant in mEnabled where
    name == "BucketListIsConsistentWithDatabase"
```

### checkOnBucketApply

```
checkOnBucketApply(bucket, ledger, level,
                   isCurr, shadowedKeys):
  oldestLedger =
    isCurr ? oldestLedgerInCurr(ledger, level)
           : oldestLedgerInSnap(ledger, level)
  newestLedger = oldestLedger - 1 +
    (isCurr ? sizeOfCurr(ledger, level)
            : sizeOfSnap(ledger, level))

  for each invariant in mEnabled:
    result = invariant.checkOnBucketApply(
      bucket, oldestLedger,
      newestLedger, shadowedKeys)
    if result not empty:
      message = format invariant failure
      onInvariantFailure(invariant, message,
        ledger)
```

**Calls**: [onInvariantFailure](#oninvariantfailure)

### checkAfterAssumeState

```
checkAfterAssumeState(newestLedger):
  for each invariant in mEnabled:
    result = invariant.checkAfterAssumeState(
      newestLedger)
    if result not empty:
      message = format invariant failure
      onInvariantFailure(invariant, message, 0)
```

**Calls**: [onInvariantFailure](#oninvariantfailure)

### checkOnOperationApply

```
checkOnOperationApply(operation, opres,
    ltxDelta, events, app):
  for each invariant in mEnabled:
    @version(<8):
      if invariant.name !=
         "EventsAreConsistentWithEntryDiffs":
        continue

    result = invariant.checkOnOperationApply(
      operation, opres, ltxDelta, events, app)
    if result not empty:
      message = format invariant failure
        with operation details
      onInvariantFailure(invariant, message,
        ltxDelta.header.current.ledgerSeq)
```

**Calls**: [onInvariantFailure](#oninvariantfailure)

### checkOnLedgerCommit

```
checkOnLedgerCommit(lclLiveState,
    lclHotArchiveState,
    persistentEvictedFromLive,
    tempAndTTLEvictedFromLive,
    restoredFromArchive,
    restoredFromLiveState):
  for each invariant in mEnabled:
    result = invariant.checkOnLedgerCommit(
      lclLiveState, lclHotArchiveState,
      persistentEvictedFromLive,
      tempAndTTLEvictedFromLive,
      restoredFromArchive,
      restoredFromLiveState)
    if result not empty:
      message = format invariant failure
      onInvariantFailure(invariant, message,
        lclLiveState.getLedgerSeq() + 1)
```

**Calls**: [onInvariantFailure](#oninvariantfailure)

### registerInvariant

```
registerInvariant(invariant):
  name = invariant.getName()
  GUARD name already in mInvariants
    → throw "already registered"
  mInvariants[name] = invariant
```

### enableInvariant

```
enableInvariant(invPattern):
  GUARD invPattern empty
    → throw "must be non empty"

  r = compile regex(invPattern, icase)

  enabledSome = false
  for each (name, inv) in mInvariants:
    if regex_match(name, r):
      GUARD inv already in mEnabled
        → throw "already enabled"
      enabledSome = true
      mEnabled.push(inv)

  GUARD NOT enabledSome
    → throw "pattern did not match any"
```

### start

```
start(ledgerManager):
  ASSERT: threadIsMain()
  if config.INVARIANT_EXTRA_CHECKS:
    scheduleSnapshotTimer()
```

**Calls**: [scheduleSnapshotTimer](#schedulesnapshottimer)

### onInvariantFailure

```
onInvariantFailure(invariant, message, ledger):
  mInvariantFailureCount.inc()
  lock mFailureInformationMutex
  mFailureInformation[invariant.name] =
    {ledger, message}
  handleInvariantFailure(invariant.isStrict,
    message)
```

**Calls**: [handleInvariantFailure](#handleinvariantfailure)

### handleInvariantFailure

```
handleInvariantFailure(isStrict, message):
  if isStrict:
    throw InvariantDoesNotHold(message)
  else:
    log error
```

### runStateSnapshotInvariant

"The snapshot invariant is triggered periodically"
"based on wall clock time. On the next ledger close,"
"LedgerManager will copy the required state, then"
"call this function in a background thread."

```
runStateSnapshotInvariant(ledgerState,
    inMemorySnapshot):
  mStateSnapshotInvariantRunning = true
  mShouldRunStateSnapshotInvariant = false
  defer: mStateSnapshotInvariantRunning = false

  for each invariant in mEnabled:
    result = invariant.checkSnapshot(
      ledgerState, inMemorySnapshot)
    if result not empty:
      ledgerSeq = ledgerState
        .getLastClosedLedgerHeader.ledgerSeq
      onInvariantFailure(invariant, result,
        ledgerSeq)
```

**Calls**: [onInvariantFailure](#oninvariantfailure)

### scheduleSnapshotTimer

```
scheduleSnapshotTimer():
  freq = config
    .STATE_SNAPSHOT_INVARIANT_LEDGER_FREQUENCY
  mStateSnapshotTimer.expiresFromNow(freq seconds)
  mStateSnapshotTimer.asyncWait(snapshotTimerFired)
```

**Calls**: [snapshotTimerFired](#snapshottimerfired)

### snapshotTimerFired

```
snapshotTimerFired():
  "Check if the previous invariant is still running"
  if mStateSnapshotInvariantRunning:
    mStateSnapshotInvariantSkipped.inc()
  else:
    mShouldRunStateSnapshotInvariant = true
  scheduleSnapshotTimer()
```

**Calls**: [scheduleSnapshotTimer](#schedulesnapshottimer)

### shouldRunInvariantSnapshot

```
shouldRunInvariantSnapshot():
  GUARD NOT config.INVARIANT_EXTRA_CHECKS → false
  → mShouldRunStateSnapshotInvariant
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~300   | ~150       |
| Functions     | 14     | 14         |
