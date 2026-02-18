## Pseudocode: stellar-core/src/work/Work.cpp

Base class for composite work items that manage child work. Provides child lifecycle, round-robin cranking, and abort coordination.

### Work (constructor)

```
fn Work(app, name, maxRetries):
  super BasicWork(app, name, maxRetries)
  mNextChild = mChildren.begin()
```

### ~Work (destructor)

```
fn ~Work():
  "Work is destroyed only if in terminal state,
   and is properly reset"
  if isDone():
    ASSERT: !hasChildren()
```

### getStatus

```
fn getStatus():
  status = super BasicWork.getStatus()
  if mTotalChildren > 0:
    status += " : {done}/{total} children completed"
  → status
```

### shutdown

```
fn shutdown():
  shutdownChildren()
  super BasicWork.shutdown()
```

### onRun

```
fn onRun():
  if mAbortChildrenButNotSelf:
    "Stop whatever work was doing,
     just wait for children to abort"
    → onAbort() ? WORK_FAILURE : WORK_RUNNING

  child = yieldNextRunningChild()
  if child:
    child.crankWork()
    → WORK_RUNNING
  else:
    state = doWork()    // subclass hook
    if state == WORK_SUCCESS:
      ASSERT: allChildrenSuccessful()
      clearChildren()
    else if state == WORK_FAILURE
            and !allChildrenDone():
      "A child failed: aborting remaining
       children before failure."
      shutdownChildren()
      mAbortChildrenButNotSelf = true
      → WORK_RUNNING
    → state
```

**Calls:** `yieldNextRunningChild`, `doWork` (abstract), `clearChildren`, `shutdownChildren`

### onAbort

```
fn onAbort():
  child = yieldNextRunningChild()
  if child:
    ASSERT: child.isAborting()
    child.crankWork()
    → false  // still aborting
  else:
    → allChildrenDone()
```

### onFailureRaise / onFailureRetry

```
fn onFailureRaise():
  // no-op (hook for subclasses)

fn onFailureRetry():
  // no-op (hook for subclasses)
```

### shutdownChildren

```
fn shutdownChildren():
  "Shutdown any children that are still running"
  for each c in mChildren:
    if !c.isDone():
      c.shutdown()
```

### onReset

```
fn onReset():
  clearChildren()
  mAbortChildrenButNotSelf = false
  doReset()    // subclass hook
```

### clearChildren

```
fn clearChildren():
  ASSERT: allChildrenDone()
  mDoneChildren += mChildren.size()
  mChildren.clear()
  mNextChild = mChildren.begin()
```

### addChild

```
fn addChild(child):
  resetIter = !hasChildren()
  mChildren.append(child)
  mTotalChildren += 1
  if resetIter:
    mNextChild = mChildren.begin()
```

### yieldNextRunningChild

```
fn yieldNextRunningChild():
  while mNextChild != mChildren.end():
    next = mNextChild
    advance mNextChild
    ASSERT: *next is not null
    state = (*next).getState()
    if state == WORK_RUNNING:
      → *next
    else if (*next).isDone():
      mNextChild = mChildren.erase(next)
      mDoneChildren += 1

  mNextChild = mChildren.begin()
  → null
```

### Helper: allChildrenSuccessful / allChildrenDone / anyChildRunning / hasChildren / anyChildRaiseFailure / checkChildrenStatus

```
fn allChildrenSuccessful():
  → WorkUtils.allSuccessful(mChildren)

fn allChildrenDone():
  → all children where isDone()

fn anyChildRunning():
  → WorkUtils.anyRunning(mChildren)

fn hasChildren():
  → !mChildren.empty()

fn anyChildRaiseFailure():
  → WorkUtils.anyFailed(mChildren)

fn checkChildrenStatus():
  → WorkUtils.getWorkStatus(mChildren)
```

### WorkUtils::allSuccessful

```
fn allSuccessful(works):
  → all works where state == WORK_SUCCESS
```

### WorkUtils::anyFailed

```
fn anyFailed(works):
  → any work where state == WORK_FAILURE
```

### WorkUtils::anyRunning

```
fn anyRunning(works):
  → any work where state == WORK_RUNNING
```

### WorkUtils::getWorkStatus

```
fn getWorkStatus(works):
  if allSuccessful(works):  → WORK_SUCCESS
  if anyFailed(works):      → WORK_FAILURE
  if !anyRunning(works):    → WORK_WAITING
  → WORK_RUNNING
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 218    | 108        |
| Functions     | 18     | 18         |
