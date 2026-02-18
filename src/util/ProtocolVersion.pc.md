# Pseudocode: stellar-core/src/util/ProtocolVersion.cpp

## Module: Protocol version comparison helpers

---

### protocolVersionIsBefore

```
→ protocolVersion < (uint32) beforeVersion
```

### protocolVersionStartsFrom

```
→ protocolVersion >= (uint32) fromVersion
```

### protocolVersionEquals

```
→ protocolVersion == (uint32) equalsVersion
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~15    | ~6         |
| Functions    | 3      | 3          |
