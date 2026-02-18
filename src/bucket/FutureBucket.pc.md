## Pseudocode: stellar-core/src/bucket/FutureBucket.cpp

Manages the lifecycle of an asynchronous bucket merge. Tracks state
through CLEAR → HASH_INPUTS → LIVE_INPUTS → LIVE_OUTPUT (or
HASH_OUTPUT for serialized state). Supports re-attaching to
in-progress or finished merges.

STATE_MACHINE: FutureBucket
  STATES: [FB_CLEAR, FB_HASH_INPUTS, FB_LIVE_INPUTS,
           FB_LIVE_OUTPUT, FB_HASH_OUTPUT]
  TRANSITIONS:
    FB_CLEAR → FB_LIVE_INPUTS: constructor with inputs
    FB_HASH_INPUTS → FB_LIVE_INPUTS: makeLive()
    FB_HASH_OUTPUT → FB_LIVE_OUTPUT: makeLive()
    FB_LIVE_INPUTS → FB_LIVE_OUTPUT: resolve()
    any → FB_CLEAR: clear()

### FutureBucket (constructor)

"Constructed with inputs, _immediately_ commence
 merging; the presence of inputs implies merging."

```
FutureBucket(app, curr, snap, shadows,
    maxProtocolVersion, countMergeEvents, level):
  mState = FB_LIVE_INPUTS
  mInputCurrBucket = curr
  mInputSnapBucket = snap
  mInputShadowBuckets = shadows

  ASSERT: curr is not null
  ASSERT: snap is not null
  mInputCurrBucketHash = hex(curr.getHash())
  mInputSnapBucketHash = hex(snap.getHash())

  if snap.bucketVersion >=
      FIRST_PROTOCOL_SHADOWS_REMOVED:
    if shadows is not empty:
      → error "ledger version doesn't support
        shadows"

  if BucketT is not LiveBucket:
    if not snap.isEmpty()
        AND snap.bucketVersion <
            FIRST_PROTOCOL_SUPPORTING_
            PERSISTENT_EVICTION:
      → error "ledger version doesn't support
        Archival BucketList"

  for each b in shadows:
    mInputShadowBucketHashes.push(hex(b.hash))

  startMerge(app, maxProtocolVersion,
    countMergeEvents, level)
```

**Calls**: [startMerge](#startmerge)

### setLiveOutput

```
setLiveOutput(output):
  mState = FB_LIVE_OUTPUT
  mOutputBucketHash = hex(output.getHash())
  mOutputBucket = output
  checkState()
```

### checkHashesMatch

```
checkHashesMatch():
  if shadows not empty:
    ASSERT: shadows.size == shadowHashes.size
    for each (shadow, hash) pair:
      ASSERT: shadow.getHash() == hash

  if inputSnapBucket exists:
    ASSERT: inputSnapBucket.hash == snapHash
  if inputCurrBucket exists:
    ASSERT: inputCurrBucket.hash == currHash
  if mergeComplete() and outputHash not empty:
    ASSERT: outputBucket.hash == outputHash
```

### checkState

"Not all combinations of state and values are
 valid; limit states to only those useful for
 the lifecycles in the program."

```
checkState():
  case FB_CLEAR:
    ASSERT: no shadows, no snap, no curr
    ASSERT: no output, no future
    ASSERT: all hashes empty

  case FB_LIVE_INPUTS:
    ASSERT: snap and curr exist
    ASSERT: future is valid
    ASSERT: no output, outputHash empty
    checkHashesMatch()

  case FB_LIVE_OUTPUT:
    ASSERT: mergeComplete()
    ASSERT: output exists, future invalid
    ASSERT: outputHash not empty
    checkHashesMatch()

  case FB_HASH_INPUTS:
    ASSERT: no live buckets, no output
    ASSERT: no future
    ASSERT: snapHash and currHash not empty
    ASSERT: outputHash empty

  case FB_HASH_OUTPUT:
    ASSERT: no live buckets, no output
    ASSERT: no future
    ASSERT: snapHash and currHash empty
    ASSERT: outputHash not empty
```

### clear

```
clear():
  mState = FB_CLEAR
  clearInputs()
  clearOutput()
```

### isLive / isMerging / hasHashes / isClear

```
isLive():
  → mState == FB_LIVE_INPUTS
    OR mState == FB_LIVE_OUTPUT

isMerging():
  → mState == FB_LIVE_INPUTS

hasHashes():
  → mState == FB_HASH_INPUTS
    OR mState == FB_HASH_OUTPUT

isClear():
  → mState == FB_CLEAR
```

### mergeComplete

```
mergeComplete():
  ASSERT: isLive()
  if mOutputBucket exists:
    → true
  → futureIsReady(mOutputBucketFuture)
```

### resolve

```
resolve():
  checkState()
  ASSERT: isLive()

  if mState == FB_LIVE_OUTPUT:
    → mOutputBucket

  clearInputs()

  if mOutputBucket is null:
    mOutputBucket = mOutputBucketFuture.get()
    mOutputBucketHash = hex(mOutputBucket.hash)
    "Explicitly reset shared_future to ensure
     destruction of shared state"
    mOutputBucketFuture = empty

  mState = FB_LIVE_OUTPUT
  checkState()
  → mOutputBucket
```

### hasOutputHash / getOutputHash

```
hasOutputHash():
  if mState == FB_LIVE_OUTPUT
      OR mState == FB_HASH_OUTPUT:
    ASSERT: outputHash not empty
    → true
  → false

getOutputHash():
  ASSERT: mState in {FB_LIVE_OUTPUT,
    FB_HASH_OUTPUT}
  ASSERT: outputHash not empty
  → mOutputBucketHash
```

### Helper: getAvailableTimeForMerge

```
getAvailableTimeForMerge(app, level):
  closeTime = MIN_LEDGER_CLOSE_TIME_MS / 1000
  if level >= 1:
    → closeTime * levelHalf(level - 1)
  → closeTime
```

### startMerge

```
startMerge(app, maxProtocolVersion,
    countMergeEvents, level):
  ASSERT: mState == FB_LIVE_INPUTS
  ASSERT: curr and snap not null
  ASSERT: future not valid, output is null

  bm = app.getBucketManager()

  if BucketT is LiveBucket:
    shadows = mInputShadowBuckets
    shadowHashes = [b.hash for b in shadows]

  mk = MergeKey(keepTombstoneEntries(level),
    curr.hash, snap.hash, shadowHashes)

  "It's possible we're running a merge that's
   already running, e.g. due to having been
   serialized and immediately deserialized"
  f = bm.getMergeFuture(mk)
  if f.valid():
    mOutputBucketFuture = f
    checkState()
    return

  doFsync = not app.config.DISABLE_XDR_FSYNC

  task = async:
    → BucketT::merge(bm, maxProtocolVersion,
        curr, snap, shadows,
        keepTombstoneEntries(level),
        countMergeEvents, ctx, doFsync)

  mOutputBucketFuture = task.future.share()
  bm.putMergeFuture(mk, mOutputBucketFuture)
  app.postOnBackgroundThread(task)
  checkState()
```

**Calls**: [BucketT::merge](BucketBase.pc.md#merge), [BucketManager::getMergeFuture](BucketManager.pc.md#getmergefuture), [BucketManager::putMergeFuture](BucketManager.pc.md#putmergefuture)

### makeLive

```
makeLive(app, maxProtocolVersion, level):
  checkState()
  ASSERT: not isLive()
  ASSERT: hasHashes()
  bm = app.getBucketManager()

  if hasOutputHash():
    b = bm.getBucketByHash(
      hexToBin(getOutputHash()))
    setLiveOutput(b)
  else:
    ASSERT: mState == FB_HASH_INPUTS
    mInputCurrBucket = bm.getBucketByHash(
      hexToBin(mInputCurrBucketHash))
    mInputSnapBucket = bm.getBucketByHash(
      hexToBin(mInputSnapBucketHash))

    ASSERT: mInputShadowBuckets is empty
    for each h in mInputShadowBucketHashes:
      b = bm.getBucketByHash(hexToBin(h))
      ASSERT: b is not null
      mInputShadowBuckets.push(b)

    mState = FB_LIVE_INPUTS
    startMerge(app, maxProtocolVersion,
      countMergeEvents=true, level)
    ASSERT: isLive()
```

**Calls**: [setLiveOutput](#setliveoutput), [startMerge](#startmerge)

### getHashes

```
getHashes():
  hashes = []
  if inputCurrBucketHash not empty:
    hashes.push(inputCurrBucketHash)
  if inputSnapBucketHash not empty:
    hashes.push(inputSnapBucketHash)
  for each h in inputShadowBucketHashes:
    hashes.push(h)
  if outputBucketHash not empty:
    hashes.push(outputBucketHash)
  → hashes
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~400   | ~200       |
| Functions     | 17     | 15         |
