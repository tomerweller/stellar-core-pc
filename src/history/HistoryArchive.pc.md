## Pseudocode: stellar-core/src/history/HistoryArchive.cpp

Manages HistoryArchiveState (HAS) — the snapshot of bucket list
state at a given ledger. Handles serialization, path resolution,
bucket list validation, and archive command formatting.

CONST HISTORY_ARCHIVE_STATE_VERSION_BEFORE_HOT_ARCHIVE = (version without hot archive)
CONST HISTORY_ARCHIVE_STATE_VERSION_WITH_HOT_ARCHIVE = (version with hot archive)

---

### Helper: formatString

```
formatString(templateString, tokens...):
  try:
    → fmt_format(templateString, tokens...)
  on format error:
    raise "failed to format command string"
```

---

### futuresAllResolved

```
futuresAllResolved():
  for each level in currentBuckets:
    if level.next.isMerging():
      → false

  for each level in hotArchiveBuckets:
    if level.next.isMerging():
      → false

  → true
```

---

### futuresAllClear

```
futuresAllClear():
  → all currentBuckets have level.next.isClear()
    AND all hotArchiveBuckets have level.next.isClear()
```

---

### resolveAllFutures

```
resolveAllFutures():
  for each level in currentBuckets:
    if level.next.isMerging():
      level.next.resolve()

  for each level in hotArchiveBuckets:
    if level.next.isMerging():
      level.next.resolve()
```

---

### resolveAnyReadyFutures

```
resolveAnyReadyFutures():
  resolve_merged = lambda(buckets):
    for each level in buckets:
      if level.next.isMerging()
         AND level.next.mergeComplete():
        level.next.resolve()

  resolve_merged(currentBuckets)
  resolve_merged(hotArchiveBuckets)
```

---

### save

```
save(outFile):
  open outFile for writing
  serialize self as JSON to outFile
```

---

### toString

"We serialize-to-a-string any HAS, regardless of
resolvedness, as we are usually doing this to write to
the database on the main thread, just as a durability
step: we don't want to block."

```
toString():
  serialize self as JSON to string buffer
  → string
```

---

### load

```
load(inFile):
  open inFile for reading
  GUARD file not open → raise error

  deserialize JSON from inFile into self
  GUARD version != VERSION_BEFORE_HOT_ARCHIVE
    AND version != VERSION_WITH_HOT_ARCHIVE
      → raise "unexpected history archive state version"
```

---

### fromString

```
fromString(str):
  deserialize JSON from str into self
```

---

### baseName

```
baseName():
  → "stellar-history.json"
```

---

### wellKnownRemoteDir

```
wellKnownRemoteDir():
  → ".well-known"
```

---

### wellKnownRemoteName

```
wellKnownRemoteName():
  → ".well-known/stellar-history.json"
```

---

### remoteDir

```
remoteDir(snapshotNumber):
  → remote_dir("history", hex(snapshotNumber))
```

**Calls**: `fs::remoteDir`

---

### remoteName

```
remoteName(snapshotNumber):
  → remote_name("history",
                 hex(snapshotNumber), "json")
```

**Calls**: `fs::remoteName`

---

### localName

```
localName(app, uniquePrefix):
  → app.historyManager.localFilename(
      uniquePrefix + "-" + baseName())
```

**Calls**: `HistoryManager::localFilename`

---

### getBucketListHash

"NB: This hash algorithm has to match 'what the
BucketList does' to calculate its BucketList hash
exactly."

```
getBucketListHash():
  hash_buckets = lambda(buckets):
    hash = SHA256_new()
    for each level in buckets:
      level_hash = SHA256_new()
      level_hash.add(hex_to_bin(level.curr))
      level_hash.add(hex_to_bin(level.snap))
      hash.add(level_hash.finish())
    → hash.finish()

  if hasHotArchiveBuckets():
    combined = SHA256_new()
    combined.add(hash_buckets(currentBuckets))
    combined.add(hash_buckets(hotArchiveBuckets))
    → combined.finish()

  → hash_buckets(currentBuckets)
```

---

### differingBuckets

```
differingBuckets(other):
  ASSERT: futuresAllResolved()

  inhibit = set containing hex(zero_hash)

  process_buckets = lambda(buckets, otherBuckets):
    result = []

    "Collect all hashes from other into inhibit set"
    for each b in otherBuckets:
      inhibit.insert(b.curr)
      if b.next.isLive():
        b.next.resolve()
      if b.next.hasOutputHash():
        inhibit.insert(b.next.getOutputHash())
      inhibit.insert(b.snap)

    "Walk own levels bottom-up, collect non-inhibited"
    for i from buckets.size down to 1:
      s = buckets[i-1].snap
      n = s
      if buckets[i-1].next.hasOutputHash():
        n = buckets[i-1].next.getOutputHash()
      c = buckets[i-1].curr

      for each hash in [s, n, c]:
        if hash not in inhibit:
          result.append(hash)
          inhibit.insert(hash)

    → result

  live_hashes = process_buckets(
    currentBuckets, other.currentBuckets)
  hot_hashes = process_buckets(
    hotArchiveBuckets, other.hotArchiveBuckets)
  → (live_hashes, hot_hashes)
```

---

### allBuckets

```
allBuckets():
  bucket_set = set()

  process = lambda(bucketList):
    for each level in bucketList:
      bucket_set.insert(level.curr)
      bucket_set.insert(level.snap)
      bucket_set.insert(level.next.getHashes()...)

  process(currentBuckets)
  process(hotArchiveBuckets)
  → bucket_set as sorted vector
```

---

### Helper: validateBucketListHelper

"Checks for structural validity of the given BucketList.
This includes checking that the bucket list has the
correct number of levels, versioning consistency, and
future bucket state."

```
validateBucketListHelper(app, buckets, expectedLevels):
  nonEmptySeen = false
  minBucketVersion = 0

  get_version = lambda(bucket):
    ASSERT: bucket exists
    if not bucket.isEmpty():
      version = bucket.getBucketVersion()
      nonEmptySeen = true
      → version
    → 0

  validate_version = lambda(bucketVersion):
    if bucketVersion < minBucketVersion:
      → false
    minBucketVersion = bucketVersion
    → true

  GUARD buckets.size != expectedLevels → false

  for j from expectedLevels down to 1:
    i = j - 1
    level = buckets[i]
    curr = getBucketByHash(level.curr)
    snap = getBucketByHash(level.snap)

    NOTE: snap is always older than curr,
          must be processed first
    GUARD not validate_version(
      get_version(snap))         → false
    GUARD not validate_version(
      get_version(curr))         → false

    "Level 0 future buckets are always clear"
    if i == 0:
      GUARD not level.next.isClear() → false
      break

    "Validate next field using prev level snap"
    prevSnap = getBucketByHash(buckets[i-1].snap)
    prevSnapVersion = get_version(prevSnap)

    if not nonEmptySeen:
      "Bottom-up: skip default-initialized buckets"
      continue

    @version(≥ FIRST_PROTOCOL_SHADOWS_REMOVED):
      (based on prevSnapVersion)
      GUARD not level.next.isClear() → false

    @version(< FIRST_PROTOCOL_SHADOWS_REMOVED):
      GUARD not level.next.hasOutputHash() → false

  → true
```

**Calls**: `BucketManager::getBucketByHash`

---

### containsValidBuckets

```
containsValidBuckets(app):
  GUARD not validateBucketListHelper(
    app, currentBuckets,
    LiveBucketList::kNumLevels)          → false

  if hasHotArchiveBuckets():
    GUARD not validateBucketListHelper(
      app, hotArchiveBuckets,
      HotArchiveBucketList::kNumLevels)  → false

  → true
```

**Calls**: `validateBucketListHelper`

---

### prepareForPublish

```
prepareForPublish(app):
  prepare = lambda(buckets, numLevels):
    ASSERT: buckets[0].next.isClear()
      "Level 0 future buckets are always clear"

    for i from 1 to numLevels - 1:
      level = buckets[i]
      prev = buckets[i - 1]
      snap = getBucketByHash(prev.snap)

      @version(≥ FIRST_PROTOCOL_SHADOWS_REMOVED):
        (based on snap.getBucketVersion())
        if not level.next.isClear():
          level.next.clear()

      if level.next.hasHashes()
         AND not level.next.isLive():
        "Reconstitute merge using approximate
         max protocol version"
        maxProtocolVersion =
          app.config.LEDGER_PROTOCOL_VERSION
        level.next.makeLive(
          app, maxProtocolVersion, i)

  prepare(currentBuckets, LiveBucketList::kNumLevels)
  if hasHotArchiveBuckets():
    prepare(hotArchiveBuckets,
            HotArchiveBucketList::kNumLevels)
```

**Calls**: `BucketManager::getBucketByHash`, `FutureBucket::makeLive`

---

### HistoryArchiveState() (default constructor)

```
HistoryArchiveState():
  server = STELLAR_CORE_VERSION
  zero = hex(zero_hash)
  fill currentBuckets with kNumLevels entries,
    each with curr=zero, snap=zero
```

---

### HistoryArchiveState(ledgerSeq, liveBuckets, passphrase)

```
HistoryArchiveState(ledgerSeq, liveBuckets, passphrase):
  server = STELLAR_CORE_VERSION
  networkPassphrase = passphrase
  currentLedger = ledgerSeq

  for i from 0 to LiveBucketList::kNumLevels - 1:
    level = liveBuckets.getLevel(i)
    b.curr = hex(level.getCurr().getHash())
    b.next = level.getNext()
    b.snap = hex(level.getSnap().getHash())
    currentBuckets.append(b)

    CONST MAX_HISTORY_ARCHIVE_BUCKET_SIZE = (limit)
    if curr.getSize() > MAX_HISTORY_ARCHIVE_BUCKET_SIZE:
      LOG FATAL: "Bucket size exceeds maximum,
        stellar-core must be upgraded"
    if snap.getSize() > MAX_HISTORY_ARCHIVE_BUCKET_SIZE:
      LOG FATAL: (same warning)
```

---

### HistoryArchiveState(ledgerSeq, liveBuckets, hotBuckets, passphrase)

```
HistoryArchiveState(ledgerSeq, liveBuckets,
                    hotBuckets, passphrase):
  delegate to HistoryArchiveState(
    ledgerSeq, liveBuckets, passphrase)
  version = VERSION_WITH_HOT_ARCHIVE

  for i from 0 to HotArchiveBucketList::kNumLevels - 1:
    b.curr = hex(hotBuckets.level(i).getCurr().hash)
    b.next = hotBuckets.level(i).getNext()
    b.snap = hex(hotBuckets.level(i).getSnap().hash)
    hotArchiveBuckets.append(b)
```

---

### HistoryArchive (constructor / destructor)

```
HistoryArchive(config):
  mConfig = config

~HistoryArchive():
  (no-op)
```

---

### hasGetCmd / hasPutCmd / hasMkdirCmd

```
hasGetCmd():   → mConfig.mGetCmd is not empty
hasPutCmd():   → mConfig.mPutCmd is not empty
hasMkdirCmd(): → mConfig.mMkdirCmd is not empty
```

---

### getName

```
getName():
  → mConfig.mName
```

---

### getFileCmd

```
getFileCmd(remote, local):
  GUARD mConfig.mGetCmd empty → ""
  → formatString(mConfig.mGetCmd, remote, local)
```

---

### putFileCmd

```
putFileCmd(local, remote):
  GUARD mConfig.mPutCmd empty → ""
  → formatString(mConfig.mPutCmd, local, remote)
```

---

### mkdirCmd

```
mkdirCmd(remoteDir):
  GUARD mConfig.mMkdirCmd empty → ""
  → formatString(mConfig.mMkdirCmd, remoteDir)
```

---

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~600   | ~260       |
| Functions     | 26     | 26         |
