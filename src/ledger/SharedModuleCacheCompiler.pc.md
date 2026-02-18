## Pseudocode: stellar-core/src/ledger/SharedModuleCacheCompiler.cpp

Multi-threaded Wasm contract compiler that scans the bucket
list for CONTRACT_CODE entries, compiles them into a shared
module cache using a producer-consumer pattern.

CONST BUFFERED_WASM_CAPACITY = 100 MB

### pushWasm

```
pushWasm(wasmBytes):
  acquire lock
  wait until (bytesLoaded - bytesCompiled)
    < BUFFERED_WASM_CAPACITY
  copy wasmBytes into buffer queue
  MUTATE mBytesLoaded += wasmBytes.size
  release lock
  notify compiler threads (mHaveContracts)
```

### isFinishedCompiling

```
isFinishedCompiling(lock):
  ASSERT: lock is held
  → mLoadedAll AND mBytesCompiled == mBytesLoaded
```

### setFinishedLoading

```
setFinishedLoading(nContracts):
  acquire lock
  set mLoadedAll = true
  set mContractsCompiled = nContracts
  release lock
  notify all compiler threads
```

### popAndCompileWasm

```
popAndCompileWasm(threadId, lock):
  ASSERT: lock is held

  "Wait for a new contract to compile (or done)"
  wait until mWasms is non-empty
    OR isFinishedCompiling

  if isFinishedCompiling → false

  wasm = pop front of mWasms queue
  release lock

  hash = sha256(wasm) as hex
  for each ledgerVersion in mLedgerVersions:
    mModuleCache.compile(ledgerVersion, wasm)

  reacquire lock
  MUTATE mTotalCompileTime += elapsed
  MUTATE mBytesCompiled += wasm.size
  notify mHaveSpace and mHaveContracts
  → true
```

**Calls**: [rust_bridge::SorobanModuleCache::compile](../../rust/RustBridge.pc.md#compile)

### start

```
start():
  record start time

  "Launch 1 loading and N-1 compiling threads"

  spawn loader thread:
    seenContracts = empty set
    liveContracts = 0
    scanForEntriesOfType(CONTRACT_CODE):
      for each bucket entry:
        if INITENTRY or LIVEENTRY:
          hash = entry.contractCode.hash
          if hash not in seenContracts:
            liveContracts += 1
            pushWasm(entry.contractCode.code)
        if DEADENTRY:
          hash = entry.deadEntry.contractCode.hash
        add hash to seenContracts
    setFinishedLoading(liveContracts)

  for each compilerThread (1..numThreads-1):
    spawn compiler thread:
      nCompiled = 0
      acquire lock
      while NOT isFinishedCompiling:
        if popAndCompileWasm(threadId, lock):
          nCompiled += 1
```

**Calls**: [SearchableSnapshot::scanForEntriesOfType](../../bucket/SearchableBucketList.pc.md#scanForEntriesOfType)

### wait

```
wait():
  acquire lock
  wait until isFinishedCompiling
  → mModuleCache.shallow_clone()
```

### getBytesCompiled

```
getBytesCompiled():
  acquire lock
  → mBytesCompiled
```

### getCompileTime

```
getCompileTime():
  acquire lock
  → mTotalCompileTime
```

### getContractsCompiled

```
getContractsCompiled():
  acquire lock
  → mContractsCompiled
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 190    | 72         |
| Functions     | 9      | 9          |
