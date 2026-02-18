## Pseudocode: stellar-core/src/catchup/IndexBucketsWork.cpp

Spawns parallel background jobs to index bucket files,
loading persisted indexes from disk when available or
creating new ones from the bucket data.

### IndexWork::onRun

```
IndexWork.onRun():
  if state == WORK_WAITING:
    postWork()
  -> state
```

**Calls**: [postWork](#indexworkpostwork)

### IndexWork::onAbort

```
IndexWork.onAbort():
  -> true
```

### IndexWork::onReset

```
IndexWork.onReset():
  state = WORK_WAITING
```

### IndexWork::postWork

```
IndexWork.postWork():
  post to background thread:
    GUARD self is null OR aborting -> return

    indexFilename = bucketManager
      .bucketIndexFilename(bucket.hash)

    if config.BUCKETLIST_DB_PERSIST_INDEX
       AND file exists(indexFilename):
      try:
        index = loadIndex(
          bucketManager, indexFilename,
          bucket.size)
      catch runtime_error:
        "invalid or corrupt index file"

      if index is null:
        "outdated index file"
        remove indexFilename

    if index is null:
      index = createIndex(
        bucketManager, bucket.filename,
        bucket.hash)

    post to main thread:
      if index exists:
        state = WORK_SUCCESS
        if not aborting:
          bucketManager.maybeSetIndex(
            bucket, index)
      else:
        state = WORK_FAILURE
      wakeUp()
```

**Calls**: [BucketManager::maybeSetIndex](../bucket/BucketManager.pc.md#maybeSetIndex)

### IndexBucketsWork::doWork

```
IndexBucketsWork.doWork():
  if not workSpawned:
    spawnWork()
  -> checkChildrenStatus()
```

**Calls**: [spawnWork](#indexbucketsworkspawnwork)

### IndexBucketsWork::doReset

```
IndexBucketsWork.doReset():
  workSpawned = false
```

### IndexBucketsWork::spawnWork

```
IndexBucketsWork.spawnWork():
  indexedBuckets = empty set

  for each bucket in mBuckets:
    "don't index empty bucket or buckets already
     being indexed. Sometimes one level's snap
     bucket may be another level's future bucket."
    if bucket.isEmpty
       OR bucket.isIndexed
       OR bucket.hash already in indexedBuckets:
      continue
    insert bucket.hash into indexedBuckets
    addWork<IndexWork>(bucket)

  workSpawned = true
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~140   | ~65        |
| Functions     | 6      | 6          |
