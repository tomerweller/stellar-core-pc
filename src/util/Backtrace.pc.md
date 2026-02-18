# Pseudocode: stellar-core/src/util/Backtrace.cpp

## Module: Backtrace printing with pre-allocated demangle buffer

CONST DEMANGLE_BUF_SZ = 4096 // pre-allocated buffer for symbol demangling

---

### BacktraceManager (constructor)

"Pre-malloc a fairly large buffer to avoid calling malloc in the middle of unwinding"

```
if demangleBuf is null:
  demangleBuf = malloc(DEMANGLE_BUF_SZ)
  GUARD demangleBuf is null → ERROR "failed to malloc"
  doFree = true
```

### ~BacktraceManager

```
if demangleBuf exists and doFree:
  free(demangleBuf)
  demangleBuf = null
```

---

### printCurrentBacktrace

```
GUARD not threadIsMain() → return
GUARD env STELLAR_NO_BACKTRACE set → return

"(libunwind path)"
get unwind context
GUARD unw_getcontext fails → return
init local cursor
GUARD unw_init_local fails → return

create BacktraceManager guard

while stepping through frames:
  get proc name for frame
  if name unavailable:
    print "<failed to get function name>"
    continue

  attempt demangle via __cxa_demangle:
    case 0 (success):
      if buffer was reallocated:
        save new pointer and size
      print demangled name
    case -1 (alloc failure):
      "not sure what the fate of demangling buffer is, we'll leak"
      reset demangleBuf to null
      print mangled name
    case -2 (not valid C++ mangling):
      print mangled name
    case -3 / default:
      print "<failed to demangle>"
```

**Calls**: [threadIsMain](GlobalChecks.pc.md#threadIsMain)

---

### printCurrentBacktrace (fallback, no libunwind)

```
CONST MAX_SIZE = 1024

GUARD not threadIsMain() → return
GUARD env STELLAR_NO_BACKTRACE set → return

capture backtrace into array[MAX_SIZE]
symbols = backtrace_symbols(array, size)
GUARD symbols is null → print "backtrace unavailable", return

for each symbol in symbols:
  print symbol
free(symbols)
```

**Calls**: [threadIsMain](GlobalChecks.pc.md#threadIsMain)

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~100   | ~50        |
| Functions    | 3      | 3          |
