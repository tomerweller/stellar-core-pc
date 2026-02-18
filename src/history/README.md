# history

Manages history archive publishing and retrieval in stellar-core. This module handles checkpoint construction during ledger close, snapshot creation, file transfer to/from configured archive backends, and archive state management (the `HistoryArchiveState` that tracks the bucket list at each checkpoint).

## Key Files

- [HistoryManagerImpl.pc.md](HistoryManagerImpl.pc.md) — Central coordinator for checkpoint queueing, snapshot publishing, and publish-queue lifecycle
- [CheckpointBuilder.pc.md](CheckpointBuilder.pc.md) — Incrementally builds checkpoint files (headers, transactions, results) during ledger close
- [StateSnapshot.pc.md](StateSnapshot.pc.md) — Captures a full node state snapshot for publishing to history archives
- [HistoryArchive.pc.md](HistoryArchive.pc.md) — Manages HistoryArchiveState (HAS) serialization, bucket list validation, and archive command formatting

## Architecture

`HistoryManagerImpl` is the top-level manager that drives the publish pipeline: it maintains a persistent publish queue, triggers snapshot creation at checkpoint boundaries, and coordinates uploads to archives. `CheckpointBuilder` incrementally accumulates ledger data during close, while `StateSnapshot` packages that data (along with bucket files) into a publishable bundle. `HistoryArchiveManager` handles multi-archive configuration and selection, and `FileTransferInfo` provides the path-resolution and directory-creation plumbing that underlies all file operations.

## All Files

| File | Description |
|------|-------------|
| [CheckpointBuilder.pc.md](CheckpointBuilder.pc.md) | Incrementally builds history checkpoint files (headers, txs, results) during ledger close with startup recovery |
| [FileTransferInfo.pc.md](FileTransferInfo.pc.md) | Utilities for history file paths, type strings, and local/remote directory creation |
| [HistoryArchive.pc.md](HistoryArchive.pc.md) | Manages HistoryArchiveState — bucket list snapshots, serialization, path resolution, and command formatting |
| [HistoryArchiveManager.pc.md](HistoryArchiveManager.pc.md) | Manages configured history archives: selection, validation, and initialization |
| [HistoryArchiveReportWork.pc.md](HistoryArchiveReportWork.pc.md) | WorkSequence that fetches archive states and reports their info on completion |
| [HistoryManagerImpl.pc.md](HistoryManagerImpl.pc.md) | Core HistoryManager implementation — checkpoint queueing, snapshot publishing, and publish-queue lifecycle |
| [HistoryUtils.pc.md](HistoryUtils.pc.md) | Template utility to seek forward in an XDR stream to find entries matching a target ledger sequence |
| [StateSnapshot.pc.md](StateSnapshot.pc.md) | Captures node state (ledger headers, txs, results, SCP messages, buckets) for publishing to archives |
