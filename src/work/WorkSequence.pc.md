## Pseudocode: stellar-core/src/work/WorkSequence.cpp

A BasicWork subclass that executes a sequence of child work items one at a time, in order.

### WorkSequence (constructor)

```
fn WorkSequence(app, name, sequence,
                maxRetries, stopAtFirstFailure):
  super BasicWork(app, name, maxRetries)
  mSequenceOfWork = sequence
  mNextInSequence = mSequenceOfWork.begin()
  mStopAtFirstFailure = stopAtFirstFailure
```

### onRun

```
fn onRun():
  if mNextInSequence == mSequenceOfWork.end():
    "Completed the work."
    → WorkUtils.getWorkStatus(mSequenceOfWork)

  w = *mNextInSequence
  ASSERT: w is not null

  if !mCurrentExecuting:
    w.startWork(wakeSelfUpCallback())
    mCurrentExecuting = w
  else:
    state = w.getState()
    if state == WORK_SUCCESS
       or (state == WORK_FAILURE
           and !mStopAtFirstFailure):
      mCurrentExecuting = nullptr
      advance mNextInSequence
      → this.onRun()  // recurse for next item

    else if state != WORK_RUNNING:
      → state  // propagate failure/waiting

  w.crankWork()
  → WORK_RUNNING
```

**Calls:** `startWork`, `crankWork`, `wakeSelfUpCallback`, `WorkUtils::getWorkStatus`

### onAbort

```
fn onAbort():
  if mCurrentExecuting and !mCurrentExecuting.isDone():
    "Wait for the current work in sequence
     to finish aborting"
    mCurrentExecuting.crankWork()
    → false
  → true
```

### onReset

```
fn onReset():
  ASSERT: all work items up to mNextInSequence
          are done
  mNextInSequence = mSequenceOfWork.begin()
  mCurrentExecuting = null
```

### getStatus

```
fn getStatus():
  if !isDone() and mNextInSequence != end:
    → (*mNextInSequence).getStatus()
  → super BasicWork.getStatus()
```

### shutdown

```
fn shutdown():
  if mCurrentExecuting:
    mCurrentExecuting.shutdown()
  super BasicWork.shutdown()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 72     | 44         |
| Functions     | 6      | 6          |
