## Pseudocode: stellar-core/src/overlay/BanManagerImpl.cpp

### BanManager::create

```
→ new BanManagerImpl(app)
```

### BanManagerImpl::banNode

```
GUARD isBanned(nodeID)  → return (already banned)

nodeIDString = toStrKey(nodeID)
DB INSERT INTO ban (nodeid) VALUES (nodeIDString)
```

**Calls**: [isBanned](#banmanagerimplisbanned)

### BanManagerImpl::unbanNode

```
nodeIDString = toStrKey(nodeID)
DB DELETE FROM ban WHERE nodeid = nodeIDString
```

### BanManagerImpl::isBanned

```
nodeIDString = toStrKey(nodeID)
count = DB SELECT count(*) FROM ban WHERE nodeid = nodeIDString
→ count == 1
```

### BanManagerImpl::getBans

```
result = []
rows = DB SELECT nodeid FROM ban
for each row in rows:
  result.append(row.nodeid)
→ result
```

### BanManager::dropAll

```
DB DROP TABLE IF EXISTS ban
DB CREATE TABLE ban (
  nodeid CHARACTER(56) NOT NULL PRIMARY KEY
)
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 127    | 30         |
| Functions     | 6      | 6          |
