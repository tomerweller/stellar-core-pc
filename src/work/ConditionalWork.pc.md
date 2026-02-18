## Pseudocode: stellar-core/src/work/ConditionalWork.cpp

A BasicWork subclass that defers starting inner work until a condition function returns true, polling with a configurable sleep delay.

### ConditionalWork (constructor)

```
fn ConditionalWork(app, name, condition,
                   conditionedWork, sleepTime):
  super BasicWork(app, name, RETRY_NEVER)
  mCondition = condition
  mConditionedWork = conditionedWork
  mSleepDelay = sleepTime

  GUARD !mConditionedWork
    → error "Must provide valid work"
  GUARD !mCondition
    → error "Must provide valid condition function.
             Use BasicWork if condition is not needed."
```

### onRun

```
fn onRun():
  if mWorkStarted:
    mConditionedWork.crankWork()
    → mConditionedWork.getState()

  "Work is not started, so check the condition"
  if !mCondition(app):
    setupWaitingCallback(mSleepDelay)
    → WORK_WAITING
  else:
    mConditionedWork.startWork(wakeSelfUpCallback())
    mWorkStarted = true
    mCondition = nullptr
    → this.onRun()  // recurse to crank immediately
```

**Calls:** `crankWork`, `startWork`, `wakeSelfUpCallback`, `setupWaitingCallback`

### shutdown

```
fn shutdown():
  if mWorkStarted:
    mConditionedWork.shutdown()
  super BasicWork.shutdown()
```

### onAbort

```
fn onAbort():
  if mWorkStarted and !mConditionedWork.isDone():
    mConditionedWork.crankWork()
    → false  // not done aborting yet
  → true
```

### onReset

```
fn onReset():
  mWorkStarted = false
```

### getStatus

```
fn getStatus():
  prefix = "" if mWorkStarted,
           "Waiting before starting " otherwise
  → prefix + mConditionedWork.getStatus()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 68     | 36         |
| Functions     | 6      | 6          |
