## Pseudocode: stellar-core/src/util/Thread.cpp

Platform-specific thread priority adjustment utilities.
Provides low and medium priority settings for worker
threads across Windows, Linux, and macOS.

CONST LOW_PRIORITY_NICE = 5
CONST MED_PRIORITY_NICE = 3

### runCurrentThreadWithPriority (Windows)

```
handle = GetCurrentThread()
success = SetThreadPriority(handle, priority)
GUARD not success → log warning
```

### runCurrentThreadWithPriority (Linux)

```
new_nice = nice(priority)
GUARD new_nice != priority → log warning
```

### runCurrentThreadWithPriority (macOS)

```
"Default macOS priority is 31 in band 0..63;
 priority adjustment subtracts from there."
get current thread scheduling params (policy, sp)
GUARD get failed → log warning
sp.priority -= priority
set thread scheduling params (policy, sp)
GUARD set failed → log warning
```

### runCurrentThreadWithLowPriority

```
→ runCurrentThreadWithPriority(LOW_PRIORITY_NICE)
```

NOTE: On Windows uses THREAD_PRIORITY_LOWEST instead.

**Calls**: [`runCurrentThreadWithPriority`](#runcurrentthreadwithpriority-linux)

### runCurrentThreadWithMediumPriority

```
→ runCurrentThreadWithPriority(MED_PRIORITY_NICE)
```

NOTE: On Windows uses THREAD_PRIORITY_BELOW_NORMAL instead.

**Calls**: [`runCurrentThreadWithPriority`](#runcurrentthreadwithpriority-linux)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~70    | ~20        |
| Functions     | 6      | 5          |
