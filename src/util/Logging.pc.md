# Pseudocode: stellar-core/src/util/Logging.cpp

## Module: Logging initialization, configuration, and level management

NOTE: Most of this file is logging infrastructure. Only the logic-bearing
parts are captured.

---

### Logging::init

```
lock(mLogMutex)
GUARD already initialized → return

create sinks:
  if mLogToConsole: add console sink (color or plain)
  if mLastFilenamePattern not empty:
    format filename with current datetime

    "NB: We do _not_ pass 'truncate' through to spdlog --
     spdlog interprets 'truncate=true' as a request to open in 'wb' mode
     rather than 'ab' mode. In 'ab' mode the kernel atomically prefixes
     any write with lseek(SEEK_END). In 'wb' mode the fd just increments
     its offset after each write."

    if truncate:
      open file in out|trunc mode, close
    else:
      open file in out|app mode, close
    GUARD open fails → ERROR "Could not open log file"
    add file sink (always append mode)

register default logger + partition loggers
set pattern (default: "%Y-%m-%dT%H:%M:%S.%e [%^%n %l%$] %v")
set global level
apply per-partition levels
flush every 1 second, flush on error
init rust logging bridge
mInitialized = true
```

### Logging::deinit

```
lock(mLogMutex)
GUARD not initialized → return
clear all partition log pointers
drop all spdlog loggers
mInitialized = false
```

### Logging::setLogLevel

```
lock(mLogMutex)
if partition specified:
  mPartitionLogLevels[partition] = level
else:
  mGlobalLogLevel = level
  mPartitionLogLevels.clear()
deinit + init
apply level to spdlog
```

### Logging::getLogLevel

```
lock(mLogMutex)
if partition found in mPartitionLogLevels:
  → partition level
→ mGlobalLogLevel
```

### Logging::getLLfromString

```
match levelName (case-insensitive):
  "fatal"   → LVL_FATAL
  "error"   → LVL_ERROR
  "warning" → LVL_WARNING
  "debug"   → LVL_DEBUG
  "trace"   → LVL_TRACE
  default   → LVL_INFO
```

### Logging::rotate

```
lock(mLogMutex)
deinit()
init(truncate=true)
```

### Logging::normalizePartition

"throws if partition name is not recognized"

```
for each p in kPartitionNames:
  if iequals(partition, p):
    → p
→ ERROR "not a valid partition"
```

**Calls**: [iequals](types.pc.md#iequals)

### Logging::isLogLevelAtLeast

```
lock(mLogMutex)
if partition found:
  → partition level >= level
→ mGlobalLogLevel >= level
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~300   | ~70        |
| Functions    | 12     | 8          |
