# historywork

Work-class implementations for stellar-core's history archive operations. This module provides the concrete `Work` subclasses that download, verify, compress, and publish checkpoint data to and from history archives. Each class fits into stellar-core's asynchronous work scheduler, composing into multi-phase pipelines for catchup, publishing, and verification flows.

## Key Files

- [RunCommandWork.pc.md](RunCommandWork.pc.md) — Abstract base class for all shell-command-based history work (process spawning, async exit handling)
- [GetAndUnzipRemoteFileWork.pc.md](GetAndUnzipRemoteFileWork.pc.md) — Orchestrates download → validate → gunzip for a single remote archive file
- [BatchDownloadWork.pc.md](BatchDownloadWork.pc.md) — Downloads a range of checkpoint files (headers, txsets, etc.) by yielding one download-work per checkpoint
- [DownloadBucketsWork.pc.md](DownloadBucketsWork.pc.md) — Downloads, verifies, indexes, and adopts live and hot-archive bucket files
- [GetHistoryArchiveStateWork.pc.md](GetHistoryArchiveStateWork.pc.md) — Downloads and parses a HistoryArchiveState JSON file from a remote archive
- [PutSnapshotFilesWork.pc.md](PutSnapshotFilesWork.pc.md) — Three-phase publish pipeline: fetch remote states, gzip files, upload to all writable archives
- [PublishWork.pc.md](PublishWork.pc.md) — Wraps a publish work sequence and notifies HistoryManager on completion
- [WriteVerifiedCheckpointHashesWork.pc.md](WriteVerifiedCheckpointHashesWork.pc.md) — Verifies a chain of ledger checkpoint hashes in reverse, outputting verified (ledger, hash) pairs

## Architecture

All work classes extend stellar-core's `Work` / `BasicWork` / `BatchWork` hierarchy and run inside the asynchronous work scheduler. Shell operations (download, gzip, mkdir, put) go through `RunCommandWork`, which spawns external processes and wakes when they complete. Higher-level classes compose these primitives into multi-phase state machines — for example, `GetAndUnzipRemoteFileWork` chains download → rename → gunzip, while `PutSnapshotFilesWork` orchestrates get-state → gzip → upload across all writable archives.

## All Files

| File | Description |
|------|-------------|
| [BatchDownloadWork.pc.md](BatchDownloadWork.pc.md) | Downloads a range of checkpoint files, yielding one GetAndUnzipRemoteFileWork per checkpoint |
| [CheckSingleLedgerHeaderWork.pc.md](CheckSingleLedgerHeaderWork.pc.md) | Downloads a checkpoint file and verifies a single ledger header matches an expected value |
| [DownloadBucketsWork.pc.md](DownloadBucketsWork.pc.md) | Downloads, verifies, indexes, and adopts live and hot-archive bucket files |
| [DownloadVerifyTxResultsWork.pc.md](DownloadVerifyTxResultsWork.pc.md) | Downloads and verifies transaction result files for each checkpoint in a range |
| [FetchRecentQsetsWork.pc.md](FetchRecentQsetsWork.pc.md) | Fetches history archive state and scans recent SCP messages (~100 checkpoints) for quorum sets |
| [GetAndUnzipRemoteFileWork.pc.md](GetAndUnzipRemoteFileWork.pc.md) | Three-phase download → validate/rename → gunzip for a single remote file |
| [GetHistoryArchiveStateWork.pc.md](GetHistoryArchiveStateWork.pc.md) | Downloads and parses a HistoryArchiveState JSON file (well-known or checkpoint-specific) |
| [GetRemoteFileWork.pc.md](GetRemoteFileWork.pc.md) | Runs an archive's get command to download a single remote file |
| [GunzipFileWork.pc.md](GunzipFileWork.pc.md) | Decompresses a .gz file via `gzip -d` |
| [GzipFileWork.pc.md](GzipFileWork.pc.md) | Compresses a file via `gzip` |
| [MakeRemoteDirWork.pc.md](MakeRemoteDirWork.pc.md) | Creates a directory on a remote history archive |
| [Progress.pc.md](Progress.pc.md) | Utility function for formatting progress strings during batch work |
| [PublishWork.pc.md](PublishWork.pc.md) | Wraps a publish work sequence and notifies HistoryManager on success or failure |
| [PutFilesWork.pc.md](PutFilesWork.pc.md) | Uploads snapshot files that differ from remote state via mkdir → put sequences |
| [PutHistoryArchiveStateWork.pc.md](PutHistoryArchiveStateWork.pc.md) | Saves and uploads a HistoryArchiveState JSON to checkpoint and well-known paths |
| [PutRemoteFileWork.pc.md](PutRemoteFileWork.pc.md) | Uploads a single local file to a remote history archive |
| [PutSnapshotFilesWork.pc.md](PutSnapshotFilesWork.pc.md) | Three-phase publish: get archive states → gzip unique files → upload to all writable archives |
| [ResolveSnapshotWork.pc.md](ResolveSnapshotWork.pc.md) | Waits for a snapshot's bucket futures to resolve before publishing, with a 1-ledger delay |
| [RunCommandWork.pc.md](RunCommandWork.pc.md) | Abstract base for shell-command history work; spawns processes and wakes on exit |
| [VerifyBucketWork.pc.md](VerifyBucketWork.pc.md) | Verifies a bucket file's hash and builds its index on a background thread |
| [VerifyTxResultsWork.pc.md](VerifyTxResultsWork.pc.md) | Verifies transaction results for a checkpoint against downloaded ledger headers |
| [WriteSnapshotWork.pc.md](WriteSnapshotWork.pc.md) | Writes SCP messages from a snapshot on a background thread |
| [WriteVerifiedCheckpointHashesWork.pc.md](WriteVerifiedCheckpointHashesWork.pc.md) | Verifies a chain of checkpoint hashes in reverse and outputs a JSON file of verified pairs |
