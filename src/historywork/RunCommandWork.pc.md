## Pseudocode: stellar-core/src/historywork/RunCommandWork.cpp

"This class helps run various commands, that require process spawning. This work is not scheduled while it's waiting for a process to exit, and wakes up when it's ready to be scheduled again."

Extends BasicWork. Abstract base class for all shell-command-based history work.

### onRun

```
if mDone:
  → mEc ? FAILURE : SUCCESS

commandInfo = getCommand()    NOTE: abstract, overridden by subclasses
cmd = commandInfo.command
outfile = commandInfo.outFile

if cmd is not empty:
  exitEvent = processManager.runProcess(cmd, outfile)
  exit = exitEvent.lock()
  if !exit:
    → FAILURE

  register async callback:
    on process exit(ec):
      if self alive and !isDone():
        mEc = ec
        mDone = true
        wakeUp()

  → WAITING

else:
  "Empty command = immediate success"
  → SUCCESS
```

### onReset

```
mDone = false
mEc = no error
mExitEvent = null
```

### onAbort

```
process = mExitEvent.lock()
if !process:
  "Process is already destroyed, complete abort"
  → true

→ processManager.tryProcessShutdown(process)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 55     | 30         |
| Functions     | 3      | 3          |
