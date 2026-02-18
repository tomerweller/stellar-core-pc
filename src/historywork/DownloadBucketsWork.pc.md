## Pseudocode: stellar-core/src/historywork/DownloadBucketsWork.cpp

Extends BatchWork. Downloads, verifies, indexes, and adopts both LiveBucket and HotArchiveBucket files. For each bucket hash, yields a 3-step work sequence: download → verify+index → adopt.

### constructor

```
store liveBucketsState(liveBuckets, liveHashes)
store hotBucketsState(hotBuckets, hotHashes)
store downloadDir, archive
```

### getStatus

```
if not done and not aborting:
  if hashes not empty:
    numStarted = distance(live.begin, live.nextIter) +
                 distance(hot.begin, hot.nextIter)
    numDone = numStarted - numWorksInBatch
    total = live.hashes.size + hot.hashes.size
    pct = (100 * numDone) / total
    → "downloading and verifying buckets: numDone/total (pct%)"
→ BatchWork::getStatus()
```

### hasNext

```
→ live.nextIter != live.hashes.end OR
  hot.nextIter != hot.hashes.end
```

### resetIter

```
live.nextIter = live.hashes.begin
hot.nextIter = hot.hashes.begin
```

### onSuccessCb<BucketT>

"To avoid dangling references, maintain a map of index pointers and do a
 lookup inside the callback instead of capturing anything by reference."

```
lock state.mutex
  bucketPath = ft.localPath_nogz()
  indexIter = state.indexMap.find(currId)
  ASSERT: indexIter found
  ASSERT: indexIter.value is not null
  index = move indexIter.value
  state.indexMap.erase(currId)
unlock

bucket = bucketManager.adoptFileAsBucket<BucketT>(
  bucketPath, hexToBin256(hash), mergeKey=null, index)

lock state.mutex
  MUTATE state buckets[hash] = bucket
unlock
```

**Calls**: BucketManager::adoptFileAsBucket

### prepareWorkForBucketType<BucketT>

"Helper function returns pair of verifyBucketWork and a callback to adopt the verified BucketList."

```
lock state.mutex
  currId = state.indexId++
  insert (currId, null) into state.indexMap
  ASSERT: insertion succeeded
unlock

verifyWork = new VerifyBucketWork<BucketT>(
  app, ft.localPath_nogz, hexToBin256(hash), indexRef, failureCb)

adoptBucketCb = callback(app):
  if self alive:
    onSuccessCb<BucketT>(app, ft, hash, currId, state)
  → true

state.nextIter++

→ (verifyWork, adoptBucketCb)
```

**Calls**: [VerifyBucketWork](VerifyBucketWork.pc.md#constructor)

### yieldMoreWork

"Every Bucket we need to download goes through three steps each:
 1. Download the bucket file from the archive and unzip it (getFileWork)
 2. Verify and index the bucket file (verifyWork)
 3. Once verified, pass the Bucket to the BucketManager to be adopted (adoptWork)
 First, we iterate through all the live buckets, then the hot archive buckets."

```
GUARD !hasNext() → error

isHotHash = (live.nextIter == live.hashes.end)
hash = isHotHash ? *hot.nextIter : *live.nextIter

ft = FileTransferInfo(downloadDir, BUCKET, hash)
getFileWork = new GetAndUnzipRemoteFileWork(app, ft, archive)

failureCb = callback to log archive name on failure

if isHotHash:
  (verifyWork, adoptBucketCb) = prepareWorkForBucketType<HotArchiveBucket>(
    hash, ft, failureCb, hotBucketsState)
else:
  (verifyWork, adoptBucketCb) = prepareWorkForBucketType<LiveBucket>(
    hash, ft, failureCb, liveBucketsState)

adoptWork = new WorkWithCallback("adopt-verified-bucket", adoptBucketCb)

→ WorkSequence [getFileWork, verifyWork, adoptWork]
```

**Calls**: [GetAndUnzipRemoteFileWork](GetAndUnzipRemoteFileWork.pc.md#constructor) | [VerifyBucketWork](VerifyBucketWork.pc.md#constructor)

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | 185    | 75         |
| Functions     | 7      | 7          |
