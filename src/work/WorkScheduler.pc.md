## Pseudocode: stellar-core/src/work/WorkScheduler.cpp

Top-level work scheduler that periodically cranks child work items on the main thread.

CONST TRIGGER_PERIOD = 50ms
  // "should be set small enough that work gets executed
  //  fast enough but not too small as to take over
  //  execution in the main thread"

### WorkScheduler (constructor)

```
fn WorkScheduler(app):
  super Work(app, "work-scheduler", RETRY_NEVER)
  mTriggerTimer = Timer(app)
```

### create (static factory)

```
fn create(app):
  work = new WorkScheduler(app)
  work.startWork(nullptr)
  work.crankWork()
  → work
```

### doWork

```
fn doWork():
  if anyChildRunning():
    → WORK_RUNNING
  → WORK_WAITING
```

### scheduleOne (static)

```
fn scheduleOne(weak):
  self = weak.lock()
  GUARD !self or self.mScheduled → return

  self.mScheduled = true
  self.app.postOnMainThread(closure:
    innerSelf = weak.lock()
    GUARD !innerSelf → return

    finally: innerSelf.mScheduled = false

    "loop as to perform some meaningful amount of work"
    do:
      innerSelf.crankWork()
    while innerSelf.getState() == WORK_RUNNING
      and !app.getClock().shouldYield()

    if innerSelf.getState() == WORK_RUNNING:
      scheduleOne(weak)
  )
```

### shutdown

```
fn shutdown():
  GUARD isDone() → return

  super Work.shutdown()
  weak = weak_ptr to self
  scheduleOne(weak)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 62     | 38         |
| Functions     | 5      | 5          |
