# catchup

The catchup module brings a stellar-core node up to date with the network by downloading history archives, verifying ledger chains, applying bucket-list snapshots, and replaying transactions. It manages the full lifecycle from detecting that the node is behind, through downloading and verifying data, to applying state and draining any ledgers buffered during the process.

## Key Files

- [CatchupWork.pc.md](CatchupWork.pc.md) — Top-level orchestrator that coordinates the entire catchup pipeline: download, verify, apply buckets, replay transactions, and drain buffered ledgers
- [LedgerApplyManagerImpl.pc.md](LedgerApplyManagerImpl.pc.md) — Manages the catchup lifecycle: buffers out-of-sync ledgers, decides when to start catchup, and tracks metrics
- [CatchupConfiguration.pc.md](CatchupConfiguration.pc.md) — Defines catchup parameters (target ledger, replay count, mode) and parses ledger specification strings
- [CatchupRange.pc.md](CatchupRange.pc.md) — Computes the range of ledgers to replay and the bucket-apply point given a configuration and the last closed ledger
- [VerifyLedgerChainWork.pc.md](VerifyLedgerChainWork.pc.md) — Verifies ledger header hash chains across checkpoints, checking against trusted SCP hashes and local state
- [ApplyBucketsWork.pc.md](ApplyBucketsWork.pc.md) — Applies live bucket list entries to the database, iterating by level and deduplicating by key
- [DownloadApplyTxsWork.pc.md](DownloadApplyTxsWork.pc.md) — Batch work that downloads and applies transaction files per checkpoint, managing publish-queue backpressure

- [ApplyCheckpointWork.pc.md](ApplyCheckpointWork.pc.md) — Applies transactions from a single checkpoint's ledger and transaction files, verifying hashes at each step
- [ApplyLedgerWork.pc.md](ApplyLedgerWork.pc.md) — Thin wrapper that applies a single ledger close via LedgerManager
- [ApplyBufferedLedgersWork.pc.md](ApplyBufferedLedgersWork.pc.md) — Drains the buffered ledger queue after catchup, applying each ledger once bucket merges resolve
- [AssumeStateWork.pc.md](AssumeStateWork.pc.md) — Indexes bucket files and assumes BucketList state from a HistoryArchiveState, optionally restarting merges
- [IndexBucketsWork.pc.md](IndexBucketsWork.pc.md) — Spawns parallel background jobs to index bucket files, loading persisted indexes or creating new ones
- [ReplayDebugMetaWork.pc.md](ReplayDebugMetaWork.pc.md) — Replays ledger close meta from debug meta files for diagnostic purposes

## Architecture

`LedgerApplyManagerImpl` is the entry point: it detects when the node is behind and launches `CatchupWork`, which orchestrates the entire pipeline. `CatchupConfiguration` and `CatchupRange` determine what needs to be fetched and replayed. The pipeline then flows through `VerifyLedgerChainWork` (validate downloaded headers), `ApplyBucketsWork` and `AssumeStateWork` (restore bucket-list state), and `DownloadApplyTxsWork` / `ApplyCheckpointWork` (replay transactions). Finally, `ApplyBufferedLedgersWork` drains any ledgers that arrived while catchup was in progress.

## All Files

| File | Description |
|------|-------------|
| [ApplyBucketsWork.pc.md](ApplyBucketsWork.pc.md) | Applies live bucket list entries to the database, deduplicating by key across levels |
| [ApplyBufferedLedgersWork.pc.md](ApplyBufferedLedgersWork.pc.md) | Drains buffered ledger queue after catchup, applying each once bucket merges resolve |
| [ApplyCheckpointWork.pc.md](ApplyCheckpointWork.pc.md) | Applies transactions from a single checkpoint's ledger and transaction files |
| [ApplyLedgerWork.pc.md](ApplyLedgerWork.pc.md) | Thin wrapper that applies a single ledger close via LedgerManager |
| [AssumeStateWork.pc.md](AssumeStateWork.pc.md) | Indexes bucket files and assumes BucketList state from a HistoryArchiveState |
| [CatchupConfiguration.pc.md](CatchupConfiguration.pc.md) | Defines catchup parameters (target ledger, count, mode) and ledger string parsers |
| [CatchupRange.pc.md](CatchupRange.pc.md) | Computes ledger replay range and bucket-apply point from configuration and LCL |
| [CatchupWork.pc.md](CatchupWork.pc.md) | Top-level orchestrator coordinating download, verify, apply, and replay stages |
| [DownloadApplyTxsWork.pc.md](DownloadApplyTxsWork.pc.md) | Batch work downloading and applying transaction files per checkpoint |
| [IndexBucketsWork.pc.md](IndexBucketsWork.pc.md) | Spawns parallel background jobs to index bucket files |
| [LedgerApplyManagerImpl.pc.md](LedgerApplyManagerImpl.pc.md) | Manages catchup lifecycle: buffering, triggering, applying, and tracking metrics |
| [ReplayDebugMetaWork.pc.md](ReplayDebugMetaWork.pc.md) | Replays ledger close meta from debug meta files for diagnostics |
| [VerifyLedgerChainWork.pc.md](VerifyLedgerChainWork.pc.md) | Verifies ledger header hash chains across checkpoints against trusted hashes |
