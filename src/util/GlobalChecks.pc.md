# Pseudocode: stellar-core/src/util/GlobalChecks.cpp

## Module: Global assertion and abort utilities

---

### threadIsMain

```
→ mainThread == current_thread_id()
```

NOTE: mainThread is captured at static init time.

### dbgAbort

```
(Windows): DebugBreak()
(POSIX):   abort()
```

### printErrorAndAbort (single message)

```
print s1 to stderr
printCurrentBacktrace()
dbgAbort()
abort()
```

**Calls**: [printCurrentBacktrace](Backtrace.pc.md#printCurrentBacktrace) | [dbgAbort](#dbgAbort)

### printErrorAndAbort (two messages)

```
print s1 + s2 to stderr
printCurrentBacktrace()
dbgAbort()
abort()
```

**Calls**: [printCurrentBacktrace](Backtrace.pc.md#printCurrentBacktrace) | [dbgAbort](#dbgAbort)

### printAssertFailureAndAbort

```
print "{s1} at {file}:{line}" to stderr
printCurrentBacktrace()
dbgAbort()
abort()
```

**Calls**: [printCurrentBacktrace](Backtrace.pc.md#printCurrentBacktrace) | [dbgAbort](#dbgAbort)

### printAssertFailureAndThrow

```
print "{s1} at {file}:{line}" to stderr
printCurrentBacktrace()
→ throw runtime_error(s1)
```

**Calls**: [printCurrentBacktrace](Backtrace.pc.md#printCurrentBacktrace)

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~55    | ~30        |
| Functions    | 6      | 6          |
