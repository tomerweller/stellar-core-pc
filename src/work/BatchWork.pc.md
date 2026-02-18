## Pseudocode: stellar-core/src/work/BatchWork.cpp

A Work subclass that manages a batch of concurrent child work items, yielding more as children complete.

### BatchWork (constructor)

```
fn BatchWork(app, name):
  super Work(app, name, RETRY_NEVER)
```

### doReset

```
fn doReset():
  mBatch.clear()
  resetIter()
```

### doWork

```
fn doWork():
  if anyChildRaiseFailure():
    → WORK_FAILURE

  "Clean up completed children"
  for each (name, child) in mBatch:
    if child.getState() == WORK_SUCCESS:
      remove from mBatch

  addMoreWorkIfNeeded()

  if allChildrenSuccessful():
    → WORK_SUCCESS

  if !anyChildRunning():
    → WORK_WAITING

  → WORK_RUNNING
```

**Calls:** `anyChildRaiseFailure`, `addMoreWorkIfNeeded`, `allChildrenSuccessful`, `anyChildRunning`

### addMoreWorkIfNeeded

```
fn addMoreWorkIfNeeded():
  if isAborting():
    → error getName() + " is being aborted!"

  nChildren = app.config.MAX_CONCURRENT_SUBPROCESSES
  while mBatch.size() < nChildren and hasNext():
    w = yieldMoreWork()
    addWork(nullptr, w)
    if w.getName() already in mBatch:
      → error "inserting duplicate work!"
    mBatch.insert(w.getName(), w)
```

**Calls:** `yieldMoreWork` (abstract), `hasNext` (abstract), `addWork`

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 56     | 30         |
| Functions     | 4      | 4          |
