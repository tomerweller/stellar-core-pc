## Pseudocode: stellar-core/src/bucket/BucketSnapshotManager.cpp

Manages canonical bucket list snapshots (live and hot archive) with
thread-safe copy-on-read access and historical snapshot retention.

### BucketSnapshotManager (constructor)

```
BucketSnapshotManager(app, snapshot,
    hotArchiveSnapshot, numHistoricalSnapshots):
  ASSERT: on main thread
  ASSERT: snapshot is not null
  ASSERT: hotArchiveSnapshot is not null
  mCurrLiveSnapshot = move(snapshot)
  mCurrHotArchiveSnapshot = move(hotArchiveSnapshot)
  mNumHistoricalSnapshots = numHistoricalSnapshots
```

### copySearchableLiveBucketListSnapshot

```
copySearchableLiveBucketListSnapshot():
  acquire shared lock on mSnapshotMutex
  → new SearchableLiveBucketListSnapshot(
      self, app,
      copy(mCurrLiveSnapshot),
      copyHistoricalSnapshots(
        mLiveHistoricalSnapshots))
```

### copySearchableHotArchiveBucketListSnapshot

```
copySearchableHotArchiveBucketListSnapshot():
  acquire shared lock on mSnapshotMutex
  ASSERT: mCurrHotArchiveSnapshot is not null
  → new SearchableHotArchiveBucketListSnapshot(
      self, app,
      copy(mCurrHotArchiveSnapshot),
      copyHistoricalSnapshots(
        mHotArchiveHistoricalSnapshots))
```

### maybeCopySearchableBucketListSnapshot

```
maybeCopySearchableBucketListSnapshot(snapshot):
  "Thread checks its copy against canonical;
   use shared lock since canonical isn't modified"
  acquire shared lock on mSnapshotMutex
  if not snapshot
     or snapshot.ledgerSeq < mCurrLiveSnapshot.ledgerSeq:
    snapshot = copySearchableLiveBucketListSnapshot()
```

### maybeCopyLiveAndHotArchiveSnapshots

```
maybeCopyLiveAndHotArchiveSnapshots(
    liveSnapshot, hotArchiveSnapshot):
  "Hold lock while updating both for consistency"
  acquire shared lock on mSnapshotMutex

  if needsUpdate(liveSnapshot, mCurrLiveSnapshot):
    liveSnapshot =
      copySearchableLiveBucketListSnapshot()

  if needsUpdate(hotArchiveSnapshot,
      mCurrHotArchiveSnapshot):
    hotArchiveSnapshot =
      copySearchableHotArchiveBucketListSnapshot()
```

### updateCurrentSnapshot

```
updateCurrentSnapshot(liveSnapshot,
    hotArchiveSnapshot):

  updateSnapshot = fn(currentSnapshot,
      historicalSnapshots, newSnapshot):
    ASSERT: newSnapshot is not null
    ASSERT: not currentSnapshot
      or newSnapshot.ledgerSeq
         >= currentSnapshot.ledgerSeq

    "First update historical snapshots"
    if numHistoricalSnapshots != 0:
      if historicalSnapshots.size
         == numHistoricalSnapshots:
        historicalSnapshots.eraseOldest()

      historicalSnapshots[
        currentSnapshot.ledgerSeq] =
          move(currentSnapshot)
      currentSnapshot = null

    currentSnapshot = swap(newSnapshot)

  "Updating canonical snapshot, must lock
   exclusively for write access"
  acquire exclusive lock on mSnapshotMutex
  updateSnapshot(mCurrLiveSnapshot,
    mLiveHistoricalSnapshots, liveSnapshot)
  updateSnapshot(mCurrHotArchiveSnapshot,
    mHotArchiveHistoricalSnapshots,
    hotArchiveSnapshot)
```

### Helper: copyHistoricalSnapshots

```
copyHistoricalSnapshots(snapshots):
  copiedSnapshots = {}
  for each [ledgerSeq, snap] in snapshots:
    copiedSnapshots[ledgerSeq] = copy(snap)
  → copiedSnapshots
```

## Summary

| Metric        | Source | Pseudocode |
|---------------|--------|------------|
| Lines (logic) | ~150   | ~80        |
| Functions     | 8      | 6          |
