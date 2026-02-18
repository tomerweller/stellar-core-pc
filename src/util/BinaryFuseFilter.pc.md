# Pseudocode: stellar-core/src/util/BinaryFuseFilter.cpp

## Module: Probabilistic membership filter using binary fuse filter

---

### BinaryFuseFilter (constructor from key hashes)

```
mFilter = construct filter(keyHashes.size, keyHashes, seed)
mHashSeed = seed
```

### BinaryFuseFilter (constructor from serialized XDR)

```
mFilter = construct from xdrFilter
mHashSeed = copy seed bytes from xdrFilter.inputHashSeed
```

---

### contains

```
hasher = SipHash24(mHashSeed)
keybuf = xdr_to_opaque(key)
hasher.update(keybuf)
→ mFilter.contain(hasher.digest())
```

### operator==

```
→ mFilter == other.mFilter AND mHashSeed == other.mHashSeed
```

## Summary

| Metric       | Source | Pseudocode |
|--------------|--------|------------|
| Lines (logic)| ~40    | ~15        |
| Functions    | 4      | 4          |
