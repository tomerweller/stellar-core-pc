## Pseudocode: stellar-core/src/historywork/VerifyBucketWork.cpp

Extends BasicWork. Template class for LiveBucket and HotArchiveBucket. Verifies a bucket file's hash and builds its index, running on a background thread.

### constructor

```
store bucketFile, hash, index (output ref), onFailure callback
retry = NEVER
```

### onRun

```
if mDone:
  → mEc ? FAILURE : SUCCESS

spawnVerifier()
→ WAITING
```

### spawnVerifier

```
GUARD fileSize > MAX_HISTORY_ARCHIVE_BUCKET_SIZE:
  mEc = io_error
  mDone = true
  → return

"Run verification on background thread"
postOnBackgroundThread:
  GUARD self not alive or aborting → return

  index = createIndex<BucketT>(bucketManager, filename, hash,
                                workerIOContext, hasher)
  GUARD aborting → return
  ASSERT: index is not null

  vHash = hasher.finish()
  if vHash == hash:
    "Verified hash"
  else:
    "FAILED verifying hash"
    ec = io_error

  postOnMainThread:
    if self alive:
      if !aborting and index valid:
        self.mIndex = move(index)
      self.mEc = ec
      self.mDone = true
      self.wakeUp()
```

**Calls**: createIndex (BucketUtils)

### onFailureRaise

```
if mOnFailure:
  mOnFailure()
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 110    | 35         |
| Functions     | 4      | 4          |
