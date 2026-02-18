# ledger

The ledger module is the core state management layer of stellar-core. It owns the lifecycle of ledger close — applying transaction sets, updating the bucket list, persisting state to SQL, and emitting metadata. It also provides the transactional read/write framework (LedgerTxn) used by every other module to access and mutate ledger entries.

## Key Files

- [LedgerManagerImpl.pc.md](LedgerManagerImpl.pc.md) — Top-level ledger close orchestration: applies tx sets, updates buckets, persists headers, and coordinates catchup
- [LedgerTxn.pc.md](LedgerTxn.pc.md) — Hierarchical copy-on-write transaction system with parent/child nesting, in-memory order book, and entry lifecycle state machine
- [NetworkConfig.pc.md](NetworkConfig.pc.md) — Soroban network configuration: initial settings, validation, cost parameter tables, rent fees, and eviction iterators
- [InMemorySorobanState.pc.md](InMemorySorobanState.pc.md) — In-memory cache of all Soroban contract state (ContractData, ContractCode, TTL), loaded from bucket list and incrementally updated
- [LedgerStateSnapshot.pc.md](LedgerStateSnapshot.pc.md) — Read-only abstraction over ledger state with SQL and bucket-snapshot backends
- [LedgerCloseMetaFrame.pc.md](LedgerCloseMetaFrame.pc.md) — Version-aware wrapper around LedgerCloseMeta XDR (v0/v1/v2) for metadata emission
- [InternalLedgerEntry.pc.md](InternalLedgerEntry.pc.md) — Tagged-union extension of XDR ledger entries with internal-only types (sponsorship tracking, max-seq-num)

- [LedgerTxnEntry.pc.md](LedgerTxnEntry.pc.md) — RAII handles for mutable and read-only ledger entries within a LedgerTxn
- [LedgerTxnHeader.pc.md](LedgerTxnHeader.pc.md) — RAII handle to the active ledger header within a LedgerTxn
- [LedgerTxnOfferSQL.pc.md](LedgerTxnOfferSQL.pc.md) — SQL persistence for offer entries with best-offer queries and bulk operations
- [LedgerHeaderUtils.pc.md](LedgerHeaderUtils.pc.md) — SQL persistence and validation utilities for ledger headers
- [LedgerTypeUtils.pc.md](LedgerTypeUtils.pc.md) — Utility functions for TTL entries and ledger entry type helpers
- [TrustLineWrapper.pc.md](TrustLineWrapper.pc.md) — Strategy-pattern wrappers for trust line access (real entries vs. virtual issuer lines)
- [SharedModuleCacheCompiler.pc.md](SharedModuleCacheCompiler.pc.md) — Multi-threaded Wasm compiler that scans the bucket list for CONTRACT_CODE and builds a shared module cache
- [SorobanMetrics.pc.md](SorobanMetrics.pc.md) — Per-ledger metrics collector for Soroban operations
- [LedgerRange.pc.md](LedgerRange.pc.md) — Value type for a contiguous range of ledger sequence numbers
- [CheckpointRange.pc.md](CheckpointRange.pc.md) — Value type for a contiguous range of history checkpoints
- [FlushAndRotateMetaDebugWork.pc.md](FlushAndRotateMetaDebugWork.pc.md) — Async work item that flushes, gzips, and rotates meta-debug XDR files
- [P23HotArchiveBug.pc.md](P23HotArchiveBug.pc.md) — Fixes for protocol-23 hot archive corruption: entry repair on p24 upgrade and catchup verification
- [P23HotArchiveBugData.pc.md](P23HotArchiveBugData.pc.md) — Static base64-encoded XDR data for known-corrupted protocol-23 hot archive entries

## Architecture

LedgerManagerImpl is the central orchestrator that drives ledger close and catchup. It delegates all state mutations through LedgerTxn, a hierarchical copy-on-write transaction system that supports nested child transactions and deferred SQL commits. For Soroban workloads, InMemorySorobanState provides a fast in-memory cache backed by the bucket list, while NetworkConfig manages the full set of Soroban protocol parameters, cost models, and eviction logic.

## All Files

| File | Description |
|------|-------------|
| [CheckpointRange.pc.md](CheckpointRange.pc.md) | Contiguous range of history checkpoints, constructible from a LedgerRange |
| [FlushAndRotateMetaDebugWork.pc.md](FlushAndRotateMetaDebugWork.pc.md) | Async work item that flushes, gzips, and rotates meta-debug XDR streams |
| [InMemorySorobanState.pc.md](InMemorySorobanState.pc.md) | In-memory cache of Soroban contract state loaded from bucket list and updated per ledger |
| [InternalLedgerEntry.pc.md](InternalLedgerEntry.pc.md) | Tagged-union extending XDR entries with internal-only types (sponsorship, max-seq-num) |
| [LedgerCloseMetaFrame.pc.md](LedgerCloseMetaFrame.pc.md) | Version-dispatching wrapper around LedgerCloseMeta XDR (v0/v1/v2) |
| [LedgerHeaderUtils.pc.md](LedgerHeaderUtils.pc.md) | SQL persistence, validation, and checkpoint streaming for ledger headers |
| [LedgerManagerImpl.pc.md](LedgerManagerImpl.pc.md) | Core ledger close orchestration: tx application, bucket updates, SQL persistence, catchup |
| [LedgerRange.pc.md](LedgerRange.pc.md) | Value type for a contiguous range of ledger sequence numbers |
| [LedgerStateSnapshot.pc.md](LedgerStateSnapshot.pc.md) | Read-only ledger state abstraction with SQL and bucket-snapshot backends |
| [LedgerTxn.pc.md](LedgerTxn.pc.md) | Hierarchical copy-on-write ledger transaction system with nested transactions and order book |
| [LedgerTxnEntry.pc.md](LedgerTxnEntry.pc.md) | RAII handles for mutable and read-only ledger entries in a LedgerTxn |
| [LedgerTxnHeader.pc.md](LedgerTxnHeader.pc.md) | RAII handle to the active ledger header in a LedgerTxn |
| [LedgerTxnOfferSQL.pc.md](LedgerTxnOfferSQL.pc.md) | SQL persistence for offers with best-offer queries and bulk upsert/delete |
| [LedgerTypeUtils.pc.md](LedgerTypeUtils.pc.md) | Utility functions for TTL entries and Soroban ledger entry type helpers |
| [NetworkConfig.pc.md](NetworkConfig.pc.md) | Soroban network config: settings creation, validation, cost tables, rent fees, eviction |
| [P23HotArchiveBug.pc.md](P23HotArchiveBug.pc.md) | Protocol-23 hot archive corruption fixes: entry repair, catchup verification, SAC reconciliation |
| [P23HotArchiveBugData.pc.md](P23HotArchiveBugData.pc.md) | Static base64 XDR data for known-corrupted protocol-23 hot archive entries |
| [SharedModuleCacheCompiler.pc.md](SharedModuleCacheCompiler.pc.md) | Multi-threaded Wasm compiler scanning bucket list CONTRACT_CODE into shared module cache |
| [SorobanMetrics.pc.md](SorobanMetrics.pc.md) | Per-ledger metrics collector for Soroban operations, published as histograms at close |
| [TrustLineWrapper.pc.md](TrustLineWrapper.pc.md) | Strategy-pattern trust line access: real entries (NonIssuer) vs. virtual infinite (Issuer) |
