# Pseudocode: stellar-core/src/util/LogSlowExecution.cpp

## Module: Rate-limited slow-execution logging

---

### LogSlowExecution (constructor)

```
mStart = now()
mName = eventName
mMode = mode
mMessage = message
mThreshold = threshold
```

### ~LogSlowExecution

```
if mMode == AUTOMATIC_RAII:
  checkElapsedTime()
```

**Calls**: [checkElapsedTime](#checkElapsedTime)

### checkElapsedTime

```
elapsed = now() - mStart

if threshold is zero OR elapsed > mThreshold:
  lock(gLogSlowExecMutex)

  "Check whether we're 10 times over the threshold to decide log level"
  if elapsed > threshold * 10 OR threshold is zero:
    logLevel = WARNING
  else:
    logLevel = DEBUG

  lastMsgTime = gLastLogMessage[logLevel].time
  skippedCnt  = gLastLogMessage[logLevel].count

  "Only emit a new log message once-per-second"
  if (now - lastMsgTime) > 1 second:
    if skippedCnt > 0:
      append "[skipped: {count}]" to message
      reset skippedCnt
    emit log at logLevel
    lastMsgTime = now
  else:
    skippedCnt++

→ elapsed
```

### RateLimitedLog (constructor)

"No threshold to emit logs regardless"

```
→ LogSlowExecution(eventName, AUTOMATIC_RAII, message,
                   threshold=0)
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~80    | ~35        |
| Functions    | 4      | 4          |
