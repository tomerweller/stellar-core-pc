## Pseudocode: stellar-core/src/bucket/SearchableBucketList.cpp

Read-only search interface over bucket list snapshots. Provides
eviction scanning, pool-share trustline lookups, inflation winner
queries, and bulk key loading.

### scanForEviction

```
scanForEviction(ledgerSeq, counters,
    evictionIter, stats, sas, ledgerVers):
  ASSERT: mSnapshot exists
  ASSERT: stats exists

  getBucketFromIter = (iter):
    level = mSnapshot.levels[iter.bucketListLevel]
    → iter.isCurrBucket ? level.curr : level.snap

  LiveBucketList::updateStartingEvictionIterator(
    evictionIter, sas.startingEvictionScanLevel,
    ledgerSeq)

  result = EvictionResultCandidates(
    sas, ledgerSeq, ledgerVers)
  keysToEvict = {}
  startIter = evictionIter
  scanSize = sas.evictionScanSize

  loop forever:
    b = getBucketFromIter(evictionIter)
    LiveBucketList::checkIfEvictionScanIsStuck(
      evictionIter, sas.evictionScanSize,
      b.getRawBucket(), counters)

    "If scan completes scanSize before EOF,
     exit early"
    if b.scanForEviction(evictionIter, scanSize,
        ledgerSeq, result.eligibleEntries, self,
        ledgerVers, keysToEvict) == COMPLETE:
      break

    "Advance to next bucket; if back to start,
     exit"
    if LiveBucketList::
        updateEvictionIterAndRecordStats(
          evictionIter, startIter,
          sas.startingEvictionScanLevel,
          ledgerSeq, stats, counters):
      break

  result.endOfRegionIterator = evictionIter
  → result
```

**Calls**: [LiveBucketList::updateStartingEvictionIterator](LiveBucketList.pc.md#updatestartingevictioniterator), [LiveBucketList::updateEvictionIterAndRecordStats](LiveBucketList.pc.md#updateevictioniterandrecordstats), [LiveBucketList::checkIfEvictionScanIsStuck](LiveBucketList.pc.md#checkifevictionscanIsstuck)

### scanForEntriesOfType

```
scanForEntriesOfType(type, callback):
  ASSERT: mSnapshot exists
  f = (b): → b.scanForEntriesOfType(
    type, callback)
  loopAllBuckets(f, mSnapshot)
```

### loadPoolShareTrustLinesByAccountAndAsset

"Two-step query: (1) collect PoolIDs containing
 the target asset from each bucket's index,
 (2) bulk-load matching trustline keys."

```
loadPoolShareTrustLinesByAccountAndAsset(
    accountID, asset):
  ASSERT: mSnapshot exists

  trustlinesToLoad = {}
  for each bucket b in mSnapshot:
    for each poolID in b.getPoolIDsByAsset(asset):
      key = TrustlineKey(accountID,
        POOL_SHARE, poolID)
      trustlinesToLoad.add(key)

  result = []
  for each bucket b in mSnapshot:
    b.loadKeys(trustlinesToLoad, result)
    if trustlinesToLoad is empty:
      break

  → result
```

### loadInflationWinners

"Legacy query for inflation winners. Scans all
 buckets from newest to oldest, counting votes
 by inflationDest. Uses DEAD entries to avoid
 double-counting across levels."

```
loadInflationWinners(maxWinners, minBalance):
  ASSERT: mSnapshot exists
  voteCount = {}
  seen = {}

  for each bucket b in mSnapshot (new→old):
    for each entry in b:
      if entry.type == DEADENTRY:
        if entry.deadEntry.type == ACCOUNT:
          seen.add(entry.deadEntry.accountID)
        continue

      le = entry.liveEntry
      if le.data.type != ACCOUNT:
        "Accounts ordered first; no more
         accounts left in this bucket"
        break

      ae = le.data.account
      if not seen.insert(ae.accountID):
        continue  // already counted

      if ae.inflationDest exists
          AND ae.balance >= 1000000000:
        voteCount[ae.inflationDest] += ae.balance

  if voteCount.size > maxWinners:
    sort by vote count descending
    take first maxWinners with count ≥ minBalance
  else:
    take all with count ≥ minBalance

  → winners
```

### loadKeys (Live)

```
loadKeys(inKeys, label):
  result = loadKeysInternal(inKeys, null)
  ASSERT: result is valid
  → result
```

### loadKeys (HotArchive)

```
loadKeys(inKeys):
  result = loadKeysInternal(inKeys, null)
  ASSERT: result is valid
  → result
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~220   | ~120       |
| Functions     | 7      | 7          |
