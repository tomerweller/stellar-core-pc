# bucket

The bucket module implements the BucketList, stellar-core's append-only, hierarchical data structure for storing the cumulative ledger state. It manages how ledger entries are grouped into buckets, merged across levels on geometric boundaries, indexed for fast lookups, and snapshotted for concurrent read access. The module also handles state eviction for Soroban persistent entries via the hot archive bucket list.

## Key Files

- [BucketManager.pc.md](BucketManager.pc.md) — Top-level manager for bucket list lifecycle, garbage collection, eviction, and snapshotting
- [BucketListBase.pc.md](BucketListBase.pc.md) — Template base implementing the hierarchical spill/merge algorithm across bucket levels
- [LiveBucket.pc.md](LiveBucket.pc.md) — Bucket type for live ledger entries with INIT/LIVE/DEAD merge semantics and shadow elision
- [BucketBase.pc.md](BucketBase.pc.md) — Template base class for bucket types providing index management and the core merge algorithm
- [SearchableBucketList.pc.md](SearchableBucketList.pc.md) — Read-only search interface for eviction scanning, pool-share lookups, and bulk key loading
- [FutureBucket.pc.md](FutureBucket.pc.md) — State machine managing the lifecycle of asynchronous bucket merges
- [BucketSnapshotManager.pc.md](BucketSnapshotManager.pc.md) — Thread-safe snapshot management with historical snapshot retention

- [BucketListSnapshotBase.pc.md](BucketListSnapshotBase.pc.md) — Snapshot-based read access with point lookups across all bucket levels
- [LiveBucketList.pc.md](LiveBucketList.pc.md) — Live ledger bucket list with cache initialization and eviction scanning
- [HotArchiveBucket.pc.md](HotArchiveBucket.pc.md) — Bucket type for evicted persistent state (hot archive entries)
- [DiskIndex.pc.md](DiskIndex.pc.md) — On-disk page index with bloom filters for key lookups
- [LiveBucketIndex.pc.md](LiveBucketIndex.pc.md) — Index for live buckets, choosing disk or in-memory index based on bucket size
- [BucketInputIterator.pc.md](BucketInputIterator.pc.md) — Sequential reader for bucket file entries with metadata parsing and seek
- [BucketOutputIterator.pc.md](BucketOutputIterator.pc.md) — Writes and hashes bucket entries to a temp file, producing a finalized bucket

## Architecture

Ledger changes flow into `LiveBucketList` (or `HotArchiveBucketList` for evictions), which uses `BucketListBase` to organize entries across hierarchical levels — each level containing a `curr` and `snap` bucket that merge on geometric boundaries via `FutureBucket`. Individual buckets (`LiveBucket` / `HotArchiveBucket`) are created through `BucketOutputIterator` and read through `BucketInputIterator`, with `BucketBase` providing the core merge algorithm. `BucketManager` orchestrates the entire subsystem, while `BucketSnapshotManager` provides thread-safe read snapshots that `SearchableBucketList` uses for concurrent lookups via disk or in-memory indexes.

## All Files

| File | Description |
|------|-------------|
| [BucketApplicator.pc.md](BucketApplicator.pc.md) | Applies live bucket offer entries to the ledger during catchup |
| [BucketBase.pc.md](BucketBase.pc.md) | Template base class with index management and core merge algorithm |
| [BucketIndexUtils.pc.md](BucketIndexUtils.pc.md) | Utility functions for creating and loading bucket indexes |
| [BucketInputIterator.pc.md](BucketInputIterator.pc.md) | Sequential reader for bucket file entries with seek support |
| [BucketListBase.pc.md](BucketListBase.pc.md) | Template base implementing hierarchical spill/merge across levels |
| [BucketListSnapshotBase.pc.md](BucketListSnapshotBase.pc.md) | Snapshot-based read access with point and bulk lookups |
| [BucketManager.pc.md](BucketManager.pc.md) | Top-level manager for bucket list lifecycle and state reconstruction |
| [BucketMergeMap.pc.md](BucketMergeMap.pc.md) | Tracks merge input-to-output mappings to avoid redundant merges |
| [BucketOutputIterator.pc.md](BucketOutputIterator.pc.md) | Writes bucket entries to a temp file, producing a finalized bucket |
| [BucketSnapshot.pc.md](BucketSnapshot.pc.md) | Read-only snapshot of a single bucket with index-based lookups |
| [BucketSnapshotManager.pc.md](BucketSnapshotManager.pc.md) | Thread-safe canonical snapshot management with historical retention |
| [BucketUtils.pc.md](BucketUtils.pc.md) | Shared utilities: merge counters, eviction tracking, entry classification |
| [DiskIndex.pc.md](DiskIndex.pc.md) | On-disk range-based page index with binary fuse bloom filters |
| [FutureBucket.pc.md](FutureBucket.pc.md) | State machine for asynchronous bucket merge lifecycle |
| [HotArchiveBucket.pc.md](HotArchiveBucket.pc.md) | Bucket type for evicted persistent state with simple newer-wins merge |
| [HotArchiveBucketIndex.pc.md](HotArchiveBucketIndex.pc.md) | Disk-only index for hot archive bucket entries |
| [HotArchiveBucketList.pc.md](HotArchiveBucketList.pc.md) | Thin wrapper over BucketListBase for the hot archive bucket list |
| [InMemoryIndex.pc.md](InMemoryIndex.pc.md) | In-memory sorted index for small live buckets with asset-pool mappings |
| [LiveBucket.pc.md](LiveBucket.pc.md) | Live ledger bucket with INIT/LIVE/DEAD merge semantics and shadow elision |
| [LiveBucketIndex.pc.md](LiveBucketIndex.pc.md) | Index for live buckets, choosing disk or in-memory based on size |
| [LiveBucketList.pc.md](LiveBucketList.pc.md) | Live ledger bucket list with cache init and eviction scanning |
| [MergeKey.pc.md](MergeKey.pc.md) | Uniquely identifies a bucket merge by its input hashes |
| [SearchableBucketList.pc.md](SearchableBucketList.pc.md) | Read-only search interface for eviction, pool lookups, and bulk loading |
