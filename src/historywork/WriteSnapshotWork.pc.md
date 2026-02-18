## Pseudocode: stellar-core/src/historywork/WriteSnapshotWork.cpp

"WriteSnapshotWork does not have any special retry clean-up logic: history items are written via XDROutputFileStream, which automatically truncates any existing files."

Extends BasicWork. Writes SCP messages from a snapshot, running on background thread if DB pool is available.

### constructor

```
store snapshot
retry = RETRY_A_LOT
```

### onRun

```
if mDone:
  → mSuccess ? SUCCESS : FAILURE

work = callback:
  GUARD self not alive or aborting → return
  success = snapshot.writeSCPMessages()

  "Not ideal, but needed to prevent race conditions with
   main thread, since BasicWork's state is not thread-safe."
  postOnMainThread:
    self.mDone = true
    self.mSuccess = success
    self.wakeUp()

"Throw the work over to a worker thread if we can use DB pools,
 otherwise run on main thread."
if app.database.canUsePool():
  postOnBackgroundThread(work)
else:
  postOnMainThread(work)

→ WAITING
```

**Calls**: StateSnapshot::writeSCPMessages

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 55     | 25         |
| Functions     | 2      | 2          |
