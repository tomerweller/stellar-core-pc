## Pseudocode: stellar-core/src/work/BasicWork.cpp

Foundational work item with state machine, retry logic, and lifecycle management. All other work types derive from this.

CONST RETRY_NEVER = 0
CONST RETRY_ONCE = 1
CONST RETRY_A_FEW = 5
CONST RETRY_A_LOT = 32

STATE_MACHINE: BasicWork
  STATES: [PENDING, RUNNING, WAITING, SUCCESS,
           FAILURE, RETRYING, ABORTING, ABORTED]
  TRANSITIONS:
    PENDING   → RUNNING
    PENDING   → ABORTING
    RUNNING   → RUNNING
    RUNNING   → WAITING
    RUNNING   → SUCCESS
    RUNNING   → FAILURE
    RUNNING   → RETRYING
    RUNNING   → ABORTING
    WAITING   → RUNNING
    WAITING   → ABORTING
    RETRYING  → WAITING
    SUCCESS   → PENDING
    FAILURE   → PENDING
    ABORTING  → ABORTING
    ABORTING  → ABORTED
    ABORTED   → PENDING

### BasicWork (constructor)

```
fn BasicWork(app, name, maxRetries):
  mApp = app
  mName = name
  mMaxRetries = maxRetries
```

### ~BasicWork (destructor)

```
fn ~BasicWork():
  "Work completed or has not started yet"
  ASSERT: isDone() or mState == PENDING
          or isAborting()
```

### resetWaitingTimer

```
fn resetWaitingTimer():
  if mWaitingTimer:
    mWaitingTimer.cancel()
    mWaitingTimer = null
```

### shutdown

```
fn shutdown():
  if !isDone():
    "Transitioning into ABORTING state,
     so cancel the waiting timer"
    resetWaitingTimer()
    setState(ABORTING)
```

### getStatus

```
fn getStatus():
  "Work is in WAITING state when retrying"
  state = RETRYING if mRetryTimer else mState

  switch state:
    PENDING   → "Ready to run: {name}"
    RUNNING   → "Running: {name}"
    WAITING   → "Waiting: {name}"
    SUCCESS   → "Succeeded: {name}"
    RETRYING  → "Retrying in {eta} sec: {name}"
    FAILURE   → "Failed: {name}"
    ABORTING  → "Aborting: {name}"
    ABORTED   → "Aborted: {name}"
```

### isDone

```
fn isDone():
  → mState in {SUCCESS, FAILURE, ABORTED}
```

### getState (public, simplified)

```
fn getState():
  switch mState:
    RUNNING, PENDING, ABORTING → WORK_RUNNING
    WAITING, RETRYING          → WORK_WAITING
    SUCCESS                    → WORK_SUCCESS
    FAILURE                    → WORK_FAILURE
    ABORTED                    → WORK_ABORTED
```

### reset

```
fn reset():
  if mRetryTimer:
    mRetryTimer.cancel()
    mRetryTimer = null
  onReset()    // subclass hook
```

### startWork

```
fn startWork(notificationCallback):
  if mState != PENDING:
    "Only restart if work is in terminal state"
    setState(PENDING)

  mNotifyCallback = notificationCallback
  setState(RUNNING)
  ASSERT: mRetries == 0
```

### setState

```
fn setState(st):
  if st == FAILURE and mRetries < mMaxRetries:
    st = RETRYING

  assertValidTransition(mState → st)

  if mState == PENDING and st == RUNNING:
    reset()
    mRetries = 0

  "Perform necessary action before changing state
   (in case shutdown was issued in between)"
  switch st:
    SUCCESS  → onSuccess()
    FAILURE  → onFailureRaise(); reset()
    RETRYING → onFailureRetry(); reset()
    ABORTED  → reset()

  if mState != st:
    mState = st

  if mState == RETRYING:
    waitForRetry()
```

**Calls:** `assertValidTransition`, `onSuccess`, `onFailureRaise`, `onFailureRetry`, `reset`, `waitForRetry`

### waitForRetry

```
fn waitForRetry():
  GUARD mRetryTimer already exists
    → error "Retry timer already exists!"

  mRetryTimer = new VirtualTimer
  t = getRetryDelay()
  mRetryTimer.expires_from_now(t)
  setState(WAITING)

  mRetryTimer.async_wait(closure:
    self = weak.lock()
    GUARD !self → return
    ASSERT: self.state in
      {WAITING, ABORTED, ABORTING}
    if self.state == WAITING:
      self.mRetries += 1
      self.mRetryTimer = null
      self.wakeUp()
  )
```

### wakeUp

```
fn wakeUp(innerCallback):
  "Work should not be waking up in terminal state"
  GUARD mState != WAITING → return

  setState(RUNNING)
  "If we woke up because of the waiting timer
   firing, reset it"
  resetWaitingTimer()

  if innerCallback:
    innerCallback()

  if mNotifyCallback:
    mNotifyCallback()
```

### wakeSelfUpCallback

```
fn wakeSelfUpCallback(innerCallback):
  weak = weak_ptr to self
  → closure:
    self = weak.lock()
    GUARD !self → return
    self.wakeUp(innerCallback)
```

### setupWaitingCallback

```
fn setupWaitingCallback(wakeUpIn):
  "Work must be running to schedule a timer"
  ASSERT: mState == RUNNING

  "No-op if timer is already set"
  GUARD mWaitingTimer → return

  "Otherwise, setup the timer that no-ops on
   failure (if work is shutdown or destroyed)"
  mWaitingTimer = new VirtualTimer
  mWaitingTimer.expires_from_now(wakeUpIn)
  mWaitingTimer.async_wait(wakeSelfUpCallback(),
    onFailureNoop)
```

### crankWork

```
fn crankWork():
  ASSERT: !isDone() and mState != WAITING

  if mState == ABORTING:
    doneAborting = onAbort()    // subclass hook
    nextState = ABORTED if doneAborting
                else ABORTING
  else:
    nextState = getInternalState(onRun())
      // subclass hook

  setState(nextState)
```

**Calls:** `onAbort` (abstract), `onRun` (abstract), `setState`

### getRetryDelay

```
fn getRetryDelay():
  → exponentialBackoff(mRetries)
```

### getRetryETA

```
fn getRetryETA():
  GUARD !mRetryTimer → 0
  now = clock.now()
  retry = mRetryTimer.expiry_time()
  if now > retry: → 0
  → seconds(retry - now)
```

### assertValidTransition

```
fn assertValidTransition(transition):
  if transition not in ALLOWED_TRANSITIONS:
    → error "illegal state transition
             {from} -> {to}"
```

### getInternalState

```
fn getInternalState(publicState):
  switch publicState:
    WORK_SUCCESS → SUCCESS
    WORK_FAILURE → FAILURE
    WORK_WAITING → WAITING
    WORK_RUNNING → RUNNING
    WORK_ABORTED → ABORTED
```

### Hooks (no-op defaults)

```
fn onReset():    // no-op
fn onSuccess():  // no-op
fn onFailureRetry(): // no-op
fn onFailureRaise(): // no-op
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 370    | 160        |
| Functions     | 20     | 20         |
