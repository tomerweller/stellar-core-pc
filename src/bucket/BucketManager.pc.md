## Pseudocode: stellar-core/src/bucket/BucketManager.cpp

Manages the lifecycle of the BucketList: creation, adoption, garbage
collection, eviction scans, snapshotting, and state reconstruction. Owns
the shared bucket maps for both Live and HotArchive bucket types, the
merge-future tracking, and the background eviction subsystem.

CONST kLockFilename = "stellar-core.lock"
CONST SKIP_1, SKIP_2, SKIP_3, SKIP_4  // ledger skip-list intervals

---

### create

```
bucket_mgr = new BucketManager(app_connector)
bucket_mgr.initialize()
→ bucket_mgr
```

---

### BucketManager (constructor)

```
store app_connector, config references
initialize all bucket list pointers to null
initialize metrics counters:
  batch object inserts (live + archive)
  batch add timers (live + archive)
  snap merge timer
  shared bucket size counter
  live/archive bucket list size counters
  cache hit/miss meters
  index cache entries/bytes counters
  eviction counters + statistics

for each type t in LedgerEntryTypeAndDurability:
  create entry-count counter for t
  create entry-size counter for t
```

---

### initialize

```
ASSERT: threadIsMain()
d = config.BUCKET_DIR_PATH

if not exists(d):
  if not mkpath(d):
    error "Unable to create bucket directory"

"Acquire exclusive lock on buckets folder"
lock = d + "/" + kLockFilename
lockFile(lock)
  on failure: error with access-rights hint

mLockedBucketDir = d
mTmpDirManager = new TmpDirManager(d + "/tmp")
mLiveBucketList = new LiveBucketList()
mHotArchiveBucketList = new HotArchiveBucketList()
mSnapshotManager = new BucketSnapshotManager(
  app_connector,
  LiveBucketListSnapshot(liveBL, empty_header),
  HotArchiveBucketListSnapshot(hotBL, empty_header),
  config.QUERY_SNAPSHOT_LEDGERS
)

"Create persistent publish directories"
createPublishDir(LEDGER, config)
createPublishDir(TRANSACTIONS, config)
createPublishDir(RESULTS, config)
HistoryManager::createPublishQueueDir(config)
```

**Calls**: `BucketSnapshotManager`, `createPublishDir`,
`HistoryManager::createPublishQueueDir`

---

### dropAll

```
ASSERT: threadIsMain()  (via deleteEntireBucketDir)
deleteEntireBucketDir()
initialize()
```

---

### deleteEntireBucketDir

```
d = config.BUCKET_DIR_PATH
if exists(d):
  deleteTmpDirAndUnlockBucketDir()
  "Delete all buckets, even live canonical ones"
  deltree(d)
```

---

### deleteTmpDirAndUnlockBucketDir

```
"Delete $BUCKET_DIR_PATH/tmp/bucket (merges in progress)"
reset mWorkDir

"Delete $BUCKET_DIR_PATH/tmp (history files too)"
reset mTmpDirManager

if mLockedBucketDir:
  lock = config.BUCKET_DIR_PATH + "/" + kLockFilename
  ASSERT: exists(lock)
  unlockFile(lock)
  reset mLockedBucketDir
```

---

### Helper: bucketBasename

```
→ "bucket-" + hexHash + ".xdr"
```

---

### Helper: isBucketFile

```
→ name matches regex "^bucket-[a-z0-9]{64}\.xdr(\.gz)?$"
```

---

### Helper: extractFromFilename

```
→ hexToBin256(name[7..71])
```

---

### bucketFilename (hash string)

```
→ getBucketDir() + "/" + bucketBasename(hexHash)
```

---

### bucketFilename (hash binary)

```
→ bucketFilename(binToHex(hash))
```

---

### bucketIndexFilename

```
→ getBucketDir() + "/bucket-" + hexHash + ".index"
```

---

### getTmpDir

```
lock(mBucketMutex)
if not mWorkDir:
  mWorkDir = mTmpDirManager.tmpDir("bucket")
→ mWorkDir.getName()
```

---

### renameBucketDirFile

```
if config.DISABLE_XDR_FSYNC:
  → rename(src, dst)
else:
  → durableRename(src, dst, getBucketDir())
```

---

### adoptFileAsBucket<LiveBucket>

```
lock(mBucketMutex)
→ adoptFileAsBucketInternal(
    filename, hash, mergeKey, index,
    mSharedLiveBuckets, mLiveBucketFutures)
```

---

### adoptFileAsBucket<HotArchiveBucket>

```
lock(mBucketMutex)
→ adoptFileAsBucketInternal(
    filename, hash, mergeKey, index,
    mSharedHotArchiveBuckets,
    mHotArchiveBucketFutures)
```

---

### adoptFileAsBucketInternal

"If this adoption was a merge, drop any strong reference
we were retaining pointing to the shared_future it was
being produced within"

```
if mergeKey:
  futureMap.erase(mergeKey)

b = getBucketByHashInternal(hash, bucketMap)
if b exists:
  "Bucket already known — delete redundant file"
  remove(filename)
  maybeSetIndex(b, index)
else:
  canonicalName = bucketFilename(hash)
  if not renameBucketDirFile(filename, canonicalName):
    "Race condition with external systems — retry"
    sleep(1 second)
    if not renameBucketDirFile(filename, canonicalName):
      error "Failed to rename bucket"

  b = new BucketT(canonicalName, hash, index)
  bucketMap.insert(hash → b)
  updateSharedBucketSize()

ASSERT: b is not null

if mergeKey:
  "Weakly record input/output mapping"
  mFinishedMerges.recordMerge(mergeKey, hash)

→ b
```

**Calls**: `getBucketByHashInternal`, `maybeSetIndex`,
`renameBucketDirFile`, `updateSharedBucketSize`,
`mFinishedMerges.recordMerge`
REF: BucketMergeMap::recordMerge

---

### noteEmptyMergeOutput<LiveBucket|HotArchiveBucket>

```
lock(mBucketMutex)
→ noteEmptyMergeOutputInternal(mergeKey, futureMap)
```

---

### noteEmptyMergeOutputInternal

"We do want to remove the mergeKey from futures so the
map does not grow without bound and input buckets get GCed.
But we do not record empty merges in mFinishedMerges
because many different mergeKeys produce empty output."

```
futureMap.erase(mergeKey)
```

---

### getBucketIfExists<LiveBucket|HotArchiveBucket>

```
lock(mBucketMutex)
→ getBucketIfExistsInternal(hash, bucketMap)
```

---

### getBucketIfExistsInternal

```
i = bucketMap.find(hash)
if found:
  → i.value
→ null
```

---

### getBucketByHash<LiveBucket|HotArchiveBucket>

```
lock(mBucketMutex)
→ getBucketByHashInternal(hash, bucketMap)
```

---

### getBucketByHashInternal

```
if hash is zero:
  → new empty BucketT

i = bucketMap.find(hash)
if found:
  → i.value

canonicalName = bucketFilename(hash)
if exists(canonicalName):
  p = new BucketT(canonicalName, hash, no_index)
  bucketMap.insert(hash → p)
  updateSharedBucketSize()
  → p

→ null
```

---

### getMergeFuture<LiveBucket|HotArchiveBucket>

```
lock(mBucketMutex)
→ getMergeFutureInternal(key, futureMap)
```

---

### getMergeFutureInternal

```
i = futureMap.find(key)
if not found:
  "No live future — check finished merges"
  if mFinishedMerges.findMergeFor(key, bucketHash):
    bucket = getBucketByHash(bucketHash)
    if bucket:
      create resolved future with bucket
      mergeCounters.finishedReattachments += 1
      → future
  → empty future

"Running future found"
mergeCounters.runningReattachments += 1
→ i.value
```

**Calls**: `mFinishedMerges.findMergeFor`, `getBucketByHash`
REF: BucketMergeMap::findMergeFor

---

### putMergeFuture<LiveBucket|HotArchiveBucket>

```
lock(mBucketMutex)
futureMap.insert(key → future)
```

---

### readMergeCounters<LiveBucket|HotArchiveBucket>

```
lock(mBucketMutex)
→ respective merge counters
```

---

### incrMergeCounters<LiveBucket|HotArchiveBucket>

```
lock(mBucketMutex)
MUTATE respective merge counters += delta
```

---

### getBucketListReferencedBuckets

```
referenced = empty set

for each bucket list (live, hot archive):
  for each level i:
    add level.getCurr().hash to referenced
    add level.getSnap().hash to referenced
    for each h in level.getNext().getHashes():
      add h to referenced

→ referenced
```

---

### getAllReferencedBuckets

```
referenced = getBucketListReferencedBuckets()

"Retain any bucket referenced by LCL"
for each h in has.allBuckets():
  add h to referenced

"Retain buckets referenced by publish queue"
for each h in getBucketsReferencedByPublishQueue():
  add h to referenced
  "Project through finished merges to find outputs
   we need to retain for merge resynthesis"
  mFinishedMerges.getOutputsUsingInput(h, referenced)

→ referenced
```

**Calls**: `getBucketListReferencedBuckets`,
`HistoryManager::getBucketsReferencedByPublishQueue`,
`mFinishedMerges.getOutputsUsingInput`

---

### cleanupStaleFiles

```
ASSERT: threadIsMain()
GUARD config.DISABLE_BUCKET_GC  → return

lock(mBucketMutex)
referenced = getAllReferencedBuckets(has)
add all mSharedLiveBuckets hashes to referenced
add all mSharedHotArchiveBuckets hashes to referenced

for each file f in bucketDir matching isBucketFile:
  hash = extractFromFilename(f)
  if hash not in referenced:
    remove file
    remove index file
```

---

### forgetUnreferencedBuckets

```
lock(mBucketMutex)
referenced = getAllReferencedBuckets(has)
blReferenced = getBucketListReferencedBuckets()

for each bucket map (live, hot archive):
  for each entry (hash → bucket) in map:
    "Delete indexes for buckets no longer in bucket list"
    if bucket.isIndexed
       and bucket.refcount == 1
       and hash not in blReferenced:
      bucket.freeIndex()

    "Only drop if bucket list forgot and no other refs"
    if hash not in referenced
       and bucket.refcount == 1:
      if filename is not empty
         and not DISABLE_BUCKET_GC:
        remove bucket file
        remove .gz file
        remove index file

      "Forget finished merge records for this bucket"
      for each forgottenMergeKey in
          mFinishedMerges.forgetAllMergesProducing(hash):
        if forgottenMergeKey in futureMap:
          "Unexpected live future — mop up"
          futureMap.erase(forgottenMergeKey)

      bucketMap.erase(hash)

updateSharedBucketSize()
```

**Calls**: `getAllReferencedBuckets`,
`getBucketListReferencedBuckets`,
`mFinishedMerges.forgetAllMergesProducing`

---

### addLiveBatch

```
timer = mBucketAddLiveBatch.TimeScope()
mark batch size = initEntries + liveEntries + deadEntries

mLiveBucketList.addBatch(
  app, header.ledgerSeq, header.ledgerVersion,
  initEntries, liveEntries, deadEntries)

MUTATE mLiveBucketListSizeCounter = mLiveBucketList.getSize()
reportBucketEntryCountMetrics()
reportLiveBucketIndexCacheMetrics()
```

**Calls**: `LiveBucketList::addBatch`
REF: LiveBucketList::addBatch

---

### addHotArchiveBatch

```
ASSERT: protocolVersion >=
  FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION

timer = mBucketAddArchiveBatch.TimeScope()
mark batch size = archivedEntries + restoredEntries

"Hot archive should never modify existing entry"
mHotArchiveBucketList.addBatch(
  app, header.ledgerSeq, header.ledgerVersion,
  archivedEntries, restoredEntries)

MUTATE mArchiveBucketListSizeCounter =
  mHotArchiveBucketList.getSize()
```

**Calls**: `HotArchiveBucketList::addBatch`
REF: HotArchiveBucketList::addBatch

---

### snapshotLedger

"Updates LedgerHeader to reflect current bucket list state"

```
@version(>= FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
  hash = SHA256(
    mLiveBucketList.getHash() +
    mHotArchiveBucketList.getHash())
@version(< FIRST_PROTOCOL_SUPPORTING_PERSISTENT_EVICTION):
  hash = mLiveBucketList.getHash()

MUTATE currentHeader.bucketListHash = hash
calculateSkipValues(currentHeader)
```

---

### calculateSkipValues

```
if (ledgerSeq % SKIP_1) == 0:
  v = ledgerSeq - SKIP_1
  if v > 0 and (v % SKIP_2) == 0:
    v = ledgerSeq - SKIP_2 - SKIP_1
    if v > 0 and (v % SKIP_3) == 0:
      v = ledgerSeq - SKIP_3 - SKIP_2 - SKIP_1
      if v > 0 and (v % SKIP_4) == 0:
        MUTATE skipList[3] = skipList[2]
      MUTATE skipList[2] = skipList[1]
    MUTATE skipList[1] = skipList[0]
  MUTATE skipList[0] = currentHeader.bucketListHash
```

---

### maybeSetIndex

```
if not isShutdown() and index exists and not b.isIndexed():
  b.setIndex(index)
```

---

### startBackgroundEvictionScan

```
ASSERT: mSnapshotManager is not null
ASSERT: mEvictionFuture is not valid
ASSERT: mEvictionStatistics is not null

searchableBL = mSnapshotManager
  .copySearchableLiveBucketListSnapshot()

"Snapshot should be based on lcl ledger"
ASSERT: searchableBL.getLedgerSeq() == ledgerSeq - 1

sas = cfg.stateArchivalSettings()

task = background task:
  → searchableBL.scanForEviction(
      ledgerSeq, counters,
      cfg.evictionIterator(), stats, sas, ledgerVers)

mEvictionFuture = task.get_future()
post task on eviction background thread
```

**Calls**: `BucketSnapshotManager::copySearchableLiveBucketListSnapshot`,
`SearchableLiveBucketListSnapshot::scanForEviction`

---

### resolveBackgroundEvictionScan

```
ASSERT: mEvictionStatistics is not null

if mEvictionFuture is not valid:
  startBackgroundEvictionScan(
    ledgerSeq, ledgerVers, networkConfig)

evictionCandidates = mEvictionFuture.get()

"If eviction settings changed, restart scan"
if not evictionCandidates.isValid(
    ledgerSeq, ledgerVers, sas):
  startBackgroundEvictionScan(...)
  evictionCandidates = mEvictionFuture.get()

"Filter out entries whose TTL was modified this ledger"
for each entry in evictionCandidates.eligibleEntries:
  if getTTLKey(entry) in modifiedKeys:
    remove entry from eligible list

remainingToEvict = sas.maxEntriesToArchive
newEvictionIterator = endOfRegionIterator
deletedKeys = []
archivedEntries = []

"Only evict up to maxEntriesToArchive"
while remainingToEvict > 0 and entries remain:
  ltx.erase(entryKey)
  ltx.erase(ttlKey)
  remainingToEvict -= 1

  if isTemporaryEntry(entry):
    deletedKeys.add(entryKey)
  else:
    archivedEntries.add(entry)

  deletedKeys.add(ttlKey)

  age = ledgerSeq - entry.liveUntilLedger
  mEvictionStatistics.recordEvictedEntry(age)
  mBucketListEvictionCounters.entriesEvicted += 1

  newEvictionIterator = entry.iter
  remove entry from eligible

"If could not evict entire scan region, iterator
 stays at last evicted entry"
if remainingToEvict != 0:
  newEvictionIterator = endOfRegionIterator

networkConfig.updateEvictionIterator(ltx, newEvictionIterator)
→ { deletedKeys, archivedEntries }
```

**Calls**: `startBackgroundEvictionScan`,
`networkConfig.updateEvictionIterator`
REF: SorobanNetworkConfig::updateEvictionIterator

---

### checkForMissingBucketsFiles

```
buckets = has.allBuckets()
→ filter buckets where:
    hash is not zero AND file does not exist
```

---

### assumeState

```
ASSERT: threadIsMain()

for each bucket list (live, then hot archive if present):
  for each level i:
    curr = getBucketByHash(hasBuckets[i].curr)
    snap = getBucketByHash(hasBuckets[i].snap)
    GUARD (not curr or not snap) →
      error "Missing bucket files"

    if hasBuckets[i].next has output hash:
      nextBucket = getBucketByHash(outputHash)
      GUARD not nextBucket →
        error "Missing future bucket files"

    "Buckets on BucketList should always be indexed"
    ASSERT: curr is empty or indexed
    ASSERT: snap is empty or indexed
    if nextBucket:
      ASSERT: nextBucket is empty or indexed

    level[i].setCurr(curr)
    level[i].setSnap(snap)
    level[i].setNext(nextFuture)

mLiveBucketList.maybeInitializeCaches(config)

if restartMerges:
  mLiveBucketList.restartMerges(
    app, maxProtocolVersion, has.currentLedger)
  if has.hasHotArchiveBuckets():
    mHotArchiveBucketList.restartMerges(
      app, maxProtocolVersion, has.currentLedger)

cleanupStaleFiles(has)
```

**Calls**: `getBucketByHash`, `LiveBucketList::restartMerges`,
`HotArchiveBucketList::restartMerges`, `cleanupStaleFiles`

---

### reportLiveBucketIndexCacheMetrics

```
totalCacheEntries = 0
totalEstimatedBytes = 0

for each level i in LiveBucketList:
  for each bucket in [level.getCurr(), level.getSnap()]:
    if bucket is not empty:
      cacheSize = bucket.getIndexCacheSize()
      totalCacheEntries += cacheSize
      if cacheSize > 0:
        counters = bucket.getBucketEntryCounters()
        accountCount = counters.counts[ACCOUNT]
        accountSize = counters.sizes[ACCOUNT]
        ASSERT: accountCount > 0
        totalEstimatedBytes +=
          cacheSize * (accountSize / accountCount)

MUTATE mLiveBucketIndexCacheEntries = totalCacheEntries
MUTATE mLiveBucketIndexCacheBytes = totalEstimatedBytes
```

---

### reportBucketEntryCountMetrics

```
counters = mLiveBucketList.sumBucketEntryCounters()
for each (type, count) in counters.entryTypeCounts:
  ensure counter exists for type
  MUTATE countCounter = count
  MUTATE sizeCounter = counters.entryTypeSizes[type]
```

---

### Helper: loadEntriesFromBucket

"Loads a single bucket into map, deleting dead entries
and inserting live/init entries. Call old-to-new."

```
for each entry e in BucketInputIterator(bucket):
  if e.type is LIVEENTRY or INITENTRY:
    map[LedgerEntryKey(e.liveEntry)] = e.liveEntry
  else:
    GUARD e.type != DEADENTRY →
      error "Malformed bucket: unexpected entry"
    erased = map.erase(e.deadEntry)
    if erased != 1:
      error "DEADENTRY does not exist in ledger"
```

---

### Helper: loadEntriesFromHotArchiveBucket

"Loads a single hot archive bucket into map,
deleting tombstones and inserting archived entries.
Call old-to-new."

```
for each entry e in HotArchiveBucketInputIterator(bucket):
  if e.type is HOT_ARCHIVE_ARCHIVED:
    map[LedgerEntryKey(e.archivedEntry)] = e.archivedEntry
  else:
    GUARD e.type != HOT_ARCHIVE_LIVE →
      error "Malformed hot archive bucket"
    map.erase(e.key)
```

---

### loadCompleteBucketListStateHelper

```
ledgerMap = empty map
hashes = []

"Iterate levels from highest to lowest (old to new)"
for i from numLevels down to 1:
  hashes.add(buckets[i-1].snap, "snap {i-1}")
  hashes.add(buckets[i-1].curr, "curr {i-1}")

for each (hash, name) in hashes:
  if hash is zero: continue
  b = getBucketByHash(hash)
  GUARD not b → error "missing bucket"
  loadFunc(b, name, ledgerMap)

→ ledgerMap
```

---

### loadCompleteLedgerState

```
→ loadCompleteBucketListStateHelper(
    has.currentBuckets, loadEntriesFromBucket)
```

---

### loadCompleteHotArchiveState

```
→ loadCompleteBucketListStateHelper(
    has.hotArchiveBuckets,
    loadEntriesFromHotArchiveBucket)
```

---

### mergeBuckets

```
ASSERT: threadIsMain()
ledgerMap = loadCompleteLedgerState(has)
meta.ledgerVersion = config.LEDGER_PROTOCOL_VERSION

out = LiveBucketOutputIterator(
  tmpDir, keepTombstones=false, meta)

for each (key, entry) in ledgerMap:
  be = BucketEntry(type=LIVEENTRY, liveEntry=entry)
  out.put(be)

→ out.getBucket(self)
```

**Calls**: `loadCompleteLedgerState`,
`LiveBucketOutputIterator::put`, `LiveBucketOutputIterator::getBucket`

---

### Helper: visitBucketEntries

```
stopIteration = false

for each entry e in BucketInputIterator(bucket):
  if e is not tombstone:
    liveEntry = getLiveEntry(e)

    if not visitShadowedEntries:
      if liveEntry key already in processedEntries:
        continue
      add key to processedEntries

    if minLedger and liveEntry.lastModified < minLedger:
      stopIteration = true
      continue

    if not filterEntry(liveEntry):
      continue

    if not acceptEntry(liveEntry):
      stopIteration = true
      break
  else:
    if not visitShadowedEntries:
      add dead-entry key to processedEntries

→ not stopIteration
```

---

### visitLedgerEntries

```
processedEntries = empty set
hashes = []

if visitLiveBucketList:
  for each level i in LiveBucketList:
    hashes.add(has.currentBuckets[i].curr, "curr i")
    hashes.add(has.currentBuckets[i].snap, "snap i")
else:
  for each level i in HotArchiveBucketList:
    hashes.add(has.hotArchiveBuckets[i].curr, "curr i")
    hashes.add(has.hotArchiveBuckets[i].snap, "snap i")

for each (hash, name) in hashes:
  if hash is zero: continue

  if visitLiveBucketList:
    b = getBucketByHash<LiveBucket>(hash)
    GUARD not b → error "missing bucket"
    continueIteration = visitBucketEntries(
      includeAllStates, b, name, minLedger,
      filterEntry, acceptEntry, processedEntries)
  else:
    b = getBucketByHash<HotArchiveBucket>(hash)
    GUARD not b → error "missing bucket"
    continueIteration = visitBucketEntries(
      includeAllStates, b, name, minLedger,
      filterEntry, acceptEntry, processedEntries)

  if not continueIteration:
    break
```

---

### scheduleVerifyReferencedBucketsWork

```
ASSERT: threadIsMain()
lock(mBucketMutex)
hashes = getAllReferencedBuckets(has)
seq = []

for each hash h in hashes:
  if h is zero: continue

  maybeLiveBucket = getBucketByHash<LiveBucket>(h)
  if not maybeLiveBucket:
    hotBucket = getBucketByHash<HotArchiveBucket>(h)
    "Check both live and hot archive for hash;
     no hash collisions due to MetaEntry type field"
    GUARD not hotBucket →
      error "Missing referenced bucket"
    seq.add(VerifyBucketWork<HotArchiveBucket>(
      hotBucket.filename, hotBucket.hash))
  else:
    seq.add(VerifyBucketWork<LiveBucket>(
      maybeLiveBucket.filename, maybeLiveBucket.hash))

→ workScheduler.schedule(
    WorkSequence("verify-referenced-buckets", seq))
```

**Calls**: `getAllReferencedBuckets`, `getBucketByHash`,
`WorkScheduler::scheduleWork`

---

### updateSharedBucketSize

```
MUTATE mSharedBucketsSize =
  mSharedHotArchiveBuckets.size()
  + mSharedLiveBuckets.size()
```

---

### shutdown

```
MUTATE mIsShutdown = true
```

---

### isShutdown

```
→ mIsShutdown
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~1560  | ~480       |
| Functions     | 42     | 42         |
