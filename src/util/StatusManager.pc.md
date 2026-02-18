# Pseudocode: stellar-core/src/util/StatusManager.cpp

## Module: Keyed status message store

---

### setStatusMessage

```
MUTATE mStatusMessages[issue] = message
```

### removeStatusMessage

```
mStatusMessages.erase(issue)
```

### getStatusMessage

```
it = mStatusMessages.find(issue)
if it not found:
  → ""
→ it.value
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~25    | ~10        |
| Functions    | 3      | 3          |
