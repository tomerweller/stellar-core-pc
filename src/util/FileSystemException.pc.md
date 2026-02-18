# Pseudocode: stellar-core/src/util/FileSystemException.cpp

## Module: Platform-specific filesystem error formatting (Windows only)

---

### getLastErrorString (Windows only)

```
dw = GetLastError()
sz = FormatMessage(dw) → buf
→ format("Error {dw:#X} - {buf}")
```

### failWithGetLastError (Windows only)

```
→ failWith(msg + ", " + getLastErrorString())
```

**Calls**: [getLastErrorString](#getLastErrorString)

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~20    | ~8         |
| Functions    | 2      | 2          |
